# Verdicts and history

| Verdict | What it means |
| --- | --- |
| Confirmed | Output met the configured expectations. |
| Doubtful | Output met the limits but differed from its established baseline. |
| Contradicted | At least one expectation failed. |
| Unverified | CronWitness could not run or finish a check. |

The Kubernetes Job outcome is stored separately. In Headlamp, open **CronWitness**, select a Witness, and choose
a row in **Run history** to view its measurements. The built-in CronJob details page links to the same history.

The read-only API serves `/v1/witnesses` and `/v1/witnesses/{witness_uid}/runs`. Specify a page size and pass the
returned `nextCursor` to continue. [API contract](https://github.com/ahmershahdev/cronwitness/blob/main/docs/generated/openapi.json)
