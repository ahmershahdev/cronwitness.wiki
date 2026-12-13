# Install and run

Install the operator in the namespace containing your CronJobs.

```sh
helm upgrade --install cronwitness oci://ghcr.io/ahmershahdev/charts/cronwitness \
  --namespace default --wait
```

Create a Witness pointing to an existing CronJob. Apply the
[installation guide](https://github.com/ahmershahdev/cronwitness/blob/main/docs/install.md) for namespace permissions,
individual Secret names, history storage, and Prometheus.

For a first run, follow the [kind demo](https://github.com/ahmershahdev/cronwitness/blob/main/docs/demo.md). It records
two example Jobs and compares the observed row counts with the Witness expectations.

Install the [Headlamp plugin](https://artifacthub.io/packages/headlamp/cronwitness-headlamp/cronwitness) to see these
results from your cluster sidebar. [Archive signature and permissions](https://github.com/ahmershahdev/cronwitness/blob/main/docs/headlamp.md)
