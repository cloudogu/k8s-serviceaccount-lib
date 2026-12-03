# ServiceAccountRequest Custom Resource

A ServiceAccountRequest is a Kubernetes custom resource that asks a producer to create a service account for a consumer and is the counterpart of the [ServiceAccountProducer](serviceaccountproducer_cr_en.md). The request names a producer and optionally passes parameters while the [service account operator](https://github.com/cloudogu/service-account-operator) resolves the matching producer, creates the account and writes the credentials into a secret in the request's namespace.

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

The name given in `spec.producer` must match the `spec.producer` field of an existing [ServiceAccountProducer](serviceaccountproducer_cr_en.md). Any parameters passed through `spec.params` are validated against the `params` defined by that producer.

The resource is namespaced. 

## Consumer and producer (`spec`)

- `consumer`: name of the requesting Dogu or component. It is **immutable** and cannot be changed after creation.
- `consumerType`: type of the requester, one of `Dogu` or `Component`. This is required so the operator can restart the consumer once an optional account becomes available later. It is **immutable** and cannot be changed after creation.
- `producer`: name of the producer that should process the request. Must correspond to the `spec.producer` field of a [ServiceAccountProducer](serviceaccountproducer_cr_en.md). It is **immutable** and cannot be changed after creation.

## Parameters (`spec.params`)

- `params` *(optional)*: map of parameters passed to the producer to configure how the service account is created. The available parameters are defined by the producer through its `params.attributes`. Parameters that the producer lists as `required` must be supplied here. Both keys and values are strings.

## Rotation (`spec.rotation`)

- `rotation` *(optional)*: configures periodic recreation of the service account.
  - `enabled`: whether rotation is enabled (default `false`)
  - `rotation`: schedule on which the account is recreated, given as a cron expression (e.g. `0 3 * * *`) or a predefined macro (`@daily`, `@weekly`, `@monthly`, `@hourly`, `@yearly`/`@annually`). Required when `enabled` is `true`.

## Secret reference (`spec.secretRef`)

- `secretRef` *(optional)*: target secret the generated service account is written to.
  - `secretRef.name`: name of the secret. If `secretRef` is omitted, the account is written to a secret named after the ServiceAccountRequest resource. The secret that was actually used is reported in `status.secretRef`.

## Optional requests (`spec.optional`)

- `optional` *(optional)*: whether the request is optional (default `false`). If `true` and the named producer is not available, the request is retried instead of failing. The consumer is (re)started once the account has been created.

## Status

The status is maintained by the operator and is read-only.

- `conditions`: standard Kubernetes conditions describing the current state of the request. The relevant condition type is:
  - `ServiceAccountReady`: whether the service account has been created. Corresponding `Reason`s are:
    - `ServiceAccountCreated`: the account was created successfully
    - `ServiceAccountFailed`: creation failed during the HTTP call or exec
    - `InvalidParameters`: spec validation failed (e.g. a required parameter is missing)
    - `ProducerNotFound`: the (optional) producer is not available
- `secretRef.name`: name of the secret the service account was actually written to
- `lastRotation`: timestamp of the last rotation

## Examples

### Minimal request

Requests a service account from the `nexus` producer for the `grafana` Dogu. The credentials are written to a secret named `grafana` (the request's name).

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountRequest
metadata:
  name: grafana
  namespace: ecosystem
spec:
  consumer: grafana
  consumerType: Dogu
  producer: nexus
```

### Request with parameters

Passes parameters to the producer. The parameter names and allowed values are defined by the target producer through its `params.attributes` (see [ServiceAccountProducer — HTTP producer with parameters](serviceaccountproducer_cr_en.md#http-producer-with-parameters)).

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountRequest
metadata:
  name: grafana
  namespace: ecosystem
spec:
  consumer: grafana
  consumerType: Dogu
  producer: nexus
  params:
    role: reader
    readonly: "true"
```

### Request with rotation

Recreates the service account every day at 03:00.

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountRequest
metadata:
  name: grafana
  namespace: ecosystem
spec:
  consumer: grafana
  consumerType: Dogu
  producer: nexus
  rotation:
    enabled: true
    rotation: "0 3 * * *"
```

### Optional request with a custom target secret

Marks the request as optional so it is retried if the producer is not available. Writes the credentials to a secret named `grafana-nexus-credentials` instead of the default.

```yaml
apiVersion: k8s.cloudogu.com/v2
kind: ServiceAccountRequest
metadata:
  name: grafana
  namespace: ecosystem
spec:
  consumer: grafana
  consumerType: Dogu
  producer: nexus
  optional: true
  secretRef:
    name: grafana-nexus-credentials
```
