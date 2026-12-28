# Volt Active Decision Platform on AWS Marketplace

The Volt Active Decision Platform is a Helm chart that you install into your own Amazon EKS
cluster. It contains three products:

- **VoltSP**, the stream processing engine that runs your pipeline;
- **VoltDB**, the database, run by its Kubernetes operator;
- the **Volt Management Center (VMC)**, the web console for the database.

One Volt license covers all of them, and the product fetches it itself: you do not need a license
file. A metering agent in the same release gets the license and reports usage to AWS Marketplace.
The charges appear on your AWS bill.

This page describes the whole installation. After you subscribe, the product's launch page in AWS
Marketplace shows the same commands with your product version filled in.

## Setup script: prerequisites and steps 1 to 3

The script below runs the prerequisite checks and steps 1 to 3 in one go:

1. Save the block below as `volt-aws-setup.sh`.
2. In the settings at the top of the file, set `REGION` and `CLUSTER` to your cluster's region and
   name. If the subscribed account is not your default AWS profile, also set `AWS_PROFILE`.
3. Run it:

```bash
bash volt-aws-setup.sh
```

- A failed step stops the script with its error. Fix the cause and run the script again.
- It points `kubectl` at the cluster, so later commands on this page use that cluster.
- It can be run again. If the service account `metering-agent` already exists, the script sets its
  policies again. This repairs a role created with an earlier version of this page, which named
  only `AWSMarketplaceMeteringRegisterUsage`; that policy does not allow `MeterUsage`, and the
  metering agent requests no license without it.
- The registry login lasts 12 hours. Step 4, `helm install`, stays a manual step; the script ends
  with it as a comment.

```bash
#!/usr/bin/env bash
# Volt Active Decision Platform on AWS Marketplace: the prerequisite checks and steps 1 to 3 of
# https://github.com/VoltDB/voltactivedata-marketplace/blob/main/decision-platform/aws/HELM.md
set -euo pipefail

# ---- settings ----------------------------------------------------------------------------------
REGION=us-east-1                 # your cluster's region
CLUSTER=my-cluster               # your cluster's name
# export AWS_PROFILE=my-profile  # the subscribed account, if it is not your default profile
# -------------------------------------------------------------------------------------------------

NAMESPACE=volt
REGISTRY=709825985650.dkr.ecr.us-east-1.amazonaws.com

echo "==> Tools"
for tool in aws kubectl eksctl helm; do
  command -v "$tool" >/dev/null || { echo "FAIL: $tool is not installed"; exit 1; }
done
helm_version="$(helm version --template '{{.Version}}')"
case "$helm_version" in
  v3.[0-7].*) echo "FAIL: Helm $helm_version cannot pull from an OCI registry; use Helm 3.14 or a later Helm 3"; exit 1 ;;
  v3.[89].*|v3.1[0-3].*) echo "FAIL: Helm $helm_version has no --reset-then-reuse-values, which upgrades need; use Helm 3.14 or a later Helm 3"; exit 1 ;;
  v4.*) echo "FAIL: Helm $helm_version is not supported yet; use Helm 3.14 or a later Helm 3"; exit 1 ;;
esac

echo "==> AWS identity (the subscribed account)"
aws sts get-caller-identity \
  --query Arn \
  --output text

echo "==> Point kubectl at $CLUSTER in $REGION"
aws eks update-kubeconfig \
  --region "$REGION" \
  --name "$CLUSTER"

echo "==> Default StorageClass"
default_class="$(kubectl get storageclass \
  -o jsonpath='{range .items[?(@.metadata.annotations.storageclass\.kubernetes\.io/is-default-class=="true")]}{.metadata.name}{" "}{end}')"
[ -n "$default_class" ] || { echo "FAIL: no default StorageClass, see Prerequisites"; exit 1; }
echo "$default_class"

echo "==> IAM OIDC provider"
eksctl utils associate-iam-oidc-provider \
  --region "$REGION" \
  --cluster "$CLUSTER" \
  --approve

echo "==> Step 1: namespace $NAMESPACE"
kubectl get namespace "$NAMESPACE" >/dev/null 2>&1 || kubectl create namespace "$NAMESPACE"

echo "==> Step 2: service account metering-agent"
policies=(
  --attach-policy-arn arn:aws:iam::aws:policy/AWSMarketplaceMeteringFullAccess
  --attach-policy-arn arn:aws:iam::aws:policy/AWSMarketplaceMeteringRegisterUsage
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AWSLicenseManagerConsumptionPolicy
)
eksctl create iamserviceaccount \
  --region "$REGION" \
  --cluster "$CLUSTER" \
  --namespace "$NAMESPACE" \
  --name metering-agent \
  "${policies[@]}" \
  --approve \
  --override-existing-serviceaccounts
# create skips an account that already exists; update sets the policies on it.
eksctl update iamserviceaccount \
  --region "$REGION" \
  --cluster "$CLUSTER" \
  --namespace "$NAMESPACE" \
  --name metering-agent \
  "${policies[@]}" \
  --approve

echo "==> Step 3: log Helm in to the product's registry"
aws ecr get-login-password \
  --region us-east-1 \
  | helm registry login \
  --username AWS \
  --password-stdin "$REGISTRY"

echo "==> Done. Next: step 4, helm install"
# Step 4, by hand, with PRODUCT_VERSION from the launch page:
# helm install volt \
#   oci://709825985650.dkr.ecr.us-east-1.amazonaws.com/volt-active-data-v4sd-test/volt-active-decision-platform \
#   --version PRODUCT_VERSION \
#   --namespace volt
```

