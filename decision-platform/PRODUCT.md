# Volt Active Decision Platform

Volt's stream processing engine and its database in one deployment: **VoltSP** runs your pipeline,
**VoltDB** stores and serves what the pipeline decides, and the **Volt Management Center (VMC)**
shows you the database as it runs. One license covers all of them; one subscription bills them.

## What gets deployed

| Component | What it does |
|---|---|
| **VoltSP** | Runs your pipeline. One pod by default, sized from the deploy form. |
| **VoltDB** | The database, as a one-node cluster by default, sized from the deploy form. Its operator runs next to it and manages it. |
| **Volt Management Center** | The web console for the database: tables, procedures, live statistics, a query window. Reached by port-forwarding, see below. |
| **Metering Agent** | Reports the declared CPU of the VoltSP, VoltDB and VMC pods to Google Cloud so the subscription is billed. |
| **Usage-based billing agent** | Sidecar that delivers those reports to Google's Service Control API. |

A click-to-deploy install runs a demonstration pipeline that writes one generated event per second
into the `events` table of a one-table demonstration schema, so that a new instance comes up
licensed, healthy and visibly working without any configuration. Your own pipeline and schema are
deployed with Helm — see
[HELM.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/HELM.md).
The instance is a Helm release named after it, so `helm upgrade` reconfigures it in place.

The database keeps its data only while its pod runs: command logging and automatic snapshots are
off, so a pod restart, including one caused by a GKE node upgrade, brings it back empty. Turn them
on with Helm before you store data you want to keep — see the VoltDB section of
[HELM.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/HELM.md#voltdb).

## First steps after deploying

1. Point `kubectl` at the cluster you deployed into. Take the cluster name and location from the
   instance's page in the Cloud Console:
   ```bash
   gcloud container clusters get-credentials CLUSTER \
     --location LOCATION \
     --project PROJECT
   ```
2. Check that the five pods are running: `kubectl -n NAMESPACE get pods`. The database takes one
   to two minutes on a first start; VoltSP waits for it.
3. Read the VoltSP log to confirm the license loaded and the pipeline started:
   `kubectl -n NAMESPACE logs deployment/volt-streams`. VoltSP and VoltDB stay in
   `ContainerCreating` until the Metering Agent has written the license (see **Licensing**).
4. Open the Volt Management Center. It is a service inside your cluster, not exposed to the
   internet; forward its port and open http://localhost:8080 in a browser:
   ```bash
   kubectl -n NAMESPACE port-forward svc/voltdb-vmc 8080:8080
   ```
   The `events` table fills at one row per second while the demonstration pipeline runs. Stop the
   port-forward with Ctrl-C.
5. Replace the demonstration pipeline and schema with your own, using
   [HELM.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/HELM.md).

`NAMESPACE` is the namespace you chose on the deploy form.

## Licensing

The license is issued automatically; there is nothing to request or paste. After the install, the
Metering Agent asks the Volt Control Plane at `https://gcp-controlplane.voltactivedata.com` for a
license for your entitlement and writes it into the Secret `marketplace-license`. One license
covers VoltSP and VoltDB. Their pods wait in `ContainerCreating` until that Secret exists. The
reason for a long wait is in the instance's events and in the Metering Agent log:

```bash
kubectl -n NAMESPACE describe application INSTANCE_NAME
```

```bash
kubectl -n NAMESPACE logs deployment/metering-agent -c metering-agent
```

The license is valid for a few days and the Metering Agent renews it every day while the
subscription is active, so a running instance survives a Control Plane outage of at least a day.
The cluster needs outbound HTTPS to `gcp-controlplane.voltactivedata.com`. When the subscription is
canceled, renewal stops and VoltSP stops within three days.

## Billing

Usage is metered in your cluster and reported to Google Cloud: the CPU limit of each VoltSP, VoltDB
and VMC pod, in vCPU-seconds, for every second the pod runs, whether or not it is healthy. The bill
follows the sizes you chose on the deploy form, at the price on the listing's Pricing tab, and
appears on your Google Cloud bill under this product's subscription.

Canceling the subscription in the Cloud Marketplace console does not delete the deployment, and a
deployment is billed for as long as it runs. To stop the charges, delete the deployment. The
database's volume stays until you remove it, but it holds your rows only if you stop the database
before you delete the deployment;
[HELM.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/HELM.md#uninstall)
gives the commands.

## Documentation and support

- Command-line deployment: [README.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/README.md)
- Deploying with Helm, configuring pipelines and schemas: [HELM.md](https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/HELM.md)
- VoltSP product documentation: https://docs.voltactivedata.com/ActiveSP/
- VoltDB on Kubernetes: https://docs.voltactivedata.com/KubernetesAdmin/
- Volt Active Data: https://www.voltactivedata.com
