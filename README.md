# Inference API Deployment

This repository holds a [Helm Chart](https://helm.sh/) definition for
the ALCF Inference Service API.

Set your environment variables:
```bash
NAMESPACE=alcf-inference-service
ROBOT_ACCOUNT_USERNAME=<YOUR-ROBOT-ACCOUNT-USERNAME>
REGISTRY=goharbor.alcf.anl.gov
PROJECT=inference-service
```

## Structure of this repository

There are three primary components to this repository:

- `Chart.yaml`: Holds the metadata about this chart, such as its
  version (of the chart itself, not the applications it deploys),
  description and its dependencies.
- `templates/`: A set of templated yaml files representing the set of
  resources that will be deployed to a Kubernetes cluster when
  instantiated. Templates are rendered using the golang
  `text/template` library, with some helm-provided utilities.
- `values.yaml`: A file containing the *default* values of parameters
  to the chart. These represent the points of customization with which
  templates are rendered, and which can be overridden by
  administrators on a per-instantiation basis.

## Development Requirements

To work with this repository, you will need the `helm` CLI tool. If
you want to deploy the chart to a cluster for testing, you will also
need the `kubectl` CLI tool, with an approriate `KUBECONFIG` file for
access to a cluster with appropriate RBAC permissions.

## Common tasks

In this section, we describe common tasks that one might want to
perform with the chart in this repository.

### Rendering the chart with a set of custom values

To render the chart, you need to use the `helm template` command as follows:

```bash
helm template . --values values.yaml
```
   
This process will print out the set of all manifests to standard
output. You can explore `helm template -h` for additional options.

### Cutting a chart release

Once you have a version of the chart that you are comfortable with,
you will want to generate a package artifact representing a release. Ensure that the version number in `Chart.yaml` reflects the desired semantic versioning.
   
Package the chart:
```bash
helm package .
```

Check the packaged artifact:
```bash
tar tvfz <chart-name>-<chart-version>.tgz
```

### Publishing a chart release

A packaged chart artifact can be pushed to a repository for use with
tools such as the helm CLI for installation, or ArgoCD:

Ensure you have credential access to an OCI registry (such as goharbor):
```bash
helm registry login -u $ROBOT_ACCOUNT_USERNAME https://$REGISTRY/$PROJECT
```

Push the chart to the registry:
```bash
helm push ./<chart-name>-<chart-version>.tgz oci://$REGISTRY/$PROJECT
```

### Apply the chart to a cluster

During development, you may want to test your chart by instantiating
it in a cluster. There are multiple methods for this, including the
use of the helm CLI tool itself. However, a more portable method is to
render the chart using the CLI tool, and applying with `kubectl`:

```bash
helm template . --values values.yaml --namespace $NAMESPACE | kubectl apply -f -
```
## Debuggin Tips

During development, if your pod crashes but you want to go inside to investigate, use an image that does not start the application, and add this to the facility-api.yml file (under containers):

```
        command:
          - /bin/sh
          - -c
          - sleep infinity
```

Then deploy the application, and go inside the pod.