## Prerequisites

- **A subscription** to the product in AWS Marketplace, in the AWS account that owns the cluster.
  The subscription gives that account access to the product's chart and images, and the license is
  issued only to the account that subscribed. A subscription shared from another account of your AWS
  Organization gets no license.
- **Outbound HTTPS** from the cluster to:
  - `aws-controlplane.voltactivedata.com`, the Volt Control Plane, which issues the license (see
    **Licensing**);
  - AWS STS and the AWS Marketplace Metering Service in the cluster's region;
  - the product's registry in `us-east-1` (step 3).
- **An Amazon EKS cluster** with:
  - an IAM OIDC provider, which the metering agent's IAM role needs (step 2);
  - a default StorageClass that provisions EBS volumes, for example through the Amazon EBS CSI
    driver add-on. VoltDB keeps its data on a persistent volume. `kubectl get storageclass` must
    show one class marked `(default)`.
- **Kubernetes permissions** to create cluster-wide objects: the chart installs a
  CustomResourceDefinition, ClusterRoles and ClusterRoleBindings.
- **Tools:** the AWS CLI, `kubectl` pointed at the cluster, `eksctl`, and Helm 3, version 3.14 or
  later. Helm 3.8 is the first version that pulls from an OCI registry, and the upgrade commands on
  this page use `--reset-then-reuse-values`, added in Helm 3.14. Helm 4 is not supported yet.
- **AWS profile:** if the subscribed account is not your default AWS CLI profile, select it with
  `export AWS_PROFILE=NAME`, where `NAME` is a profile in `~/.aws/config`. The commands below use
  it.

Point `kubectl` at the cluster:

```bash
aws eks update-kubeconfig \
  --region REGION \
  --name CLUSTER
```

`REGION` and `CLUSTER` are your cluster's region and name. They are used in the commands below.

## 1. Create the namespace

The release, the metering agent's service account and all pods go into one namespace. This page
uses `volt`, the namespace the launch page uses.

```bash
kubectl create namespace volt
```

## 2. Create the metering agent's service account

The metering agent reports usage with an IAM role for a Kubernetes service account (IRSA). AWS
Marketplace accepts usage on EKS only from such a role. The agent also uses this role to prove your
AWS account to the Volt Control Plane when it requests the license. The chart does not create the
service account; you create it once per cluster and namespace.

If the cluster has no IAM OIDC provider yet:

```bash
eksctl utils associate-iam-oidc-provider \
  --region REGION \
  --cluster CLUSTER \
  --approve
```

Then create the service account `metering-agent`. This is the command the launch page shows, with
the region added:

```bash
eksctl create iamserviceaccount \
  --region REGION \
  --cluster CLUSTER \
  --namespace volt \
  --name metering-agent \
  --attach-policy-arn arn:aws:iam::aws:policy/AWSMarketplaceMeteringFullAccess \
  --attach-policy-arn arn:aws:iam::aws:policy/AWSMarketplaceMeteringRegisterUsage \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AWSLicenseManagerConsumptionPolicy \
  --approve \
  --override-existing-serviceaccounts
```

