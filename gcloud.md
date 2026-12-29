  * [Links](#links)
  * [gcloud Commands](#gcloud-commands)
    + [Basics](#basics)
    + [Kubernetes](#kubernetes)
    + [Compute](#compute)
    + [CI/CD Builds](#cicd-builds)
    + [DNS](#dns)
    + [Pub/Sub](#pubsub)
    + [Cloud SQL](#cloud-sql)
    + [IAM](#iam)
    + [Commitments](#commitments)
    + [Bucket](#bucket)
    + [Device Run](#device-run)
  * [Concepts](#concepts)
    + [Service account](#service-account)
    + [Authentication on GCP](#authentication-on-gcp)
    + [SAML](#saml)
    + [Logging](#logging)
    + [Monitoring](#monitoring)
    + [Cloud Trace](#cloud-trace)
    + [Pub/Sub](#pubsub-1)
    + [Cloud Storage (Bucket)](#cloud-storage-bucket)
    + [VPC](#vpc)
    + [Cloud NAT](#cloud-nat)
    + [Security Command Center (SCC)](#security-command-center-scc)
    + [Duet AI](#duet-ai)
    + [Vertex AI](#vertex-ai)
    + [Certificate Authority Service](#certificate-authority-service)
    + [Compliance](#compliance)
    + [Cloud Run](#cloud-run)
    + [Cloud SQL](#cloud-sql-1)
    + [BigQuery](#bigquery)
    + [Looker](#looker)
    + [Cloud Spanner](#cloud-spanner)
    + [Google Calendar](#google-calendar)
  * [APIs](#apis)
    + [Vision API](#vision-api)
  * [Tools](#tools)
____

## Links

- [Certifications | Google
  Cloud](https://cloud.google.com/learn/certification/?hl=en)
- [Google Cloud Training Programs
  | Coursera](https://www.coursera.org/google-cloud-training)
- [Professional Cloud DevOps Engineer Certification | Google
  Cloud](https://cloud.google.com/learn/certification/cloud-devops-engineer/)
- [Configure Slack
  notifications](https://cloud.google.com/build/docs/configuring-notifications/configure-slack)

## gcloud Commands

### Basics

##### To check command installation

```sh
gcloud info
```

##### To login

```sh
gcloud auth login
```

##### To create ADC with user account

```sh
gcloud auth application-default login
```

Note that it is likely the user has to be assigned with role
`roles/serviceusage.serviceUsageConsumer` and the following to associate the
credentials with a project (which can be billed against)

```sh
gcloud auth application-default set-quota-project your_project_name
```

##### To impersonate a service account

```sh
gcloud auth application-default login --impersonate-service-account your-service-account@your-project.iam.gserviceaccount.com
```

##### To list existing logins

```sh
gcloud auth list
```

##### To echo out JWT token of the current login

```sh
gcloud auth print-identity-token
```

##### To list current configuration

```sh
gcloud config list
```

##### To set default zone

```sh
gcloud config set compute/zone asia-east1-b
```

##### To change project

```sh
gcloud config set core/project $PROJECT_ID
```

##### To get project number from project ID

```sh
gcloud projects list --filter="project_id:$PROJECT_ID" --format='value(project_number)'
```

##### To get project ID from project number

```sh
gcloud projects list --filter="project_id:$PROJECT_NUMBER" --format='value(project_id)'
```

### Kubernetes

##### To create a kubernetes cluster

```sh
gcloud container clusters create $CLUSTER_NAME -m n1-standard-2 --num-nodes=3
```

##### To enable network policy (Calico)

```sh
gcloud container clusters update $CLUSTER_NAME --update-addons=NetworkPolicy=ENABLED
gcloud container clusters update $CLUSTER_NAME --enable-network-policy
```

##### To enable workload identity

```sh
gcloud container clusters update $CLUSTER_NAME --workload-pool=$PROJECT_ID.svc.id.goog
gcloud container node-pools update $POOL_NAME --cluster $CLUSTER_NAME --workload-metadata=GKE_METADATA
```

Note that this change will prevent workloads from using the Compute Engine
service account and must be carefully rolled out.

See [Link Kubernetes service account to Google service account](./#link-kubernetes-service-account-to-google-service-account).

##### To set credentials on local machine to access Kubernetes clusters

```sh
gcloud container clusters get-credentials $CLUSTER_NAME
```

To connect with a private IP address

```sh
gcloud container clusters get-credentials $CLUSTER_NAME --internal-ip
```

##### To authenticate to Container Registry on GCP

```sh
gcloud auth configure-docker
```

Note that it can be executed on a GCP compute instance as well

##### To show cluster information

```sh
gcloud container clusters describe $CLUSTER_NAME
```

##### To list clusters

```sh
gcloud container clusters list
```

or, to restrict to a zone

```sh
gcloud container clusters list --zone asia-east1-b
```

##### To delete a container cluster

```sh
gcloud container clusters delete any-project-name-cluster
```

##### To change the number of nodes in a cluster

```sh
gcloud container clusters resize $CLUSTER_NAME --size=1
```

##### To migrate workloads to a different machine type

```sh
gcloud container node-pools create new-pool-name \
  --cluster $CLUSTER_NAME \
  --machine-type=f1-micro \
  --num-nodes=10

for node in $(kubectl get nodes -l cloud.google.com/gke-nodepool=default-pool -o=name); do kubectl cordon "$node"; done

for node in $(kubectl get nodes -l cloud.google.com/gke-nodepool=default-pool -o=name); do kubectl drain --force --ignore-daemonsets "$node"; done

gcloud container node-pools delete default-pool --cluster $CLUSTER_NAME
```

A kubernetes service can be exposed externally by assigning it as type `LoadBalancer` (see [Connect a Front End to a Back End Using a Service](https://kubernetes.io/docs/tasks/access-application-cluster/connecting-frontend-backend/))

##### To tag and push images onto Google Container Registry

```sh
docker tag image-name:latest asia.gcr.io/project-name/image-name
gcloud docker push asia.gcr.io/project-name/image-name
```

##### To allow pulling docker images from another project

Suppose the image in docker registry of `your-project-a` is used in cluster of
`your-project-b`,

```sh
gcloud config set core/project your-project-b
SVC_EMAIL=$(gcloud iam service-accounts list --filter="Compute Engine default service account" --format=json | jq -r '.[] | .email')
gcloud projects add-iam-policy-binding your-project-a --member=serviceAccount:${SVC_EMAIL} --role roles/storage.objectViewer
```

##### To allow push docker image

The following roles and permissions are required

- `roles/storage.objectCreator`
- `storage.buckets.get` (a permission)

##### To create roles for Helm 2

```sh
kubectl --user=admin/$CLUSTER_NAME create clusterrolebinding cluster-admin-binding --clusterrole cluster-admin --user $(gc config get-value account)
kubectl create serviceaccount --namespace=kube-system tiller
kubectl create clusterrolebinding tiller-clusterrolebinding --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
helm init --service-account tiller --wait
```

##### To create a public IP address and assign it to a cluster running Ingress using Nginx

Assuming the region of the cluster is `asia-east1`,

```sh
gcloud compute addresses create my-cluster-ip --region asia-east1
IPADDR=$(gcloud compute addresses describe my-cluster-ip --region asia-east1 --format json | jq -r .address)
helm install nginx-ingress --namespace default stable/nginx-ingress --set controller.service.loadBalancerIP=$IPADDR
```

##### Link Kubernetes service account to Google service account

Note that [workload identity has to be enabled](./#to-enable-workload-identity)
before accounts can be linked.

```sh
gcloud iam service-accounts add-iam-policy-binding \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:$PROJECT_ID.svc.id.goog[$NAMESPACE/$SERVICE_ACCOUNT]" \
  $GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com
```

To the Kubernetes service account to bind to, add the following annotation

```yaml
iam.gke.io/gcp-service-account=your_google_service_accont_name@your_project_id.iam.gserviceaccount.com
```

To create a secret and allow a Google service account to access it,

```sh
gcloud secrets create $SECRET_NAME --replication-policy=automatic --data-file=$SECRET_FILE
gcloud secrets add-iam-policy-binding $SECRET_NAME \
  --member=serviceAccount:$GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com \
  --role=roles/secretmanager.secretAccessor
```

To synchronise a secret from GCP Secret Manager to file system of a container,

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1alpha1
kind: SecretProviderClass
metadata:
  name: your-app-secrets
spec:
  provider: gcp
  parameters:
    secrets: |
      - resourceName: "projects/$PROJECT_ID/secrets/testsecret/versions/latest"
        fileName: "secret.txt"
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: $SERVICE_ACCOUNT
  namespace: $NAMESPACE
  annotations:
    iam.gke.io/gcp-service-account: $GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com
---
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  namespace: default
spec:
  serviceAccountName: $SERVICE_ACCOUNT
  containers:
  - image: your-image:latest
    name: mypod
    volumeMounts:
      - mountPath: "/var/secrets"
        name: mysecret
  volumes:
  - name: mysecret
    csi:
      driver: secrets-store.csi.k8s.io
      readOnly: true
      volumeAttributes:
        secretProviderClass: your-app-secrets
```

##### Unlink Kubernetes service account to Google service account

```sh
gcloud iam service-accounts remove-iam-policy-binding \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:$PROJECT_ID.svc.id.goog[$NAMESPACE/$SERVICE_ACCOUNT]" \
  $GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com
```

### Compute

##### To create an instance

```sh
gcloud compute instances create $INSTANCE_ID --machine-type f1-micro
```

or, with a specific VM image

```sh
gcloud compute instances create $INSTANCE_ID --image-family debian-8 --machine-type f1-micro
```

##### To configure firewall for HTTP and HTTPS traffic

```sh
gcloud compute firewall-rules create instance-rule --allow tcp:80,tcp:443
```

##### To list firewall rules

```sh
gcloud compute firewall-rules list
```

This effectively shows the IP addresses associated with a load balancer

##### To list backend services

```sh
gcloud compute backend-services list
```

This effectively shows the backend services associated with a load balancer

##### SSH

```sh
gcloud compute ssh $USERNAME@$INSTANCE_ID
```

##### Manage SSH keys

The SSH keys setup in `gcloud comnpute ssh` are store at project level and it
can be listed by

```sh
gcloud compute project-info describe --format json | jq -r '.commonInstanceMetadata.items[] | select(.key=="ssh-keys") | .value'
```

To add/remove keys, dump the keys to a file by

```sh
gcloud compute project-info describe --format json | jq -r '.commonInstanceMetadata.items[] | select(.key=="ssh-keys") | .value' > /tmp/gcloud_ssh_keys
```

Edit `/tmp/gcloud_ssh_keys`.

Update project setting with the file by

```sh
gcloud compute project-info add-metadata --metadata-from-file=ssh-keys=/tmp/gcloud_ssh_keys
```

##### SCP

```sh
gcloud compute scp some.txt $INSTANCE_ID:/path/to/the/file
```

or, to copy recursively

```sh
gcloud compute scp some-directory video2:/path/to/a/directory/ --recurse
```

##### To create a persistent volume

```sh
gcloud compute disks create --size 1GB $DISK_NAME
```

##### To list disk provisioned

```sh
gcloud compute disks list
```

##### To delete a disk

```sh
gcloud compute disks delete $DISK_NAME
```

##### To describe a disk

```sh
gcloud compute disks describe $DISK_NAME
```

##### To attach a persistent disk to an instance ([reference](https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting))

```sh
gcloud compute instances attach-disk $INSTANCE_ID --disk $DISK_NAME
```

On the instance,

```sh
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
mkdir my-mount
sudo mount -o discard,defaults /dev/sdb ./my-mount
sudo chmod a+w ./my-mount
sudo chown alex.alex ./my-mount
```

##### To create a custom image from a disk

```sh
gcloud compute images create your_image_name --source-disk=$DISK_NAME --family=debian-10 --storage-location=$ZONE_NAME
```

##### To list instances

```sh
gcloud compute instances list
```

##### To describe an instance

```sh
gcloud compute instances describe $INSTANCE_ID
```

or, to list service accounts and scopes

```sh
gcloud compute instances describe $INSTANCE_ID --format='yaml(serviceAccounts[].scopes[])'
```

##### To delete an instance

```sh
gcloud compute instances delete $INSTANCE_ID
```

##### To upload a directory onto an instance

```sh
gcloud compute scp ./my-source $INSTANCE_ID:/home/user/my-source --recurse
```

##### To list available machine types (see also [Machine Types](https://cloud.google.com/compute/docs/machine-types))

```sh
gcloud compute machine-types list
```

##### To list available disk-types

```sh
gcloud compute disk-types list
```

##### To list available VM images

```sh
gcloud compute images list
```

### CI/CD Builds

##### To list recent builds

```sh
gcloud builds list --limit 10
```

#### To list logs of a build

```sh
gcloud builds log $BUILD_ID
```

or to stream a on-going build,

```sh
gcloud builds log --stream $BUILD_ID
```

### DNS

##### To list managed zones

```sh
gcloud dns managed-zones list
```

##### To add a managed zone

```sh
gcloud dns managed-zones create test-com --dns-name test.com --description ""
```

##### To describe a zone

```sh
gcloud dns managed-zones describe $ZONE_ID
```

##### To list all records of a domain

```sh
gcloud dns record-sets list --zone=test-com
```

##### To add a record

```sh
gcloud dns record-sets transaction start --zone=test-com
gcloud dns record-sets transaction add --zone=test-com --ttl 3600 --type A --name office.alexho.dev "192.168.1.1"
gcloud dns record-sets transaction add --zone sbcchk-com --ttl 300 --type MX --name test.com "10 mx1.emailsrvr.com." "20 mx2.emailsrvr.com."
gcloud dns record-sets transaction execute --zone=test-com
```

To abort a transaction

```sh
gcloud dns record-sets transaction abort --zone=test-com
```

### Pub/Sub

##### To list topics

```sh
gcloud pubsub topics list
```

##### To list subscriptions

```sh
gcloud pubsub subscriptions list
```

##### To pull a message without acknowledgement

```sh
gcloud pubsub subscriptions pull your-subscription-name --format=json
```

### Cloud SQL

#### SQL Server

##### BAK export

To enable command `gcloud beta sql export bak` to upload to a bucket, service
account running the SQL server requires permission to write to the bucket.

To find the service account,

```sh
gcloud sql instances list --project $project_id --format json \
  | jq -r '.[] | .name + "," + .serviceAccountEmailAddress'
```

To grant the write permission,

```sh
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --role=roles/storage.admin \
  --member=serviceAccount:$SERVICE_ACCOUNT_EMAIL
```

##### BAK import

To enable command `gcloud beta sql import bak` to upload to a bucket, service
account running the SQL server requires permission to read from the bucket. Note
that cross-project import is possible as long as IAM permissions has been
configured correctly.

To find the service account,

```sh
gcloud sql instances list --project $project_id --format json \
  | jq -r '.[] | .name + "," + .serviceAccountEmailAddress'
```

To grant the read permission,

```sh
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --role=roles/storage.objectViewer \
  --member=serviceAccount:$SERVICE_ACCOUNT_EMAIL
```

### IAM

##### Links

- [Permission Reference](https://cloud.google.com/iam/docs/permissions-reference)
- [Pre-defined roles](https://cloud.google.com/iam/docs/understanding-roles)

##### To list all service accounts

```sh
gcloud iam service-accounts list
```

##### To create service account

```sh
gcloud iam service-accounts create --display-name=$GOOGLE_SERVICE_ACCOUNT $GOOGLE_SERVICE_ACCOUNT
```

##### To list keys of a service account

```sh
gcloud iam service-accounts keys list --iam-account=$GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com
```

##### To create key of service account

To get key in form of `json`

```sh
gcloud iam service-accounts keys create --iam-account=$GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com key.json
```

To get key in form of `p12`

```sh
gcloud iam service-accounts keys create --key-file-type=p12 --iam-account=$GOOGLE_SERVICE_ACCOUNT@$PROJECT_ID.iam.gserviceaccount.com key.p12
```

##### To list roles

```sh
gcloud iam roles list
```

##### To list permissions of a role

```sh
gcloud iam roles describe --format json roles/container.admin | jq -r '.includedPermissions[]'
```

##### To list role bindings of a project

```sh
gcloud projects get-iam-policy $PROJECT_ID
```

##### To list organizations

```sh
gcloud organizations list
```

##### To list role bindings of an organization

```sh
gcloud organization get-iam-policy your-organization-name
```

### Commitments

##### To list commitments

```sh
gcloud compute commitments list
```

### Bucket

##### To copy files recursively

```sh
gcloud storage cp -R path/to/a/directory gs://$BUCKET_NAME
```

##### To create a bucket

```sh
gcloud storage buckets create gs://$BUCKET_NAME --location=asia-east1 --default-storage-class=coldline
```

##### To serve a website from a bucket directly

Create a `CNAME` DNS record and points it to `c.storage.googleapis.com`.
Noie that it serves traffic in HTTP only (instead of HTTPS).

##### To list IAM member-role bindings

```sh
gcloud storage buckets get-iam-policy gs://$BUCKET_NAME
```

##### To create a notification on Pub/Sub

```sh
gcloud storage service-agent --project=$PROJECT_ID
```

If any service agent is created, you can check the email address by `gcloud
storage service-agent`

### Device Run

- it manages automation sessions (Android executables or instrumentation
  tests) running on devices
- local files of a submitted session are uploaded to bucket
  `gs://$PROJECT_ID-devicerun` (created automatically) unless `--bucket-name`
  is specified, in which case the bucket must already exist

##### To list available devices

```sh
gcloud beta device-run devices list
```

##### To describe a device

```sh
gcloud beta device-run devices describe redfin_30
```

##### To list software versions

Software versions include versions of Android Test Orchestrator which can be
used in a session.

```sh
gcloud beta device-run software-versions list
```

or, to describe a version

```sh
gcloud beta device-run software-versions describe orchestrator-1-4-1
```

##### To run an Android executable

```sh
gcloud beta device-run sessions submit android-executable \
  --device=$DEVICE_ID \
  --executable=gs://$BUCKET_NAME/my_executable \
  --executable-args=arg1,arg2 \
  --bucket-name=$BUCKET_NAME
```

- `--executable` can be a local path (which will be uploaded) or a `gs://` path
- `--device` can be repeated and one job is created per device type
- `--executable-timeout` ranges from `1m` to `3h` (default `5m`)
- `--async` returns without waiting for the session to complete
- `--video`, `--bugreport` and `--dumpsys` takes `always` or `on-failure`
- `--paths-to-pull` and `--other-files-to-push` transfer files from and to the
  device
- `--executable-args` is comma-separated; prefix it with `^SEP^` to use a
  different separator

##### To run instrumentation tests

```sh
gcloud beta device-run sessions submit instrumentation \
  --location=us-central1 \
  --device=$DEVICE_ID \
  --target-app=gs://$BUCKET_NAME/app.apk \
  --test=gs://$BUCKET_NAME/test.apk \
  --bucket-name=$BUCKET_NAME
```

or, to install helper apps before and after the target app

```sh
gcloud beta device-run sessions submit instrumentation \
  --location=us-central1 \
  --device=$DEVICE_ID \
  --pre-target-apps=gs://$BUCKET_NAME/helper.apk \
  --target-app=gs://$BUCKET_NAME/app.apk \
  --post-target-apps=gs://$BUCKET_NAME/plugin.apk \
  --test=gs://$BUCKET_NAME/test.apk \
  --bucket-name=$BUCKET_NAME
```

> [!NOTE]
> `--apps` is deprecated in favour of `--pre-target-apps`, `--target-app` and
> `--post-target-apps`.

- `--orchestrator-version auto` uses the default Android Test Orchestrator;
  omitting it runs without the orchestrator
- `--test-targets` restricts tests to run (such as
  `class package_name.class_name#method_name` or `size small`)
- `--instrumentation-timeout` ranges from `1m` to `3h` (default `5m`)
- sharding
  * `--sharding-option uniform` with `--uniform-sharding-count` (`1` to `20`
    for physical devices, `1` to `200` for virtual devices)
  * `--sharding-option smart` with `--smart-sharding-record-name` and
    `--smart-sharding-target-duration` (`2m` to `1h`)
- flaky tests
  * `--flaky-test-attempts` (default `1`)
  * `--flaky-test-retry-level` takes `shard` or `test`
  * `--[no-]flaky-test-parallel-retry`

##### To list sessions

```sh
gcloud beta device-run sessions list --location=us-central1
```

##### To describe a session

```sh
gcloud beta device-run sessions describe $SESSION --location=us-central1
```

or, to show full details instead of a summary

```sh
gcloud beta device-run sessions describe $SESSION --location=us-central1 --full
```

##### To wait for a session to complete

```sh
gcloud beta device-run sessions wait $SESSION --location=us-central1
```

##### To cancel a session

```sh
gcloud beta device-run sessions cancel $SESSION --location=us-central1
```

## Concepts

### Service account

- best practices
  * follow a naming and documentation convention
  * create single purpose service accounts
  * rotate service account keys often
  * disable un-used service accounts
  * before deleting service accounts, disable them

### Authentication on GCP

![authentication options on GCP](./authentication_on_gcp.svg)

### SAML

- Set up SSO with Google as your identity provider
  * [Set up your own custom SAML
    app](https://support.google.com/a/answer/6087519?hl=en)
  * [Maintain SAML
    certificates](https://support.google.com/a/answer/7394709?hl=en)

### Logging

- [Logging query
  language](https://cloud.google.com/logging/docs/view/logging-query-language)
  - case-insensitive, with the exception of regular expressions
  - JSON null value are expressed as `NULL_VALUE`
  - `a OR NOT b AND NOT c OR d` is equivalent to
    `(a OR (NOT b)) AND ((NOT c) OR d)`
  - `a=b AND c=d AND NOT e=f` is equivalent to
    `a=b c=d -e=f`
  - `AND`, `OR` and `NOT` can be used by all filters
  - `AND` and `NOT` can be used by filters in a log view
  - to combine AND and OR rules in the same expression, you must nest the rules
    using parentheses
  - boolean operators always need to be capitalized
    * Lowercase `and`, `or`, and `not` are parsed as search terms
  - operators
    - `=`           -- equal
    - `!=`          -- not equal
    - `> < >= <=`   -- numeric ordering
    - `:`           -- "has" matches any substring in the log entry field
    - `=~`          -- regular expression search for a pattern
    - `!~`          -- regular expression search not for a pattern
- [View logs by using the Logs
  Explorer](https://cloud.google.com/logging/docs/view/logs-explorer-interface)
- [Quota and limits](https://cloud.google.com/logging/quotas)

### Monitoring

- metrics
  * sampling rate
    + how frequently a service or resource writes a metric data point to Cloud
      Monitoring
    + ingestion delay
      + lag time between when an event occurs on a resource and when that data
        point actually arrives and is processed by GCP Cloud Monitoring
      + This can vary depending on network traffic, metric type (e.g., log-based
        metrics take longer), or third-party integrations
  * rolling window (alignment period)
    + The continuous time frame over which Cloud Monitoring aggregates data
      points (using functions like mean, sum, or max) to evaluate whether your
      alert conditions are violated
    + it is a look-back interval from a particular point in time; the aligner is
      the function that combines the points into the look-back interval into an
      aligned value.
      + example
        + when the alignment period is five minutes, at 1:00 PM, the alignment
          period contains the samples received between 12:55 PM and 1:00 PM. At
          1:01 PM, the alignment period slides one minute and contains the
          samples received between 12:56 PM and 1:01 PM.
    + best practice
      + set this window to at least 3 times of sampling rate to avoid unexpected
        incident reportings due to ingestion delays
  * duration (or duration window, or re-test window)
    + the amount of time an alert policy condition is violated before an
      incident is created
    + it is used to prevent a condition from triggering due to a single
      measurement or forecast
    + metric-threshold conditions
      + trigger when, for a single time series, every aligned measurement in
        a duration window (say 15 minutes) violates the threshold
    + metric-absence conditions
      + trigger when no data arrives for a time series in a duration window (say
        15 minutes)
    + forecast conditions
      + trigger when every forecast produced during a duration window (say 15
        minutes) predicts that the time series will violate the threshold within
        the forecast window

### Cloud Trace

- a distributed tracing system for Google Cloud
- it collects latency data from App Engine, HTTP(S) load balancers, and
  applications instrumented with the Cloud Trace API
- it shows application's dependencies
- it is not [Cloud Porfiler](https://cloud.google.com/profiler/docs)
- it only supports Linux
- it consists of a tracing client, which collects traces and sends them to your
  Google Cloud project
- using OpenTelemetry is easier and it implements batching which might improve
  performance
- it is a VPC Service Controls supported service
- a trace describes the time it takes an application to complete a single
  operation.
  - each trace consists of one or more spans
    * a span describes how long it takes to perform a complete sub-operation
- cost is based on number of traces involved

### Pub/Sub

- life of a message
  * A publisher sends a message
  * the message is written to storage
  * Pub/Sub sends an acknowledgement to the publisher that it has received the
    message and guarantees its delivery to all attached subscriptions
  * at the same time as writing the message to storage, Pub/Sub delivers it to
    subscribers
  * subscribers send an acknowledgement to Pub/Sub that they have processed the
    message
  * once at least one subscriber for each subscription has acknowledged the
    message, Pub/Sub deletes the message from storage
- publisher
  * the maximum size of a `base64`-decoded message is 10Mb
  * message cannot be empty and must be a valid JSON object with at least one
    attribute (property)
  * batching of publishing message should be turn off (or batch number = 1) in
    most of the use cases (except streaming)
    + this is particularly important when ordering key is used
  * ordering is only guaranteed in region level
    + no global endpoint should be used
      + this implies publishers and subscribers need to be configured to use
        regional endpoints to ensure messages are routed to the correct region
  * messages of a topic with no subscription will be discarded
  * messages expired after the retention period will be discarded and no dead
    letter will be generated
  * message is encrypted by proxy layer by the time it is being sent to a topic
  * when a message reaches Pub/Sub, forwarder initially writes the message to
    `N` clusters (where `N` is an odd number) and consider the message persisted
    when it has been written to at least `N/2` clusters. Once a message is
    persisted, the publishing forwarder acknowledges receipt of the message back
    to the publisher
- subscriber
  * consumer of subscriber message needs to handle idempotency and duplication
    as publisher is not guaranteed to deliver the same message only once (but at
    least once)
    + Dataflow can be incorporated to de-duplicate messages
  * multiple subscribers to the same subscription implies message will be
    load-balanced across the subscribers and each subscriber receiving a subset
    of the messages
  * subscription can be expired after 31 days (default) of inactivity and it can
    be configured to never expire
  * push subscriber requires a public DNS name and a non-self-signed SSL
    certificate (effectively `https`)
  * consumer of a pull subscriber can configure acknowledgement period
  * a push subscribe automatically controls the rate of push according the
    responses it received from previous pushes
    + it starts with push one message and, if it succeed, it pushes double the
      amount in the next push; the amount continue to increase until it gets
      feedback of error code from the other end
  * by default, client libraries default to use streaming pull (asynchronous)
    + in case capability of the client is low, synchronous pull should be used
      to control number of messages to be processed to prevent over-delivery
    + it is advised to configure maximum outstanding messages to avoid one
      consumer being overloaded and the other being idle
  * if a push subscriber is a Cloud Function, configuring IAM would be enough
    for authentication
  * subscription retry policies
    + [Handle message
      failures](https://cloud.google.com/pubsub/docs/handling-failures) -
      including dead-letter topic
    + immediate redelivery (default)
    + exponential backoff
      + exponential backoff is only applied per-message, rather than to all the
        messages in a subscription
  * acknowledgement deadline (lease) management
    + high-level client libraries provide lease management as a feature that
      automatically extends the deadline of a message that has not yet been
      acknowledged. By default, the client libraries can extend the deadline to
      an hour by issuing periodic `modifyAckDeadline` requests. The high-level
      client libraries for Python, Go, Java, and .Net use the `99th` percentile
      of acknowledgement delay to determine the length of each extension
    + acknowledgement deadlines are not guaranteed to be respected unless you
      enable exactly-once delivery
  * exactly-once delivery
    + unique message ID is required
    + it has significantly higher publish-to-subscribe latency compared to
      regular subscriptions
- internal architecture
  * data plane
    + moving messages between publishers and subscribers
    + servers in this plane are called forwarders
      + any forwarder is capable of serving clients for any topic or
        subscription (publishing forwarder and subscribing forwarder)
      + publishing forwarder
        + has a list of all subscriptions that are attached to a topic
        + it is responsible for persisting both the published messages and the
          metadata describing which messages have been acknowledged by each
          subscription.
        + the set of messages received and stored by a publishing forwarder for
          a particular topic, along with this tracking of acknowledged messages,
          is called a "publish message source."
      + subscribing forwarder
        + Subscribers receive messages by connecting to subscribing forwarders,
          forwarders through which messages flow to subscribers from publishers.
          “Connecting” in the case of a pull subscriber means issuing a pull
          request. “Connecting” in the case of a push subscriber means having
          the push endpoint registered with Pub/Sub. Once a subscription is
          created, it is guaranteed that any messages published after that point
          will be delivered to that subscription, what we call a sync-point
          guarantee.
    + acknowledgement
      + Once a subscriber processes a message, it sends an acknowledgement back
        to the subscribing forwarder. The subscribing forwarder relays this
        acknowledgement to the publishing forwarder, which stores the
        acknowledgement in the publish message source. Once all subscriptions on
        a topic have acknowledged a message, the message is asynchronously
        deleted from the publish message source and from storage.
  * control plane
    + assignment of publishers and subscribers to servers on the data plane
    + servers in this plane are called routers
      + router provides the client with an ordered list of forwarders it can
        consider connecting to
        + this ordered list may change based on forward availability and the
          shape of the load from the client
        + a client takes this list of forwarders and connects to one or more of
          them
- seek
  * future time
    + all messages before the seek time will be considered as acknowledged
  * past time
    + effectively replaying previously acknowledged messages
    + options
      + to a snapshot
        + states of acknowledgement remains as at the time the snapshot is made
        + it respects retention setting
        + allow replaying un-acknowledged message at the time the snapshot is
          made
        + a snapshot should be take before a deployment of new code
      + to a specific time
        + all messages before the seek time will be considered as acknowledged
        + more expensive than snapshot
- retention
  - topic level
    - maximum at 31 days
    - it is done regardless of a message has been consumed or not
  - subscription level
    - maximum at 7 days
- ordering
  * requirements
    + ordering key is set in a message
    + ordering is enabled in a subscription
  * properties
    + order
      + message published in the same region will be received in the same order
    + consistent redelivery
      + If a message is redelivered, then all messages received after that
        message for the same ordering key will also be redelivered, whether or
        not they were already acknowledged.
    + affinity
      + for streaming pull subscriber, if there are messages with an ordering
        key to a subscriber, the additional messages will be delivered to the
        same subscriber. If there are no outstanding messages, the service
        delivers messages to the last subscriber to receive messages for that
        key on a best-effort basis
- [Pub/Sub code samples](https://cloud.google.com/pubsub/docs/samples)
- Cloud Storage as subscriber (sink)
  * Dataflow needs to be setup which requires either Java or python
- comparison with Kafka
  * Kafka requires configuration of number of partitions for each topic whereas
    Pub/Sub autoscales itself
  * Kafka has message de-duplication out of the box whereas Pub/Sub requires the
    use of Dataflow
  * Kafka as dead-letter queue since `2.0`
  * Kafka supports stream processing via `KSQL` whereas Pub/Sub via Dataflow
  * Kafka has not hard limit on messages size whereas Pub/Sub limits to `10MB`
    + the workaround is to use Cloud Storage to store the messages
  * cost of Kafka is based on cost of machines, disk, networking, data ingress
    and egress whereas Pub/Sub is based on data transferred from publishers and
    to subscribers, and the cost of temporarily storing un-acknowledged messages
  * Kafka supports the following authentication methods
    + client certificates
    + Kerberos
    + LDAP
    + username and password
  * Kafka use ACLs for authorization
- migrate from Kafka to Pub/Sub
  * Pub/Sub Kafka connectors can be used to forward messages of a Kafka topic to
    a Pub/Sub topic
- Pub/Sub Lite
  - it is mostly for real-time event processing
  - it does not support push subscribers
  - it is not as "managed" as Pub/Sub
  - it is closer to the model of running Kafka
- general migration strategy of message queue
  * steps
    + create a new set of topics and subscriptions
    + run any validation tests using dark traffic on the new setup
    + stop publishing to the old topics
    + start publishing to the new topics
    + turn off the old topics after retention window expires
  * this strategy has the downside of coordinating cutting over consumers, but
    it could be a fairly standard operating procedure

### Cloud Storage (Bucket)

- [oittaa/gcp-storage-emulator](https://github.com/oittaa/gcp-storage-emulator/)
- [Package
  cloud.google.com/go/storage](https://cloud.google.com/go/docs/reference/cloud.google.com/go/storage/latest)

### VPC

- VPC peering
  * Custom routes of a VPC needs to be explicitly exported and imported during
    peering setup
  * Peering between VPC `A` and VPC `B` and between VPC `B` and VPC `C` do not
    imply peering between VPC `A` and VPC `C`

### Cloud NAT

- [Overview](https://cloud.google.com/nat/docs/overview)
- Cloud NAT provides outgoing connectivity for the following resources
  * Compute Engine virtual machine (VM) instances without external IP addresses
  * Private Google Kubernetes Engine (GKE) clusters
  * Cloud Run instances through Serverless VPC Access
  * Cloud Functions instances through Serverless VPC Access
  * App Engine standard environment instances through Serverless VPC Access
- Cloud NAT is a distributed, software-defined managed service. It's not based
  on proxy VMs or appliances
- it powers a VPC network so that it provides source network address translation
  (source NAT or SNAT) for VMs without external IP addresses
- If the network interface has an external IP address assigned to it, Google
  Cloud automatically performs one-to-one NAT for packets whose sources match
  the interface's primary internal IP address because the network interface
  meets the Google Cloud internet access requirements
- For GKE clusters, Cloud NAT can provide service even if the cluster has
  external IP addresses in certain circumstances
- Each Cloud NAT gateway is associated with a single VPC network, region, and
  Cloud Router. The Cloud NAT gateway and the Cloud Router provide a control
  plane—they are not involved in the data plane, so packets do not pass through
  the Cloud NAT gateway or Cloud Router.
- Cloud NAT relies on custom static routes whose next hops are the default
  internet gateway
  * Each VPC network starts with a default route whose destination is
    `0.0.0.0/0` and whose next hop is the default internet gateway
  * Cloud NAT does not work when
    + a custom static route with next hops set to any other type of custom
      static route next hop (which is not the default internet gateway)
    + a custom static route whose next hop is a Cloud VPN tunnel
    + an on-premises router advertises a custom dynamic route to a Cloud Router
      managing a Cloud VPN tunnel or Cloud Interconnect attachment (VLAN)
- Cloud NAT does not have any Google Cloud firewall rule requirements. Firewall
  rules are applied directly to the network interfaces of Compute Engine VMs,
  not Cloud NAT gateways.
  * When a Cloud NAT gateway provides NAT for a VM's network interface,
    applicable egress firewall rules are evaluated as packets for that network
    interface before NAT. Ingress firewall rules are evaluated after packets
    have been processed by NAT.
- Using a Cloud NAT gateway does not change the amount of outbound or inbound
  bandwidth that a VM can use
- Manual assignment of public IP address to a gateway is possible
- Cloud NAT never performs NAT for traffic sent to the select external IP
  addresses for Google APIs and services
- Cloud NAT does not apply to shared VPC by default
  * shared VPC ties to a host project; Cloud NAT gateway has to configured in
    that project
- A Cloud NAT gateway created in one VPC network cannot provide NAT to VMs in
  other VPC networks connected by using VPC Network Peering, even if the VMs in
  peered networks are in the same region as the gateway.
- A Cloud NAT gateway can perform NAT for nodes and Pods in a private cluster,
  which is a type of VPC-native cluster
  * the following needs to be covered
    + Subnet primary IP address range (used by nodes)
    + Subnet secondary IP address range used for Pods in the cluster
    + Subnet secondary IP address range used for Services in the cluster
  * The simplest way to provide NAT for an entire private cluster is to
    configure a Cloud NAT gateway to apply to all of the cluster's subnet's IP
    address ranges.
- For non-private GKE cluster, since nodes have external IP addresses, packets
  sent from the node's primary internal IP address are never processed by Cloud
  NAT. However, packets sent from Pods can be processed by a Cloud NAT gateway
  if both of the following are true
  * the Cloud NAT gateway is configured to apply to the secondary IP address
    range for the cluster's Pods
  * the cluster's IP masquerade configuration is not configured to perform SNAT
    within the cluster for packets sent from Pods to the internet (see
    [Configuring an IP masquerade agent in Standard
    clusters](https://cloud.google.com/kubernetes-engine/docs/how-to/ip-masquerade-agent))

### Security Command Center (SCC)

- it offers a program Security Command Center Premium (SCCP)
  * [pricing](https://cloud.google.com/security-command-center/pricing)
  * [standard service tier vs premium service
    tier](https://cloud.google.com/security-command-center/docs/concepts-security-command-center-overview#standard-tier)
  * part of the program provides financial protection to defray Compute Engine
    VM costs related to undetected and unauthorized cryptomining attacks
  * requirement is to follow [Security Command Center Cryptomining Detection
    Best Practices](https://cloud.google.com/security-command-center/docs/cryptomining-detection-best-practices)
    + enable key threat detections
      + event-threat detection
        + [Account_Has_Leaked_Credentials](https://cloud.google.com/security-command-center/docs/concepts-security-sources#leaked-credentials-anomaly)
        + [Evasion: Access from Anonymizing
          Proxy](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview#rules)
        + [Initial Access: Dormant Service Account
          Action](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview#rules)
        + [Malware: Bad IP](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview#rules)
        + [Malware: Bad Domain](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview#rules)
      + VM threat detection
        + [Execution: Cryptomining YARA
          Rule](https://cloud.google.com/security-command-center/docs/concepts-vm-threat-detection-overview#cryptocurrency-mining-threat-findings)
        + [Execution: Cryptomining Hash
          Match](https://cloud.google.com/security-command-center/docs/concepts-vm-threat-detection-overview#cryptocurrency-mining-threat-findings)
        + [Execution: Combined
          Detection](https://cloud.google.com/security-command-center/docs/concepts-vm-threat-detection-overview#cryptocurrency-mining-threat-findings)
    + enable Cloud DNS logging
    + integrate SIEM and SOAR products with Security Command Center
      + if your security team does not use a SIEM or SOAR product, the team
        needs to familiarize themselves with working with Security Command
        Center findings in the Google Cloud console and how to set up finding
        notifications and exports by using Pub/Sub or the Security Command
        Center APIs to route findings for cryptomining attacks effectively.
  * to qualify for Google Cloud credits under the program, upon request customer
    must
    + submit evidence reasonably demonstrating the occurrence of a cryptomining
      attack, such as event logs and/or anomalous Compute Engine costs, and
    + represent and provide evidence reasonably demonstrating that customer was
      following Security Command Center Cryptomining Detection Best Practices for
      this program as described at Security Command Center Cryptomining Detection
      Best Practices and did not receive a finding or other notice from Google
      regarding the cryptomining attack

### Duet AI

It is a GitHub Copilot Chat-like product where it help suggesting how BigQuery
can be used, suggesting and explaining BigQuery queries, explaining select
BigQuery tables.

### Vertex AI

- it can be used to do traditional ML
- tools can be used (non-exhausive)
  * JAX
    + a high-performance numerical computing library especially favored for ML
  * Karas
    + a high-level neural networks API written in Python where it can be used
      for buildinbg and training deep leaning models
  * PyTorch
    + a popular open-source deep learning framework
    + native support in Vertex AI
- models
  * Chirp3
    + text-to-speech and speech-to-text
  * Gemini
    + one of the group of models
- Live API
  * can take input from camera of a connected device
- grounding
  * Google Search
  * custom documents (where it can be uploads of PDF files)
  * Google Maps
- ease of deployment to Cloud Run
- Agent Engine can incorporate LangChain and friends
- ADK
  * it can be used with VS Code and the testing interface is just a browser
  * the API is very similar to Ollama
  * it provides an interface similar to LangSmith
- using query window in SQL Studio, queries can include integration with
  generative AI to refine keyword search (as an example)

### Certificate Authority Service

- CAS can be used to issue certificate for zero trust setup. Resources require
  a certificate can ask for one using IAM credentials.

### Compliance

- [certifications](https://cloud.google.com/security/compliance/offerings)
  * note that the certifications are location dependent

### Cloud Run

- a volume mount can be created using a Cloud Storage bucket
- billing
  * request-based (default)
    + CPU and memory time includes startup time of an instance
  * instance-based
    + overlapped time of multiple requests is only counted once
    + best for responses which requires further processing after the response is
      sent back to the client
    + usually if an instance is underload a load more than 75% of the time, it
      is more cost effective

### Cloud SQL

#### Differences to normal editions

- server role `sysadmin` is not supported nor it can be assigned to any user
- server role `dbcreator` is not supported
- login `sqlserver` is created by default but it does not have full
  administrative permission like login `sa`
- special Windows authentication user `cloudsqladmin`
  * it has more permissions than `sqlserver` but it still does not have full
    administrative permissions
- permissions of endpoint management can be granted to a user
  * `CONNECT` permission on endpoints
- SQL Server Agent roles are not available
  * examples
    + `SQLAgentUserRole`
- new users can be granted with roles such as `db_owner` or `db_ddlamin` by
  using Windows authentication user `cloudsqladmin`
- some server-level operations such as shrinking database files or modifying
  server-level permissions
- custom role `CustomerDbRootRole`
  * assigned to login `sqlserver` by default

#### Cloud SQL Auth proxy

- benefits
  * secure connections
    + and no management of SSL certificates is required
  * easier connection authorization
    + IAM service account can be used
    + without a need for configuring Authorized networks (IP whitelisting of
      Cloud SQL)
- what it does not solve
  * it does not provide a new connectivity path
    + it requires the server has a public/external IP address if the proxy is
      not in the same VPC as the Cloud SQL instance
  * it does not bypass SSL/TLS requirement
    + if a SQL Server instance has "Require SSL/TLS" checked, even with Cloud
      SQL Auth Proxy or Cloud SQL Connectors, the client application needs to
      have TLS/SSL configured the same way as if Cloud SQL Auth Proxy or Cloud
      SQL Connectors aren't involved, otherwise a connection attempt might fail
- languages of Cloud SQL connector
  * Java
  * Python
  * Go
  * Node.js

### BigQuery

- pricing
  * compute
    + on-demand
      + charged per TiB of data scanned
        + the number of columns selected in a query affects the amount of data scanned
    + capacity pricing
      + charged per slot-hour (slots correspond to virtual CPUs and memory)
        + each slot roughly corresponds to 1 virtual CPU and a specific amount
          of memory
        + the preciseness is down to a minute
          + one minut is charged if only 10 seconds is used
        + charged by slots made available by autoscaler (not the exact slots
          that used to process data)
        + slot types
          + baseline - always hot and pays for it regardless of whether it is
            used or not
          + max - the maximum when BigQuery autoscales to meet a sudden workload
            spike
      + editions are standard, enterprise and enterprise plus
      + enterprise and enterprise plus allows 1-year or 3-year commitment with
        discounted price
      + enterprise has a higher up-time guarantee than standard and enterprise
        plus has a higher up-time guarantee than enterprise
      + enterprise has regional backup whereas enterprise plus has cross-region
        failover
      + enterprise plus has advanced data residency and geo-partitioning
      + enterprise and enterprise plus have VPC Service Controls support
        + standard edition does allow firewall rules to be set up
      + standard editition allows granting access to a column
        + enterprise and enterprise plus allows a number of ways to mark data
          and it can be configured per user role basis
  * storage
    + storage type
      + logical storage (default)
      + physical storage (charged on compressed size)
    + data type
      + active
      + long-term (after 90 days of no modification)
  * streaming inserts (charged per amount of data ingested)

> [!NOTE]
> As of December 2026, the [prices](https://cloud.google.com/bigquery/pricing)
> are as follows.
>
> - on-demand: `6.25 USD per TiB` of data scanned (the first 1 TiB per month is
>   free)
> - slot-hour: `0.04 USD` for standard, `0.06 USD` for enterprise and `0.10 USD`
>   for enterprise plus
> - active storage: about `0.023 USD per GiB per month` for logical storage and
>   `0.04 USD per GiB per month` for physical storage
> - long-term storage: about `0.016 USD per GiB per month` for logical storage
>   and `0.02 USD per GiB per month` for physical storage
> - streaming inserts: `0.025 USD per GiB` with Storage Write API over gRPC (the
>   first 2 TiB per month is free), or `0.01 USD per 200 MiB` over REST

- materialized view
  * user can run a query against a raw table and query optimizer can choose to
    use the materialized view instead
    + `Execution Details` contains message such as `Query was rewritten to use
      materialized view`
  * it supports incremental updates upon new data is streamed or loaded into the
    base table
  * if incremental update has not been completed yet, query optimizer will
  combine the data from materialized view and the base table to answer the query
  * complex `JOIN` should not be used
  * updates are charged as compute time
  * materialized view over BigLake tables (on Cloud Storage) is also available
  * partitioning and clustering is encouraged to make the materialized view more
    efficient
  * standard edition does not support joins between two large tables; enterprise
    and enterprise plus do support for specific star-schema patterns
  * only deterministic functions are allowed in the materialized view definition
    + `CURRENT_TIMESTAMP()` is not allowed

```sql
CREATE MATERIALIZED VIEW `project_id.dataset.daily_summary_mv`
OPTIONS (
  enable_refresh = true,
  refresh_interval_ms = 3600000, -- 1 hour in milliseconds
  max_staleness = INTERVAL "15" MINUTE
)
AS
SELECT
  transaction_date,
  store_id,
  SUM(amount) as total_revenue,
  COUNT(*) as transaction_count
FROM
  `project_id.dataset.raw_transactions`
GROUP BY
  1, 2;
```

- partitioning
  * types
    + time-unit column
      + column of type `DATE`, `TIMESTAMP` or `DATETIME`
    + ingestion time
      + upon arrival of data
    + integer range
      + `customer_id`
  * only partition matches filter will be scanned (the process of selecting
    partitions is called pruning)
  * it helps reduce cost as the charge of compute is based on the amount of data
    scanned
  * it divides data into separate physical files
  * the maximum number of partitions is `4000` per table
  * it allows cost estimation before running a query
- clustering
  * sort data within a partition or table based on at most `4` columns
  * it helps both filtering and aggregation as more data can be skipped
  * it improves join permformance if two tables are clustered on the same join
    keys

```sql
CREATE TABLE `project.dataset.sales_data`
(
  transaction_id STRING,
  customer_id INT64,
  order_date DATE,
  region STRING
)
-- 1. Partition by date to segment by time
PARTITION BY order_date
-- 2. Cluster by region and customer_id to sort within the dates
CLUSTER BY region, customer_id;
```

```sql
CREATE MATERIALIZED VIEW `my_project.my_dataset.daily_revenue_mv`
-- 1. PARTITIONING: Aligned with the base table's date column
PARTITION BY sale_date
-- 2. CLUSTERING: Optimized for the most common dashboard filters
CLUSTER BY region_id, store_status
OPTIONS (
  enable_refresh = true,
  refresh_interval_ms = 3600000, -- Refresh every hour
  max_staleness = INTERVAL "30" MINUTE -- Use cached data up to 30m old
)
AS
SELECT
  sale_date,
  region_id,
  store_status,
  SUM(amount) as daily_total,
  COUNT(*) as order_count
FROM
  `my_project.my_dataset.raw_sales`
GROUP BY
  1, 2, 3;
```

- BI Engine
  * it is a in-memory analysis service designed to provide sub-second query
    response times for interactive dashboards and data exploration
  * it serves as a caching layer
  * native looker intergation
  * it also supports Power BI or Tableau via ODBC or JDBC connectors
  * no building of "cubes" required
  * preferred tables is allowed such that one can "pin" critical tables to
    memory
  * pricing is separated from BigQuery and it is capacity-based where a
    reservation of memory is required
    + 1-year or 3-year commitments are available with discounted price
  * it can be used to reduce the cost of high-frequency, repetitive queries from
    BI tools
- BigQuery ML
  * to build, train and deploy ML models using standard SQL
  * it uses slots (a compute cost unit) to train models
  * once trained, the model is stored as a first-class object in your BigQuery
    dataset, just like a table or view.
    + queries can be made using `ML.PREDICT` function.
  * model types
    + linear regression
    + k-means clustering
    + time series forecasting (ARIMA_PLUS, TimesFM)
  * remotes models via Vertex AI can be used (such as `ML.GENERATE_TEXT`)
  * trained model is a snapshot of the data at the time of training
    + scheduled retraining is recommended to keep the model up-to-date with the
      latest data and this can be done using BigQuery Scheduled Query
    + continuous training is available enterprise plus where the model gets
      re-trained after a configured number of new rows added

```sql
-- predict the sale price of a house based on its square footage, age, and neighborhood

CREATE OR REPLACE MODEL `real_estate.price_prediction_model`
OPTIONS(
  model_type='linear_reg',
  input_label_cols=['sale_price'], -- What we are predicting
  ls_init_learn_rate=0.15,         -- Hyperparameter tuning
  data_split_method='random',
  data_split_eval_fraction=0.2
i) AS
SELECT
  sale_price,
  sq_ft,
  bedroom_count,
  bathroom_count,
  EXTRACT(YEAR FROM CURRENT_DATE()) - year_built AS house_age,
  neighborhood_id
FROM
  `real_estate.historical_listings`
WHERE
  sale_price IS NOT NULL;
```

```sql
-- group customers into 5 distinct "personas" based on their buying behavior

CREATE OR REPLACE MODEL `marketing.customer_segments`
OPTIONS(
  model_type='kmeans',
  num_clusters=5,                 -- You choose the number of segments
  standardize_features=TRUE,       -- CRITICAL: keeps $1,000 from outweighing 2 visits
  distance_type='cosine'           -- Better for high-dimensional behavior data
) AS
SELECT
  total_spend,
  avg_order_value,
  days_since_last_purchase,
  total_sessions_count
FROM
  `marketing.customer_behavior_metrics`;
```

```sql
- predict the next 30 days of sales for 500 different grocery stores

CREATE OR REPLACE MODEL `retail.daily_sales_forecast`
OPTIONS(
  model_type='arima_plus',
  time_series_timestamp_col='sale_date',
  time_series_data_col='total_revenue',
  time_series_id_col='store_id',   -- Forecasts for each store individually
  holiday_region='US',             -- Auto-adjusts for Black Friday/Christmas
  clean_spikes_and_dips=TRUE       -- Ignores one-time data glitches
) AS
SELECT
  sale_date,
  total_revenue,
  store_id
FROM
  `retail.sales_history`;
```

```sql
-- predict the next 30 days of sales for 500 different grocery stores
-- only available in enterprise and enterprise plus editions

SELECT * FROM AI.FORECAST(
  TABLE `retail.sales_history`,
  horizon => 30,
  time_col => 'sale_date',
  value_col => 'total_revenue',
  id_col => 'store_id'
);
```

- data ingestion
  * Pub/Sub
    + set up subscription to push to BigQuery directly
      + CDC is supported where if message contains field `_CHANGE_TYPE` (with
        value `INSERT`, `UPDATE` or `DELETE`), the corresponding action will be
        taken in BigQuery

```sh
gcloud pubsub subscriptions create "sales-export-sub" \
    --topic="mobile-events" \
    --bigquery-table="my-project:analytics.sales" \
    --use-table-schema \
    --message-transforms-file="transform.js" \
    --write-metadata
```
    + via Dataflow
      + python, javascript or SQL-based approach is available for transformation

```py
import json

def process(input_json):
    # Dataflow passes the message as a JSON string
    data = json.loads(input_json)

    # 1. Rename field
    sensor_id = data.get('s_id')

    # 2. Complex Python calculation (F to C)
    temp_f = data.get('temp_f', 0)
    temp_c = (temp_f - 32) * 5.0/9.0

    # 3. Add logic
    status = "ALARM" if temp_c > 35 else "NORMAL"

    # Return a JSON string that matches the BigQuery schema
    result = {
        "sensor_id": sensor_id,
        "temp_c": round(temp_c, 2),
        "status": status
    }

    return json.dumps(result)
```

```sh
gcloud dataflow flex-template run "iot-ingestion-job" \
    --project="my-project-id" \
    --region="us-central1" \
    --template-file-gcs-location="gs://dataflow-templates-us-central1/latest/flex/PubSub_to_BigQuery_Xlang" \
    --parameters \
inputTopic="projects/my-project-id/topics/iot-raw-data",\
outputTableSpec="my-project-id:dataset.sensor_readings",\
outputDeadletterTable="my-project-id:dataset.failed_sensor_data",\ ## used when the python script throws an error
pythonExternalTextTransformGcsPath="gs://my-bucket/scripts/transform.py",\
pythonExternalTextTransformFunctionName="process"
```

```sql
-- This query runs as a permanent Dataflow job
INSERT INTO `project.dataset.enriched_sales`
SELECT
    s.sale_id,
    s.amount,
    s.timestamp,
    t.region_name,
    t.manager_email
FROM
    -- The streaming source
    pubsub.topic.`my-project`.`sales-topic` AS s
INNER JOIN
    -- The static reference table
    `my-project.reference_data.stores` AS t
ON
    s.store_id = t.store_id;
```

- data structure
  * flatten table is preferred to normalised tables to avoid table joins
  * nested and repeated fields are supported where it is considered storing data
    in the same row
    + it may not be preferred when the table needs to work with Looker or Tableau
      + use materialised view to flatten the data for Looker or Tableau

### Looker

- it has Google Connectors to integrate with different data sources

### Cloud Spanner

- it has graph database capability
- it defines a graph schema on top of a relational schema
- in terms of scaling, it has a concept of nodes where it can provide
  horizontal scaling
- query can be made in GQL as well as traditional SQL
- there is an advantage that no synchronization is needed between
  the graph and the relational data database because it is one database
- it does have full-text search
  * auto-enhanced search
    + increase the matching text variants to find similar phrases in the
      searched text
    + there is variety of tokenizers (like ElasticSearch)
- search results can be rank by vector emdeddings
- it has a PostgreSQL interface

### Google Calendar

- in "Add people" in calendar, emails of GCP service account can be used

## APIs

### Vision API

- it can be used as OCR to extract text from images
- the returned result has the following hierarchy
  * `pages`
  * `blocks`
  * `paragraphs`
  * `words`
  * `symbols`

## Tools

- [gcpdiag](https://github.com/GoogleCloudPlatform/gcpdiag) a lint tool to find
  configuration issues on GCP
  * `gcpdiag lint project=your_project_id`
  * in case there is a problem with authentication, run `gcloud auth login
    --update-adc` to create application credentials and the tool will read from
    this default
- [xavidop/dialogflow-cx-cli](https://github.com/xavidop/dialogflow-cx-cli)
  helps Dialogflow CX users test their agents and interact with them in various
  ways; it also helps interact with the text-to-speech and speech-to-text APIs
  in Google Cloud
- [CodeMender](https://cloud.google.com/security/codemender) an AI agent for
  code security which finds and fixes vulnerabilities in code

> [!NOTE]
> As of December 2026, CodeMender is still in preview.
