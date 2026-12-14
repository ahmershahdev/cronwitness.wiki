<p align="center"><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-logo.png" width="128" alt="CronWitness logo"></p>

# CronWitness

[Public website](https://cronwitness.ahmershah.dev/) ·
[Source repository](https://github.com/ahmershahdev/cronwitness)

CronWitness verifies what scheduled Kubernetes Jobs produced. A Witness names a CronJob and declares expectations
for the resulting rows, objects, or HTTP responses. The operator records a Kubernetes outcome and a separate output verdict.

| Learn | Use |
| --- | --- |
| [Architecture](Architecture) | [Install and run](Install-and-run) |
| [Verdicts and history](Verdicts-and-history) | [Testing and development](Testing-and-development) |

<table>
  <tr><th>Witnessed CronJobs</th><th>Run history</th></tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-witnesses.png" width="430" alt="Latest verdict in the Witness list"></td>
    <td><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-run-history.png" width="430" alt="Run history for a zero-row export"></td>
  </tr>
  <tr><th>Confirmed check</th><th>CronJob detail panel</th></tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-confirmed.png" width="430" alt="Successful output check and row count"></td>
    <td><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-cronjob.png" width="430" alt="CronWitness panel on the CronJob detail page"></td>
  </tr>
</table>

The screenshots come from a sample export in a disposable cluster.

## Walkthrough and write-ups

[Project page](https://ahmershah.dev/projects/cronwitness) ·
[Narrated walkthrough (1:15)](https://ahmershah.dev/projects/cronwitness/walkthrough-720.mp4) ·
[Engineering case study](https://ahmershah.dev/blogs/cronwitness-case-study-kubernetes-job-output) ·
[A Row Count Has a Timestamp Too](https://ahmershah.dev/blogs/a-row-count-has-a-timestamp-too)

The [Helm chart](https://artifacthub.io/packages/helm/cronwitness/cronwitness) and [Headlamp plugin](https://artifacthub.io/packages/headlamp/cronwitness-headlamp/cronwitness) are available on Artifact Hub.

The walkthrough uses a disposable kind fixture. It compares two completed Jobs in Headlamp
and opens the recorded measurement for each. The [kind demo](https://github.com/ahmershahdev/cronwitness/blob/main/docs/demo.md) reproduces the PostgreSQL checks.