The name must be `metering-agent`, and the account must be in the release's namespace. The only
permission the metering agent needs is `aws-marketplace:MeterUsage`, which
`AWSMarketplaceMeteringFullAccess` allows; the other two policies are part of the command AWS
generates on the launch page. If the service account already exists,
`--override-existing-serviceaccounts` adds the role to it.

## 3. Log in to the product's registry

The chart and the images are in the AWS Marketplace registry in `us-east-1`. Log Helm in with the
credentials of the subscribed AWS account:

```bash
aws ecr get-login-password \
  --region us-east-1 \
  | helm registry login \
  --username AWS \
  --password-stdin 709825985650.dkr.ecr.us-east-1.amazonaws.com
```

The cluster pulls the images itself; you do not copy images or create a pull secret. A cluster in
another region pulls them from `us-east-1` too.

## 4. Install

```bash
helm install volt \
  oci://709825985650.dkr.ecr.us-east-1.amazonaws.com/volt-active-data-v4sd-test/volt-active-decision-platform \
  --version PRODUCT_VERSION \
  --namespace volt \
  --values my-values.yaml
```

- `PRODUCT_VERSION` is the version shown on the launch page. This page describes `1.2.25` and later.
- No license is passed. A license value (`licenseXMLFile`) makes the install stop with an error, see
  **Licensing**.
- `my-values.yaml` is optional on the first install; without it, leave out the `--values` line. You
  then get a demonstration pipeline, which writes one generated event per second into the `events`
  table of a demonstration schema, and a one-node VoltDB cluster. See **Configuration** for an
  example file.

`helm install` does not wait for the license: the metering agent requests it after the install. Step
5 shows how to check it.

The release name (`volt` above) names the Helm release only. The Kubernetes objects inside it have
fixed names (`volt-streams`, `metering-agent`, `voltdb-cluster`, `voltdb-vmc`, `voltdb-operator`),
because VoltSP reaches the database at a fixed address. So one namespace holds one release.

## 5. Check the deployment

```bash
kubectl -n volt get pods
```

With the default values, five pods reach `Running` and `Ready`: `volt-streams-…`,
`metering-agent-…`, `voltdb-operator-…`, `voltdb-cluster-0` and `voltdb-vmc-…`. The database takes
one to two minutes on a first start.

VoltSP and the database first wait in `ContainerCreating` until the metering agent has written the
license into the Secret `marketplace-license`. The metering agent is not `Ready` until then. If they
keep waiting, see **If the license does not arrive** below.

VoltSP and the database then start at the same time. VoltSP retries its first connection to the
database for up to 10 minutes, so the pipeline connects as soon as the database listens. Until then
its log shows "No connections to cluster".

```bash
kubectl -n volt logs deployment/volt-streams
```

VoltSP logs the license it loaded, with its remaining time, and then the pipeline it started.
`Ready` on the VoltSP pod means only that the process runs, so look for the started pipeline in
this log. If the VoltSP pod restarts, `--previous` shows the log of the failed run.

```bash
kubectl -n volt logs deployment/metering-agent
```

The metering agent logs each license renewal and one usage record per hour, with the record ID that
AWS returned. It also logs every error it gets from AWS or from the Volt Control Plane.

The demonstration pipeline, which runs with the default values, writes into the database. Count its
rows:

```bash
kubectl -n volt exec voltdb-cluster-0 -- sqlcmd --query='SELECT COUNT(*) FROM events'
```

### If the license does not arrive

The metering agent retries every minute and writes the cause as a Warning event on its own pod:

```bash
kubectl -n volt describe pod \
  --selector=app.kubernetes.io/name=metering-agent
```

