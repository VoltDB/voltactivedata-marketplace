# Deploy with Helm

The Volt Active Decision Platform is published from one build in two forms: as a Google Cloud
Marketplace Kubernetes application (the **Deploy** button in the Cloud Console) and as the same
Helm chart in a public OCI repository. The **Deploy** button installs
a demonstration pipeline and schema with a handful of sizing options, while Helm gives you your own pipeline, your own schema, and every value in the chart. This page describes the Helm path.

The product is three things in one chart: 
**VoltSP**, the stream processing engine that runs your pipeline; 
**VoltDB**, the database, run by its operator; and the 
**Volt Management Center (VMC)**, the web console for the database. One license covers all of them,
and the product fetches it itself.

Billing is the same on both paths. Usage is reported through the reporting secret that Google Cloud
Marketplace creates for your entitlement, and the chart reads that secret however it was installed.

## Which path to use

| | Click to deploy | Helm |
|---|---|---|
| What you can configure | The deploy form: instance name, namespace, and the CPU and memory of the VoltSP pod and of the VoltDB node | Every value in the chart |
| Pipeline and schema | A demonstration pipeline that writes one event per second into a one-table demonstration schema | Your pipeline, your schema |
| Pods | One VoltSP pod, a one-node VoltDB cluster, and the VMC; no autoscaling | Replica counts, node count, and autoscaling as you set them |
| Reconfiguration | `helm upgrade` from this chart (see **Upgrade**) | `helm upgrade` |
| Helm release | Yes. The Marketplace deployer installs the chart as a Helm release named after the instance | A normal Helm release |

The deploy form is deliberately small. Use Helm for anything beyond a first look.

The following sections explain how to install one release into one namespace of your cluster. After the prerequisites, Steps 1 through 4
cover the installation in order: create the namespace, get the reporting secret, install the chart,
and check the deployment.

## Prerequisites

- A **purchased entitlement** for the product on Google Cloud Marketplace.
- **Outbound HTTPS** from the cluster to `gcp-controlplane.voltactivedata.com`. You do not need a
  Volt license file: the Metering Agent fetches the license from the Volt Control Plane (see
  **Licensing** below).
- A **GKE cluster** in a project linked to the billing account you bought the product with. That
  link is what gives the cluster access to the product's images: they live in Google's Marketplace
  registry at `gcr.io/cloud-marketplace/voltactivedata-public/volt-active-data`, and
  the chart points there, so your cluster pulls them directly — you do not copy images or create a
  pull secret. A cluster in a project billed to a different account cannot pull them, and its pods
  stay in `ImagePullBackOff`. If your nodes reach the internet through a proxy, allow `gcr.io`,
  the registry host in the image references above.

  Point `kubectl` at that cluster:
  ```bash
  gcloud container clusters get-credentials CLUSTER \
      --location LOCATION \
      --project PROJECT
  ```
- Helm 3, version 3.14 or later. The upgrade commands on this page use `--reset-then-reuse-values`, added in Helm 3.14. 
  Helm 4 is not supported yet.
- The **Application CRD** on the cluster, installed once per cluster:
  ```bash
  kubectl apply -f https://raw.githubusercontent.com/GoogleCloudPlatform/marketplace-k8s-app-tools/master/crd/app-crd.yaml
  ```
  The chart creates an `app.k8s.io` Application resource, which is what lists your instance under
  **Kubernetes Engine → Applications** in the Cloud Console with links to this documentation. Without
  the CRD the install fails before anything is created, reporting that there is no match for kind
  Application in `app.k8s.io/v1beta1`. Installing a CRD is a cluster-wide action; if you cannot do it,
  add `--set application.create=false` to the install command instead. Everything except the
  Applications entry works the same way.

The chart repository itself is public. Pulling the chart needs no authentication.

## Step 1: Create the namespace

Everything below goes into one namespace: the reporting secret, the release, and the pods.

```bash
kubectl create namespace voltdp
```

`voltdp` is an example — use any name you like. This page uses it throughout, so substitute yours
in the commands that follow.

## Step 2: Get the reporting secret

The reporting secret is the only per-customer input. Google Cloud Marketplace creates it; Volt never
issues one. It must live in the namespace you just created, because a Secret is only visible to pods
in its own namespace.

1. Open the product in the Cloud Console and choose **Deploy via command line** on the purchased
   entitlement.
