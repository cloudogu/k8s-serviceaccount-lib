# ServiceAccountProducer Custom Resource

A ServiceAccountProducer is a Kubernetes custom resource that declares **how** service accounts for a given producer are created.
It is the counterpart of the [ServiceAccountRequest](serviceaccountrequest_cr_en.md): a request names a producer, and the [service account operator](https://github.com/cloudogu/service-account-operator) uses the matching ServiceAccountProducer to actually create the account and write the result into a secret.

A producer offers one or two creation strategies — an **HTTP** endpoint (`spec.http`) and/or a pod **exec** call (`spec.exec`). At least one of the two must be defined. Each strategy declares the parameters (`params.attributes`) that a request may supply and the values (`return`) that are written back into the consumer's secret.

The resource is namespaced. Its short name is `sapr`.

## Producer name (`spec.producer`)

- `producer` — name of the service account producing Dogu or component. A [ServiceAccountRequest](serviceaccountrequest_cr_en.md) refers to this value through its own `spec.producer` field. This field is **immutable** — it cannot be changed after the resource has been created.

## HTTP strategy (`spec.http`)

Creates service accounts by calling an HTTP endpoint. The endpoint has to implement the verbs `PUT`, `POST` and `DELETE` to update, create and delete service accounts.

- `endpoint` — URL used to create service accounts (e.g. `https://nexus:8081/api/cloudogu/service-account`)
- `authSecret` — reference to the secret holding the credentials used to authenticate against the endpoint
  - `authSecret.name` — name of the secret
  - `authSecret.key` — key within the secret that contains the credentials (e.g. `auth`)
- `params` *(optional)* — definition of the parameters the endpoint accepts, see [Parameters](#parameters-params-spechttpparams--specexecparams)
- `return` — definition of the values the endpoint returns, see [Return values](#return-values-specreturn)
- `priority` *(optional)* — priority used to choose a strategy when both `http` and `exec` are configured

## Exec strategy (`spec.exec`)

Creates service accounts by executing a command inside a pod (via the Kubernetes exec API). The target pod is chosen through a label selector.

- `command` — command executed inside the selected pod to create the service account (e.g. `/create-sa.sh`)
- `selector` — [label selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors) used to select the pod the command is executed in. Supports `matchLabels` and `matchExpressions`.
- `params` *(optional)* — definition of the parameters the command accepts, see [Parameters](#parameters-params-spechttpparams--specexecparams)
- `return` — definition of the values the command returns, see [Return values](#return-values-specreturn)
- `priority` *(optional)* — priority used to choose a strategy when both `http` and `exec` are configured

## Parameters (`params`, `spec.http.params` / `spec.exec.params`)

`params` describes which parameters a [ServiceAccountRequest](serviceaccountrequest_cr_en.md) may pass to the producer through its `spec.params` field.

- `attributes` — map of the attributes that can be used to create the service account. The map key is the attribute name; each value describes the attribute:
  - `description` — human-readable description of the attribute
  - `type` — type of the attribute, one of `string`, `boolean` or `integer` (default `string`)
  - `enum` *(optional)* — allowed values when `type` is `string`
  - `order` *(optional)* — order in which the attribute should be presented
- `required` *(optional)* — list of attribute names that must be supplied by the request

## Return values (`spec.return`)

`return` describes the values the producer returns after a service account has been created. Each returned value is written as a key into the consumer's secret.

- The map key is the name of the returned value (and the key under which it is stored in the secret).
- `description` — human-readable description of the returned value.

## Status

The status subresource is maintained by the operator and is read-only.

- `conditions` — standard Kubernetes conditions describing the current state of the producer. The relevant condition type is:
  - `Ready` — whether the producer is usable. Possible reasons when it is not ready:
    - `AuthSecretNotFound` — the secret referenced by `spec.http.authSecret` does not exist
    - `ConnectionFailed` — the endpoint is not reachable (e.g. because of missing network policies)
    - `InvalidConfiguration` — the configuration is invalid (e.g. the label selector matched no pods)
- `lastExecution` — timestamp of the last time the producer was executed

You can inspect a producer with:

```bash
kubectl get serviceaccountproducers
# or using the short name
kubectl get sapr
```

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
    endpoint: https://nexus:8081/api/cloudogu/service-account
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
    endpoint: https://nexus:8081/api/cloudogu/service-account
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