| Event reason | Cause | What to do |
|---|---|---|
| `MeteringCheckFailed` | The test usage call before the first license request failed; it bills nothing. The service account has no IAM role, the role does not allow `MeterUsage`, or the account has no subscription. | Read the message. For the role, run the setup script again: it also repairs an existing role. Without a subscription, subscribe in the account that owns the cluster. |
| `AgreementNotActive` | The AWS account of the agent's IAM role has no active subscription to the product. The message names the account. | Subscribe in that account. If it is the wrong account, create the role in the subscribed one (step 2). |
| `CallerIdentityNotVerified` | The agent could not sign its request with the IAM role, or AWS STS did not confirm it. | Read the message. Check the role (step 2) and outbound HTTPS to AWS STS. |
| `ControlPlaneUnreachable` | The Volt Control Plane did not answer, or returned a server error. | Allow outbound HTTPS to `aws-controlplane.voltactivedata.com`. If it is allowed, wait: the agent keeps trying. |
| `BillingNotActive` | AWS has not accepted the agent's latest usage record, or a reinstalled release has not sent one yet. | The agent's log shows the error from AWS. After a reinstall, wait: the agent sends a record every hour and gets the license after it. |
| `ForeignSecret` | A Secret `marketplace-license` without the metering agent's label is already in the namespace. | Check what uses it. If nothing does, delete it. Otherwise uninstall this release, which leaves that Secret alone, and install into another namespace. |

- **Event reason**: the `Reason` column of the pod's events.
- **Cause**: what the metering agent found.
- **What to do**: the fix. The next attempt follows within a minute.

For any other reason, read the message. If the event keeps coming back, send the message to
`cloudsales@voltactivedata.com`.

A pod gets its IAM role only when it is created. If you added the role to the service account after
the install, restart the metering agent:

```bash
kubectl -n volt rollout restart deployment/metering-agent
```

If there is no metering agent pod at all, the service account `metering-agent` is probably missing
in the namespace. The events of the agent's ReplicaSet say so:

```bash
kubectl -n volt describe replicaset \
  --selector=app.kubernetes.io/name=metering-agent
```

Create the service account (step 2), then restart the metering agent with the command above.

### Open the Volt Management Center

The VMC is the web console for the database: tables, procedures, live statistics and a query
window. It runs as a Service inside the cluster and is not exposed outside it. Forward its port and
open http://localhost:8080 in a browser:

```bash
kubectl -n volt port-forward svc/voltdb-vmc 8080:8080
```

With VoltDB security off, which is the chart's default, the console needs no login. Stop the
port-forward with Ctrl-C.

## Billing

The product has one price dimension, **vCPU seconds**. The metering agent measures the CPU that each
VoltSP, VoltDB and VMC pod declares (its CPU limit, or its request when no limit is set), for every
second the pod runs, and reports the total to AWS Marketplace once per hour. The VoltDB operator
and the metering agent are not billed. The charges appear on your AWS bill under this product.

Each installation has its own metering agent. It bills only the VoltSP, VoltDB and VMC pods of its
own release, in its own namespace; other pods in the namespace or the cluster are not billed. Two
installations in one AWS account report their usage separately.

So the bill follows the sizes you set: 2 vCPU for VoltSP, 4 vCPU per VoltDB node and half a vCPU for
the VMC by default. A product with 0 pods is not billed, see **Stopping a component**. A pod that
still waits for the license in `ContainerCreating` is not billed either.

Usage is billed for as long as the pods run, whether or not they are ready. Cancelling the
subscription does not stop them. To stop the charges, uninstall the release, see **Uninstall**.

## Configuration