2. Run the command that the console shows, with one addition. The console shows
   `kubectl apply -f service-account-key.yaml`, but the manifest names no namespace, so add
   `-n voltdp` to use the namespace from Step 1:
   ```bash
   kubectl apply -f service-account-key.yaml -n voltdp
   ```
   The command creates a Secret with three keys: `consumer-id`, `entitlement-id`, and
   `reporting-key`.
3. Note the Secret's name (`metadata.name` in the manifest, for example
   `volt-active-data-license-1234`). Despite the name, it is the reporting secret, not your Volt
   license. You pass it to Helm in the next step.

If you already deployed this product from the Cloud Console, do not install into its namespace: that
instance already is the Helm release of its namespace (see **Rules and limits**). Reconfigure it
with `helm upgrade` instead (see **Upgrade**); its namespace already holds the reporting secret.

Check what you have:

```bash
kubectl -n voltdp get secret REPORTING_SECRET_NAME -o jsonpath='{.data}' | tr ',' '\n'
```

All three keys must be present. The Metering Agent reports usage with `consumer-id` and
`reporting-key`, and reads `entitlement-id` to identify your purchase.

## Step 3: Install

```bash
helm install voltdp \
  oci://us-docker.pkg.dev/voltactivedata-public/charts/vsp-marketplace \
  --version PRODUCT_VERSION \
  --namespace voltdp \
  --set metering-agent.reporting.secretName=REPORTING_SECRET_NAME \
  --values my-values.yaml
```

- `PRODUCT_VERSION` is the full product version, `X.Y.Z`, for example `1.2.5`. The Marketplace
  listing shows only `X.Y` (for example `1.2`), and Helm needs the full number: `--version 1.2`
  fails with "not found". The chart version and the product version are the same number, and the
  chart's image defaults point at that version of the images. To find the newest version, list
  the versions Google Cloud Marketplace has published; the first line is the `PRODUCT_VERSION` to
  use:
  ```bash
  gcloud container images list-tags gcr.io/cloud-marketplace/voltactivedata-public/volt-active-data \
    --flatten=tags \
    --filter='tags~^[0-9]+[.][0-9]+[.][0-9]+$' \
    --format='value(tags)'
  ```
  Run it with an account of the project your cluster runs in.
- `REPORTING_SECRET_NAME` is the Secret from Step 2, in the same namespace as the release.
- No license is passed. A license value (`licenseXMLFile`) makes the install stop with an error
  that says the product is licensed only through the Control Plane.
- `my-values.yaml` is optional on the first install. Without it you get the demonstration pipeline,
  which writes one generated event per second into the `events` table of the demonstration schema,
  and a one-node VoltDB cluster. See **Configuration** below.

The release name (the first `voltdp` in the install command
above) is separate from the namespace name, so it does not have to match the namespace from
Step 1. It is yours to choose, too. It names the Helm release only: the
Kubernetes objects inside it have fixed names (`volt-streams`, `metering-agent`, `voltdb-cluster`,
`voltdb-vmc`, `voltdb-operator`), because VoltSP reaches the Metering Agent and the database at
fixed addresses. That is why only one release fits in a namespace.

## Step 4: Check the deployment

This step assumes an installation with the chart's defaults, that is, without a `my-values.yaml`
file, so the demonstration pipeline and a one-node database are running.

List the pods:

```bash
kubectl -n voltdp get pods
```

Five pods reach `Running` and `Ready`: `volt-streams-…`, `metering-agent-…`, `voltdb-operator-…`,
`voltdb-cluster-0`, and `voltdb-vmc-…`. The database takes one to two minutes on a first start.

VoltSP and the database pod first wait in `ContainerCreating` until the Metering Agent has written
the license into the Secret `marketplace-license`. The reason for a long wait is in the events
and in the Metering Agent log:

```bash
kubectl -n voltdp describe application voltdp
```

```bash
kubectl -n voltdp logs deployment/metering-agent -c metering-agent
```

