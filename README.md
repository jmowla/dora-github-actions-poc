# Datadog DORA and CI Visibility PoC

> **Personal proof of concept.** I created this repository to experiment with Datadog DORA Metrics and CI Visibility.
> The code and setup notes are provided for personal experimentation and reference only.

Run a healthy release, a breaking release, and a hotfix from [GitHub Actions](https://github.com/jmowla/dora-github-actions-poc/actions/workflows/deploy.yml).
DORA records when each release deployed and how long recovery took. CI Visibility shows the workflow, jobs, and steps behind each release. The PoC simulates a deploy by copying
`health.txt` to a temporary file on the runner, then uses a smoke check to read the deployed file.

## 1. Enable deployment events in Datadog US3

1. Open [DORA settings](https://us3.datadoghq.com/ci/settings/dora) in the Datadog organization that will receive the events.
2. Under **Deployments**, enable **datadog-ci CLI / API** as a deployment source.
3. Under **Change Failure Detection**, confirm the rule matching the `hotfix` PR label is enabled. The rule classifies the hotfix as a rollforward and flags the preceding deployment as the failure.

Datadog documents the deployment-source toggle in the UI. Its public DORA API provides a POST for submitting deployment events once the source is enabled.
[Datadog DORA setup](https://docs.datadoghq.com/delivery_performance/dora_metrics/setup/)

[Change failure detection](https://docs.datadoghq.com/delivery_performance/dora_metrics/change_failure_detection/)

## 2. Configure the GitHub Actions secret and site

In the GitHub repo, open **Settings → Secrets and variables → Actions**. Add the `DD_API_KEY` repository secret using an API key from the same US3 Datadog organization.
Add the `DD_SITE` repository variable with value `us3.datadoghq.com`. You can also use an authenticated GitHub CLI. Load `DD_API_KEY` into your local shell before running these commands.

```bash
printf '%s' "${DD_API_KEY:?Load the Datadog API key first}" | gh secret set DD_API_KEY --repo jmowla/dora-github-actions-poc
gh variable set DD_SITE --body us3.datadoghq.com --repo jmowla/dora-github-actions-poc
```

The [workflow](.github/workflows/deploy.yml) defaults to service `dora-github-actions-poc` and environment `dora-poc`. Use the `DORA_SERVICE` and `DORA_ENV` Actions variables to override them.
When publishing is enabled, the workflow sends a deployment event to `POST https://api.us3.datadoghq.com/api/v2/dora/deployment` with the service, environment, deployment timestamps, repo URL, and
deployed commit SHA. The SHA also serves as the deployment version. [Send a deployment event](https://docs.datadoghq.com/api/latest/delivery-performance/send-a-deployment-event/)

## 3. Connect GitHub for commit and PR metadata

1. In the [Datadog US3 GitHub integration](https://us3.datadoghq.com/integrations/github/), go to **Configuration → Connect GitHub Account → Continue to GitHub.com**.
2. On GitHub, select the `jmowla` account. Choose **Only select repositories**, select `dora-github-actions-poc`, and click **Install & Authorize**.
3. Back in Datadog, select the installation and verify **Pull Request Information** meets its requirements. A custom app needs read access to **Contents** and **Pull requests**, plus
   the **Push**, **Pull request**, and **Pull request review** events. CI Visibility also needs **Actions: Read**.

[Datadog GitHub integration](https://docs.datadoghq.com/integrations/github/) · [DORA Git metadata setup](https://docs.datadoghq.com/delivery_performance/dora_metrics/setup/)

## 4. Enable CI Visibility for the repository

In Datadog US3, go to **Software Delivery → CI/CD Optimization → Add a Pipeline Provider → GitHub**. Open the `jmowla` account and enable CI Visibility for
`dora-github-actions-poc`. You can return to this setting under **CI/CD Optimization → Settings → GitHub Actions**. Once Datadog shows **CI is instrumented**, you can skip
**Continue to Test Setup**.
The PoC uses workflow, job, and step reporting. [GitHub Actions CI Visibility setup](https://docs.datadoghq.com/continuous_integration/pipelines/github/)

### Enable CI Visibility with curl

After authorizing the GitHub App, you can set the repo toggle through the US3 API. Use a Datadog personal or service access token with `ci_provider_settings_write`. Load the token as
`DD_BEARER_TOKEN` in your local shell. The request changes the repository toggle and leaves the separate account-wide toggle as configured.

```bash
ci_accounts_url='https://api.us3.datadoghq.com/api/v2/ci/github/accounts'
ci_repo_payload='{"data":{"type":"ci_github_account","attributes":{"account":"jmowla","host":"github.com","repository":{"name":"dora-github-actions-poc","enabled":true}}}}'
curl --fail-with-body -sS -X PATCH -H "Authorization: Bearer ${DD_BEARER_TOKEN:?Load the Datadog token first}" -H 'Content-Type: application/json' -d "$ci_repo_payload" "$ci_accounts_url"
```

Look for `dora-github-actions-poc` with `enabled: true` under `data.attributes.repositories` in the response. To inspect the settings separately, use a token with `integrations_read`
and run the GET below. Account and repository opt-ins appear as separate fields.

```bash
curl --fail-with-body -sS -H "Authorization: Bearer ${DD_BEARER_TOKEN:?Load the Datadog token first}" "$ci_accounts_url"
```

[Update GitHub CI Visibility status](https://docs.datadoghq.com/api/latest/ci-visibility-github-accounts/update-github-ci-visibility-status/)

## 5. Run the three releases

In **Actions → Datadog DORA PoC → Run workflow**, select `main` and check **Send the deployment event to Datadog**. For a dry run, uncheck it or pass `publish=false` with `gh`.
A dry run prints the DORA payload and can still appear in Pipeline Executions when CI Visibility is enabled.

```bash
gh workflow run deploy.yml --ref main -f publish=true --repo jmowla/dora-github-actions-poc
```

| Release | Change on `main` | Expected workflow result |
| --- | --- | --- |
| Healthy | Start with `health.txt` containing `ok`. | Deploy, event submission, and smoke check pass. |
| Breaking | Merge a PR that changes `health.txt` to `broken`. | Deploy and event submission pass. The smoke check fails. |
| Hotfix | Merge a PR that restores `ok`. Apply the `hotfix` label before merging. | Deploy, event submission, and smoke check pass. |

Run each release before merging the next one. Wait about a minute after the breaking run before dispatching the hotfix so the recovery interval is easy to see.
For each published run, the workflow records the deployment before the smoke check and runs `datadog-ci deployment mark` in the deploy job, even when the smoke check reports an unhealthy release.
The mark gives CI Visibility a deployment flag for the workflow. [Mark GitHub Actions jobs as deployments](https://docs.datadoghq.com/continuous_delivery/deployments/ciproviders/)

## 6. Verify the results in Datadog US3

1. In [DORA Metrics](https://us3.datadoghq.com/ci/dora), filter by service `dora-github-actions-poc`, environment `dora-poc`, and the time window of your runs.
2. Open **View Deployments**. Check that each deployment has the expected commit SHA and that the breaking release and hotfix show their PRs.
3. Open **View Change Failures**. Check that the breaking release is linked to the hotfix as a rollforward. With only those three releases in the window, expect one change failure out of three.
   Recovery time is the interval between completion of the breaking deploy and completion of the hotfix deploy.
4. Open a deployment and look for **CI Visibility → View them in CI Visibility**. The [verified
deployment](https://us3.datadoghq.com/ci/dora?deploymentId=github-1472446036-45732267109&detail=deployments)
   showed one pipeline for its HEAD commit. In the pipeline details, open the `deploy` job to see the deployment and smoke-check steps.
5. If the deployment panel shows **Pipeline data unavailable**, open [Pipeline Executions](https://us3.datadoghq.com/ci/pipeline-executions), set the time range to include the workflow run,
   and use the repository query below to check whether Datadog received it.

```text
ci_level:pipeline @git.repository.id:"github.com/jmowla/dora-github-actions-poc"
```
