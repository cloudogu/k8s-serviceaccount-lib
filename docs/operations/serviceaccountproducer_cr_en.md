# ServiceAccountProducer Custom Resource

A ServiceAccountProducer is a Kubernetes custom resource that declares **how** service accounts for a given producer are created. It is the counterpart of the [ServiceAccountRequest](serviceaccountrequest_cr_en.md) that names a producer and the [service account operator](https://github.com/cloudogu/service-account-operator) uses the matching ServiceAccountProducer-CR to create the account and write the result into a secret.

```mermaid
---
title: CES-MN
---
flowchart TD
    subgraph "consumerside"
        consumer["Consumer"]
        sare["Service Account Request"]
        consumer -->|deploys|sare
    end

    subgraph "producerside"
        sapr["Service Account Producer"]
        producer["Producer"]
        producer -->|deploys|sapr
    end
    
    saOp["Service Account Operator"]
    saOp --->|requests credentials via API|producer
    producer --->|returns credentials| saOp
    saOp -->|writes credentials into consumer secret|consumer
```

A producer offers two creation strategies: an **HTTP** endpoint (`spec.http`) and/or a pod **exec** call (`spec.exec`). At least one of the two must be defined. Each strategy declares the parameters (`params.attributes`) that a request may supply and the values (`return`) that are written back into the consumer's secret.

The resource is namespaced.

## Producer name (`spec.producer`)

- `producer`: name of the service account producing Dogu or component. A [ServiceAccountRequest](serviceaccountrequest_cr_en.md) refers to this value through its own `spec.producer` field. This field is **immutable** so it cannot be changed after the resource has been created.

## HTTP strategy (`spec.http`)

Creates service accounts by calling an HTTP endpoint. The endpoint has to implement the verbs `PUT`, `POST` and `DELETE` to update, create and delete service accounts.

- `endpoint`: URL used to create service accounts (e.g. `http://nexus:8081/api/cloudogu/service-account`)
- `authSecret`: reference to the secret holding the credentials used to authenticate against the endpoint
  - `authSecret.name`: name of the secret
  - `authSecret.key`: key within the secret that contains the credentials (e.g. `auth`)
- `params` *(optional)*: definition of the parameters the endpoint accepts, see [Parameters](#parameters-spechttpparams--specexecparams)
- `return`: definition of the values the endpoint returns, see [Return values](#return-values-specreturn)
- `priority` *(optional)*: priority used to choose a strategy when both `http` and `exec` are configured

## Exec strategy (`spec.exec`)

Creates service accounts by executing a command inside a pod (via the [Kubernetes-Exec-API](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)). The target pod is chosen through a label selector.

- `command`: command executed inside the selected pod to create the service account (e.g. `/create-sa.sh`)
- `selector`: [label selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors) used to select the pod the command is executed in. Supports `matchLabels` and `matchExpressions`.
- `params` *(optional)*: definition of the parameters the command accepts, see [Parameters](#parameters-spechttpparams--specexecparams)
- `return`: definition of the values the command returns, see [Return values](#return-values-specreturn)
- `priority` *(optional)*: priority used to choose a strategy when both `http` and `exec` are configured

## Parameters (`spec.http.params` / `spec.exec.params`)

`params` describes which parameters a [ServiceAccountRequest](serviceaccountrequest_cr_en.md) may pass to the producer through its `spec.params` field.

- `attributes`: map of the attributes that can be used to create the service account. The map key is the attribute name while each value describes the attribute:
  - `description`: human-readable description of the attribute
  - `type`: type of the attribute, one of `string`, `boolean` or `integer` (default `string`)
  - `enum` *(optional)*: allowed values when `type` is `string`
  - `order` *(optional)*: order in which the attribute should be presented
- `required` *(optional)*: list of attribute names that must be supplied by the request

## Return values (`spec.return`)

`return` describes the structure of the credentials that the producer returns after creation. Each returned value is written as a key in the consumer's secret.

- The map key is the name of the returned value (and the key under which it is stored in the secret).
- `description`: human-readable description of the returned value.

## Status

The status, in the form of `conditions`, is maintained by the operator and is read-only. The `conditions` describe the producer's current state. The following `conditions` exist, along with their respective `Reason`:

- `Ready`: Indicates whether the resource was processed successfully; if not, the following `Reason`s could be the cause:
  - `AuthSecretNotFound`: The secret referenced via `spec.http.authSecret` does not exist 
  - `ConnectionFailed`: The endpoint is unreachable (e.g., due to missing network policies)
  - `InvalidConfiguration`: The configuration is invalid (e.g., the label selector did not find any pods)

## Examples

### Minimal HTTP producer

An HTTP producer that creates accounts by calling a REST endpoint and returns a username and password into the secret.

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountProducer
metadata:
  name: nexus
  namespace: ecosystem
spec:
  producer: nexus
  http:
    endpoint: http://nexus:8081/api/cloudogu/service-account
    authSecret:
      name: nexus-sa-auth
      key: auth
    return:
      username:
        description: The username of the created service account
      password:
        description: The password of the created service account
```

### HTTP producer with parameters

This producer accepts two parameters. `role` is restricted to a fixed set of values through `enum` and is listed in `required`, so every [ServiceAccountRequest](serviceaccountrequest_cr_en.md) targeting this producer must supply it.

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountProducer
metadata:
  name: nexus
  namespace: ecosystem
spec:
  producer: nexus
  http:
    endpoint: http://nexus:8081/api/cloudogu/service-account
    authSecret:
      name: nexus-sa-auth
      key: auth
    params:
      attributes:
        role:
          description: The role assigned to the service account
          type: string
          enum:
            - reader
            - writer
          order: 1
        readonly:
          description: Whether the account has read-only access
          type: boolean
          order: 2
      required:
        - role
    return:
      username:
        description: The username of the created service account
      password:
        description: The password of the created service account
```

### Exec producer

This producer creates accounts by executing a script inside the pod selected by the label selector.

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountProducer
metadata:
  name: postgresql
  namespace: ecosystem
spec:
  producer: postgresql
  exec:
    command: /create-sa.sh
    selector:
      matchLabels:
        app: postgresql
    return:
      username:
        description: The username of the created database account
      password:
        description: The password of the created database account
      database:
        description: The name of the created database
```