Everything in the [VoltSP Helm chart](https://docs.voltactivedata.com/ActiveSP/) is available under
the `volt-streams` key, and everything in the
[VoltDB Helm chart](https://docs.voltactivedata.com/KubernetesAdmin/) under the `voltdb` key. The
settings below are the ones most installations change. If you use an AI coding agent, the
[`voltsp` and `volt-kubernetes` skills](https://github.com/VoltDB/volt-skills) help it with
pipeline, schema and Helm configuration.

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

  # Pod size. Keep the request equal to the limit.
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
sites per host, 4 vCPU and 4Gi reserved and limited, a 10Gi volume, and command log and automatic
snapshots off. That is a demonstration database, not a durable one: a pod restart loses the rows
written since the last clean stop (see **Stopping a component**). For a real cluster, raise the node
count and `kfactor` together, size the nodes, and turn on the durability features you need in
`voltdb.cluster.config.deployment`. The volume size cannot change after the first install.

Your pipeline reaches the database at `voltdb-cluster-client:21212` inside the namespace. The
`voltdb-client` resource in the chart's default pipeline shows the format.

The VMC is on by default and is billed like the other pods, at half a vCPU; size it with
`voltdb.vmc.resources`.

### Stopping a component

The pod count stops a component. `voltdb.cluster.clusterSpec.replicas: 0` stops the database and its
billing, and keeps its configuration and its data: the operator saves a snapshot to the volume
before it stops the pod. `volt-streams.replicaCount: 0` stops VoltSP and its billing. The VMC keeps
running and is still billed. Set the count back and run `helm upgrade` to start again.

### Pod size

The chart reserves 2 vCPU and 2Gi for VoltSP and sets the same values as limits. Equal requests and
limits give the pod Guaranteed quality of service: VoltSP is not throttled below what it reserved,
and it is evicted only after pods that reserved less. Change both together. You are billed for the
limit.

### Replicas, workers and autoscaling

`replicaCount` is 1 and autoscaling is off by default. Enabling autoscaling creates a
HorizontalPodAutoscaler, which then controls the replica count.

`volt-streams.streaming.parallelism` is the number of worker threads inside one pod, 1 by default.
Raise it to use more of the pod's CPU before you add pods.

### Application artifacts

A pipeline written in Java needs its jar on the classpath. Use `volt-streams.streaming.voltapps`
for a single jar, or `volt-streams.streaming.appVolumes` to mount a volume under `/volt-apps`, for
example an Amazon S3 bucket through the Mountpoint for Amazon S3 CSI driver.

Name the pipeline's class in `volt-streams.streaming.pipeline.className`, and set
`volt-streams.streaming.pipeline.definition` to `null`. That removes the demonstration pipeline; with
both values set, the install stops with an error.

### Licensing

The product is licensed only through the Volt Control Plane. The metering agent sends a request
signed with its IAM role to `https://aws-controlplane.voltactivedata.com`, which checks your AWS
account and its subscription and returns a license. The agent writes it into the Secret
`marketplace-license`, and VoltSP and VoltDB read it from there.

The license is valid for a few days. The metering agent renews it every day while the subscription
is active and AWS accepts the usage records, so a running release survives a Control Plane outage of
at least a day. After the subscription is cancelled the license is not renewed, and VoltSP stops
within four days.

Leave `volt-streams.streaming.licenseXMLFile`, `volt-streams.streaming.licenseServer` and
`voltdb.cluster.config.licenseXMLFile` empty. A value in any of them makes the install stop with an
error. To run with your own Volt license, install the upstream VoltSP and VoltDB charts instead.

The license does not include in-service upgrades (ISSU) or Active(N) cross-datacenter replication
(XDCR). They are available only with an Enterprise private offer.

### Values to leave alone

| Value | Why |
|---|---|
| `metering-agent.*` | The product code, the price dimension, the billed pods, the service account and the Control Plane address. Changing them stops usage reporting or the license. |
| `volt-streams.streaming.licenseSecretName`, `voltdb.cluster.clusterSpec.clusterInit.licenseSecretRefName` | The Secret the metering agent writes the license into. With another name, VoltSP or VoltDB does not start. |
| `volt-streams.podLabels`, `voltdb.commonLabels` | The product label. VoltSP copies its pod labels into its Deployment selector, which Kubernetes does not allow to change, so a change needs a reinstall. |
| `voltdb.fullnameOverride`, `volt-streams.fullnameOverride` | The fixed object names that the pipeline and the metering agent use. |
| `voltdb.cluster.clusterSpec.disableFinalizers`, `voltdb.cluster.clusterSpec.deletePVC` | With finalizers on, the operator must run when the `VoltDBCluster` is deleted. An uninstall removes both at once and can leave the cluster half-deleted. See **Uninstall**. |

- **Value**: the Helm value path.
- **Why**: what depends on the value.

## Upgrade

```bash
helm upgrade volt \
  oci://709825985650.dkr.ecr.us-east-1.amazonaws.com/volt-active-data-v4sd-test/volt-active-decision-platform \
  --version NEW_PRODUCT_VERSION \
  --namespace volt \
  --reset-then-reuse-values
```

`--reset-then-reuse-values` keeps every value the release was installed with, that is, your own
settings, and takes the new chart version's defaults, including its images. Pass `--values` or
`--set` only for what you change. Do not use `--reuse-values` for a version upgrade: it also keeps
the previous version's chart defaults, so the images stay at the old version.

Log in to the registry first (step 3); the login expires after 12 hours. The license Secret is not
part of the release, so an upgrade keeps it.

When the images change, Kubernetes starts each new VoltSP pod before it stops an old one. The
cluster needs free CPU for one more VoltSP pod, 2 vCPU by default. Without it the new pod stays
`Pending` with `Insufficient cpu`, and the old pod keeps running the old version:

```bash
kubectl -n volt get pods
```

## Uninstall

The database holds its rows in memory, and by default nothing writes them to the volume while it
runs. **To keep your data, stop the database first**, with the version you have installed. The
operator then saves a snapshot to the volume, and a reinstall in the same namespace restores it:

```bash
helm upgrade volt \
  oci://709825985650.dkr.ecr.us-east-1.amazonaws.com/volt-active-data-v4sd-test/volt-active-decision-platform \
  --version INSTALLED_VERSION \
  --namespace volt \
  --reset-then-reuse-values \
  --set voltdb.cluster.clusterSpec.replicas=0

kubectl -n volt wait --for=delete pod \
  --selector=voltdb-cluster-name=voltdb-cluster --timeout=5m
```

Without this step the volume stays, but the database comes back without your rows.

Then uninstall the release:

```bash
helm uninstall volt --namespace volt
```

This removes VoltSP, the metering agent, the VoltDB operator, the VMC and the `VoltDBCluster` object.
The database's StatefulSet, its pod and its Services are deleted with the `VoltDBCluster`, because
the operator marks them as owned by it. Usage reporting stops when the pods stop. The subscription
itself is cancelled in AWS Marketplace, not here.

Five things stay behind:

- **The license Secret `marketplace-license`.** The metering agent created it, not Helm. This
  command deletes only a Secret that the metering agent wrote:
  ```bash
  kubectl -n volt delete secret \
    --selector=app.kubernetes.io/managed-by=metering-agent
  ```
- **The VoltDB volume, with the license and the snapshot, if you saved one.** A StatefulSet does
  not delete the volume claims it created, and the chart turns the operator's finalizer off (see
  **Values to leave alone**). A reinstall in the same namespace uses the volume again. To delete
  the volume and everything on it, after the database pod is gone:
  ```bash
  kubectl -n volt delete pvc \
    --selector=voltdb-cluster-name=voltdb-cluster
  ```
  Whether the EBS volume is deleted with the claim depends on the StorageClass's reclaim policy.
  AWS bills the EBS volume until it is deleted.
- **The metering agent's state**, the ConfigMap `metering-agent-state`. A reinstall continues from
  it. If you delete both the ConfigMap and the license Secret, a reinstall in the same namespace can
  wait up to an hour for its license, until its first usage record. To delete it:
  ```bash
  kubectl -n volt delete configmap metering-agent-state
  ```
- **The service account and its IAM role** from step 2. A reinstall into the same namespace uses
  them again. To delete them:
  ```bash
  eksctl delete iamserviceaccount \
    --region REGION \
    --cluster CLUSTER \
    --namespace volt \
    --name metering-agent
  ```
- **The CustomResourceDefinition `voltdbclusters.voltdb.com`**, which the whole cluster shares.
  Deleting it deletes every `VoltDBCluster` in the cluster, so keep it while another Volt
  installation runs there. To delete it:
  ```bash
  kubectl delete crd voltdbclusters.voltdb.com
  ```

Deleting the namespace deletes the license Secret, the volume claim and the ConfigMap too.

## Rules and limits

- **One release per namespace.** The Kubernetes object names are fixed, so a second release in the
  same namespace collides with the first.
- **A second installation goes into another namespace or cluster**, with its own service account
  `metering-agent` from step 2 and free CPU for its own pods. It has its own metering agent.
- **The service account `metering-agent` must be in the release's namespace**, with the IAM role
  from step 2.
- **The metering agent must reach the Volt Control Plane, AWS STS and the AWS Marketplace Metering
  Service**, see **Prerequisites**. Without them the license is not issued or not renewed.

## Support

- License and billing questions: `cloudsales@voltactivedata.com`
- VoltSP documentation: https://docs.voltactivedata.com/ActiveSP/
- VoltDB on Kubernetes: https://docs.voltactivedata.com/KubernetesAdmin/
- Volt Active Data: https://www.voltactivedata.com