VoltSP and the database start at the same time, and VoltSP keeps trying its first connection every
`client.connectRetryDelay` for up to `client.connectTimeout` of the pipeline's `voltdb-client`
resource (5 seconds and 10 minutes in the chart's pipeline), so the pipeline connects the moment
the database listens and needs no restart. Until then its log shows "No connections to cluster";
rows written in that window are retried by the sink's own `retry` settings.

Follow the startup in the VoltSP log:

```bash
kubectl -n voltdp logs deployment/volt-streams
```

VoltSP logs the license it loaded, including how long it has left, and then the pipeline it
started. If the VoltSP pod restarts, the log of the failed start states the cause:

```bash
kubectl -n voltdp logs deployment/volt-streams --previous
```

The demonstration pipeline writes into the database. Count its rows:

```bash
kubectl -n voltdp exec voltdb-cluster-0 -- sqlcmd --query='SELECT COUNT(*) FROM events'
```

The deployment also appears under **Kubernetes Engine → Applications**, where its side panel links
back to this documentation.

### Open the Volt Management Center

The VMC is the web console for the database cluster: tables, procedures, live statistics, and the
`sqlcmd`-style query window. It runs as a Service inside the cluster and is not exposed outside it.
Forward its port and open http://localhost:8080 in a browser:

```bash
kubectl -n voltdp port-forward svc/voltdb-vmc 8080:8080
```

With VoltDB security off, the chart's default, the console needs no login. Stop the port-forward
with Ctrl-C; nothing else changes.

## Configuration

Everything in the [VoltSP Helm chart](https://docs.voltactivedata.com/ActiveSP/) is available under
the `volt-streams` key, and everything in the
[VoltDB Helm chart](https://docs.voltactivedata.com/KubernetesAdmin/) under the `voltdb` key. The
settings below are the ones most installations change. If you use an AI coding agent, the
[`voltsp` and `volt-kubernetes` skills](https://github.com/VoltDB/volt-skills) walk it through
pipeline, schema, and Helm configuration — see the [README](./README.md).

```yaml
# my-values.yaml
volt-streams:
  streaming:
    # Provide exactly one of definition or className.
    pipeline:
      definition:
        version: "1"
        name: my-pipeline
        source:
          kafka:
            bootstrapServers: kafka:9092
            topicNames: input-topic
            groupId: my-pipeline
        sink:
          stdout: {}

  # Pod size. Keep the request equal to the limit unless you want the pod to burst.
  resources:
    requests:
      cpu: 8
      memory: 16Gi
    limits:
      cpu: 8
      memory: 16Gi

  replicaCount: 3

  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPUUtilizationPercentage: 75

voltdb:
  cluster:
    config:
      deployment:
        cluster:
          # Raise kfactor and the node count together; kfactor must stay below the node count.
          kfactor: 1
          sitesperhost: 4
      # Your schema, as SQL. Procedures written in Java go under classes as jars.
      schemas:
        schema.sql: |
          CREATE TABLE orders (id BIGINT NOT NULL, amount DECIMAL, PRIMARY KEY (id));
          PARTITION TABLE orders ON COLUMN id;
    clusterSpec:
      replicas: 3
      resources:
        requests:
          cpu: 4
          memory: 8Gi
        limits:
          cpu: 4
          memory: 8Gi
```

### VoltDB

The chart installs a one-node cluster: `voltdb.cluster.clusterSpec.replicas: 1`, `kfactor: 0`, two
sites per host, 2 CPU cores and 4Gi reserved and limited, a 10Gi volume, and command log and
automatic snapshots off. That is a demonstration database, not a durable one. For a real cluster
raise the node count and `kfactor` together, size the nodes, and turn on the durability features
you need in `voltdb.cluster.config.deployment`. The volume size cannot change after the first
install.

Your pipeline reaches the database at `voltdb-cluster-client:21212` inside the namespace, the
address the demonstration pipeline uses; see the `voltdb-client` resource in the chart's default
pipeline for the shape.

The VMC is on by default and is billed like the other pods, at half a core; size it with
`voltdb.vmc.resources`. It is only reachable by port-forwarding (see **Open the Volt Management
Center** above).

### What is billed

The Metering Agent reports the CPU limit of the VoltSP, VoltDB, and VMC containers, in
vCPU-seconds, for every second their pods run, whether or not they are ready: billing follows the
CPU limits, not how busy or healthy the pods are. The price per vCPU-second is on the listing's
Pricing tab.

Canceling the subscription in the Cloud Marketplace console does not uninstall the release, and a
release is billed for as long as it runs. To stop the charges, uninstall it; scaling VoltSP and
VoltDB to 0, as described below, still leaves the VMC billed.

### Stopping a component

The node count is the switch. Setting `voltdb.cluster.clusterSpec.replicas: 0` stops the database
and the bill for it while keeping its configuration and its volume; setting
`volt-streams.replicaCount: 0` does the same for VoltSP. With both at 0, the only pods left are the
VoltDB operator, the Metering Agent, and the VMC. Set the count back and `helm upgrade` to start
again.

### VoltSP pod size

For the VoltSP pod the chart reserves 4 CPU cores and 5Gi, and sets the same values as limits. The
VoltDB node is sized separately (see **VoltDB** above). Equal requests and
limits give the pod Guaranteed quality of service: VoltSP is not throttled below what it reserved,
and it is evicted only after pods that reserved less. Change both together. A request above its
limit is rejected when the pod is created, and a limit well above the request lets VoltSP burst
into memory the node has not reserved for it, which ends in an eviction under node pressure.

### Replicas, workers, and autoscaling

`replicaCount` is 1 and autoscaling is off by default. Enabling autoscaling creates a
HorizontalPodAutoscaler that then controls the replica count.

`volt-streams.streaming.parallelism` is the number of worker threads inside one pod, 1 by default.
Raise it to use more of the pod's CPU before adding pods.

### Application artifacts

A pipeline written in Java needs its jar on the classpath. Use `volt-streams.streaming.voltapps`
for a single jar, or `volt-streams.streaming.appVolumes` to mount a volume (for example a Cloud
Storage bucket through the GCS FUSE CSI driver) under `/volt-apps`.

### Licensing

The product is licensed only through the Volt Control Plane. The Metering Agent sends your
entitlement to `https://gcp-controlplane.voltactivedata.com`, receives a license for it, and writes
it into the Secret `marketplace-license`. VoltSP (`volt-streams.streaming.licenseSecretName`) and
VoltDB (`voltdb.cluster.clusterInit.licenseSecretRefName`) read that Secret. One license covers both.

The license is valid for a few days. The Metering Agent renews it every day while the subscription
is active, so a running release survives a Control Plane outage for at least a day. When the
subscription is canceled, renewal stops and VoltSP stops within three days.

Leave `volt-streams.streaming.licenseXMLFile`, `volt-streams.streaming.licenseServer`, and
`voltdb.cluster.config.licenseXMLFile` empty. A license file makes the install stop with an error.
To run with your own Volt license, install the upstream VoltSP and VoltDB charts instead.

### Values to leave alone

| Value | Why |
|---|---|
| `metering-agent.ubbagent.*`, `metering-agent.usage.*` | The billing dimension and the metered service name for this product. |
| `metering-agent.enabled` | Turning it off stops usage reporting, which is how the product is billed. |
| `volt-streams.podLabels`, `metering-agent.podLabels`, `voltdb.commonLabels` | Carry the `goog-partner-solution` label that Google requires on every pod of the product. |
| `voltdb.fullnameOverride`, `volt-streams.fullnameOverride` | The fixed object names the pipeline and the Metering Agent rely on. |
| `voltdb.cluster.clusterSpec.disableFinalizers`, `voltdb.cluster.clusterSpec.deletePVC` | With finalizers on, the operator must be running when the `VoltDBCluster` is deleted; an uninstall removes both at once and can leave the cluster half-deleted for good. See **Uninstall**. |

## Upgrade

Use `helm upgrade` to move a release to a new product version, to change its configuration, or
both. The command takes the release name and the namespace from the installation:

```bash
helm upgrade voltdp \
  oci://us-docker.pkg.dev/voltactivedata-public/charts/vsp-marketplace \
  --version NEW_PRODUCT_VERSION \
  --namespace voltdp \
  --reset-then-reuse-values \
  --values my-values.yaml
```

`--reset-then-reuse-values` keeps every value the release was installed with — the reporting secret
name and, for an instance deployed from the Cloud Console, the sizes and image tags set on the
form — and takes the new chart version's defaults for the rest. For a Helm installation that
includes its images; for an instance deployed from the Cloud Console it does not (see below). Pass
`--values` or `--set` only for what you change. Do not use `--reuse-values` for a version upgrade:
it also keeps the previous version's chart defaults, so the images stay at the old version. Without
either flag, an upgrade with `--values` or `--set` starts from the chart's defaults and what you
pass, and the reporting secret name is missing.

**An instance deployed from the Cloud Console is a Helm release too**, named after the instance and
living in the namespace you chose on the form; `helm get values RELEASE -n NAMESPACE` shows what the
form set. To change its configuration, use the first command in this section with the instance name
as the release name. The form also sets the tags of all six images, and `--reset-then-reuse-values`
keeps them, so a version upgrade must set the tags as well:

```bash
helm upgrade RELEASE \
  oci://us-docker.pkg.dev/voltactivedata-public/charts/vsp-marketplace \
  --version NEW_PRODUCT_VERSION \
  --namespace NAMESPACE \
  --reset-then-reuse-values \
  --set volt-streams.image.tag=NEW_PRODUCT_VERSION \
  --set voltdb.cluster.clusterSpec.image.tag=NEW_PRODUCT_VERSION \
  --set voltdb.operator.image.tag=NEW_PRODUCT_VERSION \
  --set voltdb.vmc.image.tag=NEW_PRODUCT_VERSION \
  --set metering-agent.image.tag=NEW_PRODUCT_VERSION \
  --set metering-agent.ubbagent.image.tag=NEW_PRODUCT_VERSION
```

Without these `--set` flags the upgrade succeeds, but every pod keeps the previous version's image.
Deleting the instance in the Cloud Console removes the release as installed; revisions your own
`helm upgrade` created afterwards are removed by `helm uninstall`.

**Upgrading from a release installed before chart version 1.0.0** fails with an error about the
Deployment selector being immutable. That version added a required Google label to the VoltSP pods,
and the chart it is built on copies pod labels into the Deployment's selector, which Kubernetes does
not allow to change. Uninstall and install again:

```bash
helm uninstall voltdp --namespace voltdp
```

The reporting secret survives an uninstall, so reinstall with the same command as a first install.
Usage is not reported while nothing is running; nothing else is lost, because the release holds no
state of its own.

## Uninstall

The database holds its rows in memory, and by default nothing writes them to the volume while it
runs. **To keep your data, stop the database first**, with the version you have installed. The
operator then saves a snapshot to the volume, and a reinstall in the same namespace restores it:

```bash
helm upgrade voltdp \
  oci://us-docker.pkg.dev/voltactivedata-public/charts/vsp-marketplace \
  --version INSTALLED_VERSION \
  --namespace voltdp \
  --reset-then-reuse-values \
  --set voltdb.cluster.clusterSpec.replicas=0

kubectl -n voltdp wait --for=delete pod \
  --selector=voltdb-cluster-name=voltdb-cluster --timeout=5m
```

Without this step the volume stays, but the database comes back without your rows.

Then uninstall the release:

```bash
helm uninstall voltdp --namespace voltdp
```

This removes the release: VoltSP, the Metering Agent, the VoltDB operator, the VMC, and the
`VoltDBCluster` object. The database's StatefulSet, its pod, and its Services go with the
`VoltDBCluster`, because the operator marks them as owned by it and Kubernetes deletes owned objects
together with their owner, whether or not the operator is still running. Usage reporting stops when
the pods stop; the entitlement itself is canceled in the Cloud Marketplace console, not here.

Three things stay behind on purpose:

- **The license Secret `marketplace-license`.** The Metering Agent created it, not Helm. Delete it
  with `kubectl -n voltdp delete secret marketplace-license`.
- **The reporting secret.** Marketplace created it, and you need it again to reinstall into the same
  namespace.
- **The VoltDB volume, with the snapshot, if you saved one.** The persistent volume claim is not in
  the chain of owned objects, for two reasons. A StatefulSet does not own the volume claims it
  creates, so deleting it leaves them. And the operator can delete the claims itself
  (`deletePVC: true`), but only through a finalizer that runs while the operator is alive; an
  uninstall deletes the operator and the `VoltDBCluster` at the same moment, so that finalizer could leave the
  `VoltDBCluster` half-deleted for good. The chart therefore sets
  `voltdb.cluster.clusterSpec.disableFinalizers: true`, and the volume is yours to delete.

A click-to-deploy instance deleted from the Cloud Console also leaves the volume, with two
differences: the reporting secret the console created is deleted with the instance, and the
cluster-wide `ClusterRole` and `ClusterRoleBinding` named `voltdb-cluster-nodes-NAMESPACE` stay
behind. Delete them once the instance is gone:

```bash
kubectl delete clusterrolebinding,clusterrole voltdb-cluster-nodes-NAMESPACE
```

To delete the volume and everything on it, once the database pod is gone:

```bash
kubectl -n voltdp delete pvc \
  --selector=voltdb-cluster-name=voltdb-cluster
```

Deleting the namespace deletes it too. The disk behind the claim is deleted with it (GKE's default
storage class reclaims on delete).

## Rules and limits

- **One release per namespace.** The Kubernetes object names are fixed, so a second release in the
  same namespace collides with the first.
- **An instance deployed from the Cloud Console already is the release of its namespace.** Do not
  install a second one there; reconfigure the existing one with `helm upgrade` (see **Upgrade**).
- **The reporting secret must be in the release's namespace.** A Secret in another namespace is not
  visible to the pods.

## Support

- VoltSP documentation: https://docs.voltactivedata.com/ActiveSP/
- VoltDB on Kubernetes: https://docs.voltactivedata.com/KubernetesAdmin/
- Volt Active Data: https://www.voltactivedata.com
