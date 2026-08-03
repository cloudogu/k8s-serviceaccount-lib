# ServiceAccountProducer Custom Resource

Eine ServiceAccountProducer ist eine Kubernetes-Custom-Resource, die deklariert, **wie** Service-Accounts für einen bestimmten Producer erstellt werden.
Sie ist das Gegenstück zur [ServiceAccountRequest](serviceaccountrequest_cr_de.md): Eine Request benennt einen Producer, und der [Service-Account-Operator](https://github.com/cloudogu/service-account-operator) nutzt die passende ServiceAccountProducer, um den Account tatsächlich zu erstellen und das Ergebnis in ein Secret zu schreiben.

Ein Producer bietet eine oder zwei Erstellungsstrategien an — einen **HTTP**-Endpunkt (`spec.http`) und/oder einen Pod-**Exec**-Aufruf (`spec.exec`). Mindestens eine der beiden muss definiert sein. Jede Strategie deklariert die Parameter (`params.attributes`), die eine Request übergeben darf, sowie die Werte (`return`), die in das Secret des Consumers geschrieben werden.

Die Resource ist namespaced. Ihr Kurzname ist `sapr`.

## Producer-Name (`spec.producer`)

- `producer` — Name des Service-Account-erzeugenden Dogus oder der Komponente. Eine [ServiceAccountRequest](serviceaccountrequest_cr_de.md) verweist über ihr eigenes Feld `spec.producer` auf diesen Wert. Dieses Feld ist **unveränderlich** — es kann nach dem Erstellen der Resource nicht mehr geändert werden.

## HTTP-Strategie (`spec.http`)

Erstellt Service-Accounts durch den Aufruf eines HTTP-Endpunkts. Der Endpunkt muss die Verben `PUT`, `POST` und `DELETE` implementieren, um Service-Accounts zu aktualisieren, zu erstellen und zu löschen.

- `endpoint` — URL, die zum Erstellen von Service-Accounts verwendet wird (z. B. `https://nexus:8081/api/cloudogu/service-account`)
- `authSecret` — Referenz auf das Secret mit den Zugangsdaten für die Authentifizierung gegenüber dem Endpunkt
  - `authSecret.name` — Name des Secrets
  - `authSecret.key` — Schlüssel innerhalb des Secrets, der die Zugangsdaten enthält (z. B. `auth`)
- `params` *(optional)* — Definition der Parameter, die der Endpunkt akzeptiert, siehe [Parameter](#parameter-params-spechttpparams--specexecparams)
- `return` — Definition der Werte, die der Endpunkt zurückgibt, siehe [Rückgabewerte](#rückgabewerte-specreturn)
- `priority` *(optional)* — Priorität zur Auswahl einer Strategie, wenn sowohl `http` als auch `exec` konfiguriert sind

## Exec-Strategie (`spec.exec`)

Erstellt Service-Accounts durch Ausführen eines Kommandos innerhalb eines Pods (über die Kubernetes-Exec-API). Der Ziel-Pod wird über einen Label-Selector ausgewählt.

- `command` — Kommando, das im ausgewählten Pod ausgeführt wird, um den Service-Account zu erstellen (z. B. `/create-sa.sh`)
- `selector` — [Label-Selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors), mit dem der Pod ausgewählt wird, in dem das Kommando ausgeführt wird. Unterstützt `matchLabels` und `matchExpressions`.
- `params` *(optional)* — Definition der Parameter, die das Kommando akzeptiert, siehe [Parameter](#parameter-params-spechttpparams--specexecparams)
- `return` — Definition der Werte, die das Kommando zurückgibt, siehe [Rückgabewerte](#rückgabewerte-specreturn)
- `priority` *(optional)* — Priorität zur Auswahl einer Strategie, wenn sowohl `http` als auch `exec` konfiguriert sind

## Parameter (`params`, `spec.http.params` / `spec.exec.params`)

`params` beschreibt, welche Parameter eine [ServiceAccountRequest](serviceaccountrequest_cr_de.md) über ihr Feld `spec.params` an den Producer übergeben darf.

- `attributes` — Map der Attribute, die zum Erstellen des Service-Accounts verwendet werden können. Der Map-Schlüssel ist der Attributname; jeder Wert beschreibt das Attribut:
  - `description` — menschenlesbare Beschreibung des Attributs
  - `type` — Typ des Attributs, eines von `string`, `boolean` oder `integer` (Standard `string`)
  - `enum` *(optional)* — erlaubte Werte, wenn `type` gleich `string` ist
  - `order` *(optional)* — Reihenfolge, in der das Attribut dargestellt werden soll
- `required` *(optional)* — Liste der Attributnamen, die von der Request übergeben werden müssen

## Rückgabewerte (`spec.return`)

`return` beschreibt die Werte, die der Producer nach dem Erstellen eines Service-Accounts zurückgibt. Jeder zurückgegebene Wert wird als Schlüssel in das Secret des Consumers geschrieben.

- Der Map-Schlüssel ist der Name des Rückgabewerts (und der Schlüssel, unter dem er im Secret gespeichert wird).
- `description` — menschenlesbare Beschreibung des Rückgabewerts.

## Status

Das Status-Subresource wird vom Operator gepflegt und ist schreibgeschützt.

- `conditions` — Standard-Kubernetes-Conditions, die den aktuellen Zustand des Producers beschreiben. Der relevante Condition-Typ ist:
  - `Ready` — ob der Producer nutzbar ist. Mögliche Reasons, wenn er nicht bereit ist:
    - `AuthSecretNotFound` — das über `spec.http.authSecret` referenzierte Secret existiert nicht
    - `ConnectionFailed` — der Endpunkt ist nicht erreichbar (z. B. wegen fehlender Network Policies)
    - `InvalidConfiguration` — die Konfiguration ist ungültig (z. B. der Label-Selector hat keine Pods gefunden)
- `lastExecution` — Zeitstempel der letzten Ausführung des Producers

Einen Producer können Sie wie folgt inspizieren:

```bash
kubectl get serviceaccountproducers
# oder über den Kurznamen
kubectl get sapr
```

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
    endpoint: https://nexus:8081/api/cloudogu/service-account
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

Dieser Producer akzeptiert zwei Parameter. `role` ist über `enum` auf eine feste Menge von Werten beschränkt und in `required` aufgeführt, sodass jede [ServiceAccountRequest](serviceaccountrequest_cr_de.md), die auf diesen Producer zeigt, ihn übergeben muss.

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

Dieser Producer erstellt Accounts durch Ausführen eines Skripts innerhalb des über den Label-Selector ausgewählten Pods.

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
