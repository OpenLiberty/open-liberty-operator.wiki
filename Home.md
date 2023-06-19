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
  displayName: Open Liberty 1.2.1-rc.1
  image: 'icr.io/appcafe/open-liberty-operator-catalog@sha256:29336b13cbda6c9eabc368ae02f3d0b8d5bddfd7fc8f88aef9a67a3af726db0a'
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

<!--
3. To install the Operator using kustomize, use the artifacts in https://github.com/OpenLiberty/open-liberty-operator/tree/kustomize-jy/internal/deploy/kustomize/daily, but replace the Operator image referenced [here](https://github.com/OpenLiberty/open-liberty-operator/blob/a37327a09714d451305c923487047d0a37f76697/internal/deploy/kustomize/daily/base/open-liberty-operator.yaml#L54) with the following value:
```
        image: cp.stg.icr.io/cp/open-liberty-operator@sha256:208ac26b219e6f93554bd3b6c261e862bf1a3f3e11dd219efe82b7f5c6b6a6dd
```
-->
3. Create custom resources (CRs) to deploy applications and to gather trace/dump:
- Sample CRs are available from the OpenShift UI as well as in [this folder](https://github.com/OpenLiberty/open-liberty-operator/tree/main/config/samples)
- Configuration options within the CRs (under `.spec` section) are the same as Runtime Component Operator and WebSphere Liberty Operator. Their relevant documentations are [here](https://github.com/application-stacks/runtime-component-operator/blob/main/internal/doc/draft-user-guide-v1.adoc) and [here](https://www.ibm.com/docs/en/was-liberty/base?topic=operator-using-websphere-liberty). Just change the `apiVersion` and `kind` to the following:
```
apiVersion: apps.openliberty.io/v1
kind: OpenLibertyApplication
```
<!-- - Follow the [documentation](https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/user-guide-v1beta2.adoc#configuration) for Open Liberty Operator until the WebSphere Liberty documents are available -->
<!--- Follow the documentation at https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/readme.adoc-->