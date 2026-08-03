# ServiceAccountRequest Custom Resource

Eine ServiceAccountRequest ist eine Kubernetes-Custom-Resource, die einen Producer auffordert, einen Service-Account für einen Consumer zu erstellen.
Sie ist das Gegenstück zur [ServiceAccountProducer](serviceaccountproducer_cr_de.md): Die Request benennt einen Producer, übergibt optional Parameter, und der [Service-Account-Operator](https://github.com/cloudogu/service-account-operator) ermittelt den passenden Producer, erstellt den Account und schreibt die Zugangsdaten in ein Secret im Namespace der Request.

Der in `spec.producer` angegebene Name muss mit dem Feld `spec.producer` einer existierenden [ServiceAccountProducer](serviceaccountproducer_cr_de.md) übereinstimmen. Über `spec.params` übergebene Parameter werden gegen die vom jeweiligen Producer definierten `params` validiert.

Die Resource ist namespaced. Ihr Kurzname ist `sare`.

## Consumer und Producer (`spec`)

- `consumer` — Name des anfragenden Dogus oder der Komponente. **Unveränderlich** — kann nach dem Erstellen nicht mehr geändert werden.
- `consumerType` — Typ des Anfragenden, eines von `Dogu` oder `Component`. Dieser wird benötigt, damit der Operator den Consumer neu starten kann, sobald ein optionaler Account später verfügbar wird. **Unveränderlich** — kann nach dem Erstellen nicht mehr geändert werden.
- `producer` — Name des Producers, der die Request verarbeiten soll. Muss dem Feld `spec.producer` einer [ServiceAccountProducer](serviceaccountproducer_cr_de.md) entsprechen. **Unveränderlich** — kann nach dem Erstellen nicht mehr geändert werden.

## Parameter (`spec.params`)

- `params` *(optional)* — Map von Parametern, die an den Producer übergeben werden, um zu beeinflussen, wie der Service-Account erstellt wird. Die verfügbaren Parameter werden vom Ziel-Producer über dessen `params.attributes` definiert; Parameter, die der Producer als `required` aufführt, müssen hier übergeben werden. Sowohl Schlüssel als auch Werte sind Zeichenketten.

## Rotation (`spec.rotation`)

- `rotation` *(optional)* — konfiguriert die periodische Neuerstellung des Service-Accounts.
  - `enabled` — ob die Rotation aktiviert ist (Standard `false`)
  - `rotation` — Zeitplan, nach dem der Account neu erstellt wird, angegeben als Cron-Ausdruck (z. B. `0 3 * * *`) oder als vordefiniertes Makro (`@daily`, `@weekly`, `@monthly`, `@hourly`, `@yearly`/`@annually`). Erforderlich, wenn `enabled` gleich `true` ist.

## Ziel-Secret (`spec.secretRef`)

- `secretRef` *(optional)* — Ziel-Secret, in das der erzeugte Service-Account geschrieben wird.
  - `secretRef.name` — Name des Secrets. Wird `secretRef` weggelassen, wird der Account in ein Secret geschrieben, das wie die ServiceAccountRequest-Resource benannt ist. Das tatsächlich verwendete Secret wird in `status.secretRef` gemeldet.

## Optionale Requests (`spec.optional`)

- `optional` *(optional)* — ob die Request optional ist (Standard `false`). Ist der Wert `true` und der benannte Producer noch nicht verfügbar, wird die Request erneut versucht, anstatt fehlzuschlagen, und der Consumer wird (neu) gestartet, sobald der Account erstellt werden kann.

## Status

Das Status-Subresource wird vom Operator gepflegt und ist schreibgeschützt.

- `conditions` — Standard-Kubernetes-Conditions, die den aktuellen Zustand der Request beschreiben. Der relevante Condition-Typ ist:
  - `ServiceAccountReady` — ob der Service-Account erstellt wurde. Reasons:
    - `ServiceAccountCreated` — der Account wurde erfolgreich erstellt
    - `ServiceAccountFailed` — die Erstellung ist während des HTTP-Aufrufs oder Exec fehlgeschlagen
    - `InvalidParameters` — die Spec-Validierung ist fehlgeschlagen (z. B. ein erforderlicher Parameter fehlt)
    - `ProducerNotFound` — der (optionale) Producer ist noch nicht verfügbar
- `secretRef.name` — Name des Secrets, in das der Service-Account tatsächlich geschrieben wurde
- `lastRotation` — Zeitstempel der letzten Rotation

Eine Request können Sie wie folgt inspizieren:

```bash
kubectl get serviceaccountrequests
# oder über den Kurznamen
kubectl get sare
```

## Beispiele

### Minimale Request

Fordert einen Service-Account vom Producer `nexus` für das Dogu `grafana` an. Die Zugangsdaten werden in ein Secret namens `grafana` (der Name der Request) geschrieben.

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

Übergibt Parameter an den Producer. Die Parameternamen und erlaubten Werte werden vom Ziel-Producer über dessen `params.attributes` definiert (siehe [ServiceAccountProducer — HTTP-Producer mit Parametern](serviceaccountproducer_cr_de.md#http-producer-mit-parametern)).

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

### Optionale Request mit eigenem Ziel-Secret

Markiert die Request als optional, sodass sie erneut versucht wird, falls der Producer noch nicht verfügbar ist, und schreibt die Zugangsdaten in ein Secret namens `grafana-nexus-credentials` statt in das Standard-Secret.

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
