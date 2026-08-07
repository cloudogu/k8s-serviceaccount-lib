# ServiceAccountProducer Custom Resource

Eine ServiceAccountProducer ist eine Kubernetes-Custom-Resource, die deklariert, **wie** Service-Accounts für einen bestimmten Producer erstellt werden. Sie ist das Gegenstück zur [ServiceAccountRequest](serviceaccountrequest_cr_de.md). Ein Request benennt einen Producer, worauf der [Service-Account-Operator](https://github.com/cloudogu/service-account-operator) die passende ServiceAccountProducer-CR nutzt, um den Account zu erstellen und das Ergebnis in ein Secret zu schreiben.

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

Ein Producer bietet zwei Erstellungsstrategien an: einen **HTTP**-Endpunkt (`spec.http`) und/oder einen Pod-**Exec**-Aufruf (`spec.exec`). Mindestens eine der beiden muss definiert sein. Jede Strategie deklariert die Parameter (`params.attributes`), die ein Request übergeben darf sowie die Werte (`return`), die in das Secret des Consumers geschrieben werden.

Die Resource ist namespaced. 

## Producer-Name (`spec.producer`)

- `producer`: Name des Service-Account erzeugenden Dogus oder der Komponente. Eine [ServiceAccountRequest](serviceaccountrequest_cr_de.md) verweist über ihr eigenes Feld `spec.producer` auf diesen Wert. Dieses Feld ist **unveränderlich** und kann nach dem Erstellen der Resource nicht mehr geändert werden.

## HTTP-Strategie (`spec.http`)

Erstellt Service-Accounts durch den Aufruf eines HTTP-Endpunkts. Der Endpunkt muss die Verben `PUT`, `POST` und `DELETE` implementieren, um Service-Accounts zu aktualisieren, zu erstellen und zu löschen.

- `endpoint`: URL, die zum Erstellen von Service-Accounts verwendet wird (z. B. `http://nexus:8081/api/cloudogu/service-account`)
- `authSecret`: Referenz auf das Secret mit den Zugangsdaten für die Authentifizierung gegenüber dem Endpunkt
  - `authSecret.name`: Name des Secrets
  - `authSecret.key`: Schlüssel innerhalb des Secrets, der die Zugangsdaten enthält (z. B. `auth`)
- `params` *(optional)*: Definition der Parameter, die der Endpunkt akzeptiert, siehe [Parameter](#parameter-spechttpparams--specexecparams)
- `return`: Definition der Werte, die der Endpunkt zurückgibt, siehe [Rückgabewerte](#rückgabewerte-specreturn)
- `priority` *(optional)*: Priorität zur Auswahl einer Strategie, wenn sowohl `http` als auch `exec` konfiguriert sind

## Exec-Strategie (`spec.exec`)

Erstellt Service-Accounts durch Ausführen eines Kommandos innerhalb eines Pods (über die [Kubernetes-Exec-API](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)). Der Ziel-Pod wird über einen Label-Selector ausgewählt.

- `command`: Kommando, das im ausgewählten Pod ausgeführt wird, um den Service-Account zu erstellen (z. B. `/create-sa.sh`)
- `selector`: [Label-Selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors), mit dem der Pod ausgewählt wird, in dem das Kommando ausgeführt wird. Unterstützt `matchLabels` und `matchExpressions`.
- `params` *(optional)*: Definition der Parameter, die das Kommando akzeptiert, siehe [Parameter](#parameter-spechttpparams--specexecparams)
- `return`: Definition der Werte, die das Kommando zurückgibt, siehe [Rückgabewerte](#rückgabewerte-specreturn)
- `priority` *(optional)*: Priorität zur Auswahl einer Strategie, wenn sowohl `http` als auch `exec` konfiguriert sind

## Parameter (`spec.http.params` / `spec.exec.params`)

`params` können sowohl in der HTTP-Strategie(`spec.http.params`) als auch in der Exec-Strategie(`spec.exec.params`) definiert werden und beschreiben, welche Parameter eine [ServiceAccountRequest](serviceaccountrequest_cr_de.md) über ihr Feld `spec.params` an den Producer übergeben darf.

- `attributes`: Map der Attribute, die zum Erstellen des Service-Accounts verwendet werden können. Der Map-Schlüssel ist der Attributname; jeder Wert beschreibt das Attribut:
  - `description`: Beschreibung des Attributs
  - `type`: Typ des Attributs: `string`, `boolean` oder `integer` (Standard `string`)
  - `enum` *(optional)*: Erlaubte Werte, wenn `type` gleich `string` ist
  - `order` *(optional)*: Reihenfolge, in der das Attribut dargestellt werden soll
- `required` *(optional)*: Liste der Attributnamen, die von der Request übergeben werden müssen

## Rückgabewerte (`spec.return`)

`return` beschreibt die Struktur der Zugangsdaten, die der Producer nach dem Erstellen zurückgibt. Jeder zurückgegebene Wert wird als Schlüssel in das Secret des Consumers geschrieben.

- Der Map-Schlüssel ist der Name des Rückgabewerts (und der Schlüssel, unter dem er im Secret gespeichert wird).
- `description`: Beschreibung des Rückgabewerts.

## Status

Der Status in Form von `conditions` wird vom Operator gepflegt und ist schreibgeschützt. Die `conditions` beschreiben den aktuellen Zustand des Producers. Folgende `conditions` existieren mit den jeweiligen `Reason`:

- `Ready`: Gibt an, ob die Ressource erfolgreich bearbeitet wurde, falls nicht könnten folgende `Reason` die Ursache sein:
  - `AuthSecretNotFound`: Das über `spec.http.authSecret` referenzierte Secret existiert nicht 
  - `ConnectionFailed`: Der Endpunkt ist nicht erreichbar (z. B. wegen fehlender Network Policies)
  - `InvalidConfiguration`: Die Konfiguration ist ungültig (z. B. der Label-Selector hat keine Pods gefunden)

## Beispiele

### Minimaler HTTP-Producer

Ein HTTP-Producer, der Accounts durch den Aufruf eines REST-Endpunkts erstellt und einen Benutzernamen sowie ein Passwort in das Secret zurückgibt.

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
        description: Der Benutzername des erstellten Service-Accounts
      password:
        description: Das Passwort des erstellten Service-Accounts
```

### HTTP-Producer mit Parametern

Dieser Producer akzeptiert zwei Parameter. `role` ist über `enum` auf eine feste Menge von Werten beschränkt und in `required` aufgeführt, sodass ihn jede [ServiceAccountRequest](serviceaccountrequest_cr_de.md), die auf diesen Producer zeigt, übergeben muss.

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
          description: Die dem Service-Account zugewiesene Rolle
          type: string
          enum:
            - reader
            - writer
          order: 1
        readonly:
          description: Ob der Account nur Lesezugriff hat
          type: boolean
          order: 2
      required:
        - role
    return:
      username:
        description: Der Benutzername des erstellten Service-Accounts
      password:
        description: Das Passwort des erstellten Service-Accounts
```

### Exec-Producer

Dieser Producer erstellt Accounts durch Ausführen eines Skripts innerhalb des im Label-Selector ausgewählten Pods.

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
        description: Der Benutzername des erstellten Datenbank-Accounts
      password:
        description: Das Passwort des erstellten Datenbank-Accounts
      database:
        description: Der Name der erstellten Datenbank
```
