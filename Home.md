<p align="center"><img src="https://raw.githubusercontent.com/ahmershahdev/cronwitness/main/docs/assets/cronwitness-logo.png" width="128" alt="CronWitness logo"></p>

# CronWitness

[Public website](https://ahmershahdev.github.io/cronwitness/) ·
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
