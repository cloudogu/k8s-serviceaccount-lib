# ServiceAccountRequest Custom Resource

Ein ServiceAccountRequest ist eine Kubernetes-Custom-Resource, die einen Producer auffordert, einen Service-Account für einen Consumer zu erstellen und ist das Gegenstück zum [ServiceAccountProducer](serviceaccountproducer_cr_de.md). Der Request benennt einen Producer und übergibt optional Parameter. Der [Service-Account-Operator](https://github.com/cloudogu/service-account-operator) ermittelt daraufhin den passenden Producer, erstellt den Account und schreibt die Zugangsdaten in ein Secret im Namespace des Requests.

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

Der in `spec.producer` angegebene Name muss mit dem Feld `spec.producer` einer existierenden [ServiceAccountProducer-CR](serviceaccountproducer_cr_de.md) übereinstimmen. Über `spec.params` übergebene Parameter werden gegen die vom jeweiligen Producer definierten `params` validiert.

Die Resource ist namespaced.

## Consumer und Producer (`spec`)

- `consumer`: Name des anfragenden Dogus oder der Komponente. Der Name ist **unveränderlich** und kann nach dem Erstellen nicht mehr geändert werden.
- `consumerType`: Typ des Anfragenden: `Dogu` oder `Component`. Dieser wird benötigt, damit der Operator den Consumer neu starten kann, sobald ein optionaler Account später verfügbar wird. Er ist **unveränderlich** und kann nach dem Erstellen nicht mehr geändert werden.
- `producer`: Name des Producers, der den Request verarbeiten soll. Muss dem Feld `spec.producer` einer [ServiceAccountProducer-CR](serviceaccountproducer_cr_de.md) entsprechen. Er ist **unveränderlich** und kann nach dem Erstellen nicht mehr geändert werden.

## Parameter (`spec.params`)

- `params` *(optional)*: Map von Parametern, die an den Producer übergeben werden, um zu beeinflussen, wie der Service-Account erstellt wird. Die verfügbaren Parameter werden vom Producer über dessen `params.attributes` definiert. Parameter, die der Producer als `required` aufführt, müssen hier übergeben werden. 

## Rotation (`spec.rotation`)

- `rotation` *(optional)*: Konfiguriert die periodische Neuerstellung des Service-Accounts.
  - `enabled`: Gibt an, ob die Rotation aktiviert ist (Standard `false`)
  - `rotation`: Zeitplan, nach dem der Account neu erstellt wird, angegeben als Cron-Ausdruck (z. B. `0 3 * * *`) oder als vordefiniertes Makro (`@daily`, `@weekly`, `@monthly`, `@hourly`, `@yearly`/`@annually`). Erforderlich, wenn `enabled` gleich `true` ist.

## Secret-Referenz (`spec.secretRef`)

- `secretRef` *(optional)*: Ziel-Secret, in das der erzeugte Service-Account geschrieben wird.
  - `secretRef.name`: Name des Secrets. Wird `secretRef` weggelassen, wird der Account in ein Secret geschrieben, das wie die ServiceAccountRequest-Ressource benannt ist. Das tatsächlich verwendete Secret wird in `status.secretRef` gemeldet.

## Optionale Requests (`spec.optional`)

- `optional` *(optional)*: Gibt an ob der Request optional ist (Standard `false`). Ist der Wert `true` und der benannte Producer nicht verfügbar, wird der Request erneut versucht, anstatt fehlzuschlagen. Der Consumer wird (neu) gestartet, sobald der Account erstellt werden k.

## Status

Der Status wird vom Operator gepflegt und ist schreibgeschützt.

- `conditions`: Standard-Kubernetes-Conditions, die den aktuellen Zustand des Requests beschreiben. Der relevante Condition-Typ ist:
  - `ServiceAccountReady`: Gibt an ob der Service-Account erstellt wurde. Mögliche `Reason`:
    - `ServiceAccountCreated`: Der Account wurde erfolgreich erstellt
    - `ServiceAccountFailed`: Die Erstellung ist während des HTTP-Aufrufs oder Exec fehlgeschlagen
    - `InvalidParameters`: Die Spec-Validierung ist fehlgeschlagen (z. B. weil ein erforderlicher Parameter fehlt)
    - `ProducerNotFound`: Der (optionale) Producer ist nicht verfügbar
- `secretRef.name`: Name des Secrets, in das der Service-Account tatsächlich geschrieben wurde
- `lastRotation`: Zeitstempel der letzten Rotation

## Beispiele

### Minimaler Request

Fordert einen Service-Account vom Producer `nexus` für das Dogu `grafana` an. Die Zugangsdaten werden in ein Secret namens `grafana` (der Name des Requests) geschrieben.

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

### Request mit Parametern

Übergibt Parameter an den Producer. Die Parameternamen und erlaubten Werte werden vom Producer über dessen `params.attributes` definiert (siehe [ServiceAccountProducer — HTTP-Producer mit Parametern](serviceaccountproducer_cr_de.md#http-producer-mit-parametern)).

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

### Request mit Rotation

Erstellt den Service-Account täglich um 03:00 Uhr neu.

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

### Optionaler Request mit eigener Secret-Referenz

Markiert den Request als optional, sodass die Erstellung erneut versucht wird, falls der Producer nicht verfügbar ist. Die Zugangsdaten werden in ein Secret namens `grafana-nexus-credentials` geschrieben.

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
