# Install Open Liberty Operator Development driver (for testing and demo purposes only)

**Note: This driver is for internal testing and demo purposes only. For production use, refer to the [instructions here](https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/readme.adoc)**

1. Update your OpenShift cluster with a global pull secret for the cp.stg.icr.io entitled registry:
 - Get an entitlement key to the IBM Entitled Container Fulfillment Registry. Log in to [MyIBM Container Software Library](https://wwwpoc.ibm.com/myibm/products-services/containerlibrary) with the IBMid and password that are associated with the entitled software. Click on 'View library' on the left and it should show that you have entitlement for 'all' IBM software. Follow the process under [Obtaining a staging entitlement key](https://github.ibm.com/alchemy-registry/image-iam/blob/master/obtaining_entitlement.md#obtaining-a-staging-entitlement-key) if you are not able to access the library or you don't have entitlement to 'all' IBM software.
 - In the Entitlement keys section, select `Copy key` to copy the entitlement key to the clipboard.
 - Use the console to configure the global pull secret with entitled registry (cp.stg.icr.io) credentials.
 - In the console, click `Workloads` > `Secrets` and select the `openshift-config` namespace.
 - Find the existing `pull-secret` secret.
 - Select `Edit Secret`.
 - Click `Add Credentials` to add an entry for the entitled registry. Specify `cp.stg.icr.io` as the registry server address, `cp` as the username, and the entitlement key that you obtained in the previous step as the password.

2. To install the Operator using Operator Lifecycle Manager (OLM). Skip 2.1, 2.2 and 2.3 and follow step 3 if you want to use the kustomize-based install option:

2.1. Create `ImageContentSourcePolicy` for mirroring (this is needed because Operator artifacts are built with production registry reference, but until we GA the images would only be in the staging registry):
 ```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
    name: mirror-config
spec:
    repositoryDigestMirrors:
    - mirrors:
      - cp.stg.icr.io/cp
      source: cp.icr.io/cp
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/cpopen
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/appcafe
 ```
(To apply the resources, create a file and then copy and paste the contents above on your oc enabled system and run oc apply -f \<fileName>\)

2.2. Add the CatalogSource for Open Liberty Operator:
<!--Use the latest release available [here](https://github.com/WASdev/websphere-liberty-operator/releases) as the tag name of the image (i.e. `1.0.0-20220405-1800`)-->
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: olo-catalog
  namespace: openshift-marketplace
spec:
  displayName: Open Liberty 1.5.2-rc.1
  image: 'icr.io/appcafe/open-liberty-operator-catalog@sha256:ddea0324bcd019ab716e39bd0fe0c78e8a51698c8a13f60880a1caabd25e5393'
  sourceType: grpc
```
 
2.3. Install or Upgrade the Open Liberty Operator via OperatorHub:

2.3.1. To Install the Open Liberty Operator:
- From the OpenShift UI, click on `Operators` and then `OperatorHub`
- In the search box type `open liberty`. Sometimes it takes a few minutes for the CatalogSource to be loaded by OCP. The operator won't show up until the CatalogSource is loaded. 
- Select the Open Liberty operator and click Install
- Complete the install with the default options

2.3.2. To Upgrade the Open Liberty Operator:
- Uninstall the OLO Operator
- Go to Administration > CustomResourceDefinitions
- Find `CatalogSource`
- Click on Instances and find `olo-catalog`
- Either update image SHA value from wiki or just delete `olo-catalog` instance and recreate from the wiki page with the latest sha value
- Complete the install with the default options

3. Alternative install options:
- To install the Operator using kubectl, use the artifacts in https://github.com/OpenLiberty/open-liberty-operator/tree/deploy-1.5.2/internal/deploy/kubectl
- To install the Operator using kustomize, use the artifacts in https://github.com/OpenLiberty/open-liberty-operator/tree/deploy-1.5.2/internal/deploy/kustomize/daily

4. Create custom resources (CRs) to deploy applications and to gather trace/dump:
- Sample CRs are available from the OpenShift UI as well as in [this folder](https://github.com/OpenLiberty/open-liberty-operator/tree/main/config/samples)
- Follow the documentation at https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/user-guide-v1.adoc

---


<!--
## New features in 1.5.0

### Autoscaling

- [Support for high availability (autoscaling) with additional metrics](https://github.com/WASdev/websphere-liberty-operator/issues/741) - As of now only CPU-based autoscaling is supported. This feature will add support for memory and other metrics (Kubernetes, [custom metrics](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#scaling-on-custom-metrics)). 

Example:
```
spec:
  resources:
    requests:
      cpu: "0.2"
      memory: 64Mi
  autoscaling:
    maxReplicas: 5
    minReplicas: 3
    targetCPUUtilizationPercentage: 70
    targetMemoryUtilizationPercentage: 80
    metrics:
    - type: Pods
      pods:
        metric:
          name: packets-per-second
        target:
          type: AverageValue
          averageValue: 1k
```

### Performance Data

- [Support Day 2 Operation to collect performance data using linperf](https://github.com/OpenLiberty/open-liberty-operator/issues/739). Additional information on lineperf: 
  - https://www.ibm.com/support/pages/mustgather-performance-hang-or-high-cpu-issues-websphere-application-server-linux
  - https://www.ibm.com/support/pages/node/1073532?view=full

```
kind: OpenLibertyPerformanceData
apiVersion: apps.openliberty.io/v1
metadata:
  name: openliberty-performance-data-sample
  namespace: liberty
spec:
  interval: 30
  podName: Specify_Pod_Name_Here
  timespan: 120
```

Pre-requisites:
- Serviceability storage must be configured in WebSphereLibertyApplication
- The application/pod image must have the following libraries added at image build time:
```
USER 0
RUN command -v yum && pkgcmd=yum || pkgcmd=microdnf && ($pkgcmd update -y && $pkgcmd install -y procps-ng net-tools ncurses hostname)
USER 1001
```

### Optional pull secrets

- [Support optional pull secrets in service account](https://github.com/OpenLiberty/open-liberty-operator/issues/726)

```
spec:
  serviceAccount:
    skipPullSecretValidation: true
```

### Other changes
- The base of Operator and the catalog souce images are updated from UBI 8 minimal to UBI 9 minimal
- Operator SDK and other APIs are updated
-->
<!--
## New features in 1.4.0

### Password Encryption support

To enable the password encryption support:
1. Create a Secret named `wlp-password-encryption-key` in the same namespace as the OpenLibertyApplication CR instance. Within the secret, the encryption key must be specified using `passwordEncryptionKey`. Note that the encryption key will be shared by all CR instances, that enable password encryption, in the namespace.

```
apiVersion: v1
kind: Secret
metadata:
  name: wlp-password-encryption-key
type: Opaque
stringData:
  passwordEncryptionKey: randomkey
```

2. Set `.spec.managePasswordEncryption` to `true` in the CR.

```
spec:
  managePasswordEncryption: true
```

The Operator will handle mounting the encryption key into the app and enable the necessary Liberty server configuration to use it. 

LTPA support from 1.3 should continue to work as before. When `.spec.manageLTPA` is enabled with `.spec.managePasswordEncryption`, then the password of the LTPA key will also be encrypted with the specified key by the Operator.

---

### Configure DNS

DNS can be configured in OpenLibertyApplication CR using the new fields:
- `.spec.dns.config`: The DNS Config for the application pod.
- `.spec.dns.policy`: The DNS Policy for the application pod. Defaults to ClusterFirst.

Example:
```
spec:
  dns:
    config:
      nameservers:
        - 8.8.8.8
        - 1.1.1.1
    policy: None
```

Refer to the Kubernetes documentation for general information on [DNS Config](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-dns-config) and [DNS Policy](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy).

---

### Tolerations

Tolerations can be configured in OpenLibertyApplication CR using the new field:
- `.spec.dns.tolerations`: Tolerations to be added to application pods. Tolerations allow the scheduler to schedule pods on nodes with matching taints.

Example:
```
spec:
  tolerations:
  - key: "key1"
    operator: "Equal"
    value: "value1"
```

Refer to the Kubernetes documentation for general information on [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/).
-->

