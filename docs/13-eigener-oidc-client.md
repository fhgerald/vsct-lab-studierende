# 13 Anmeldung in der eigenen App (OIDC-Client)

Wenn sich Personen in **eurer eigenen** Web-App mit ihrem OctoMesh-Benutzer anmelden
sollen (z. B. auf `eg-aa-demo.machasing.com`), braucht die App einen eigenen
**OIDC-Client** in eurem Mandanten. Den legt ihr seit 11.12.2026 **selbst** an.

Für Dienst-zu-Dienst-Aufrufe ohne Person (Token per `client_credentials`) habt ihr
schon den Client `<tenant>-api` von der Betreuung ([Seite 5](05-eigene-zaehler.md)).
Dafür braucht ihr keinen neuen.

## Was ihr braucht

- Eure Gruppe hat im eigenen Mandanten die Rolle **UserManagement**. Habt ihr euch
  vor dem 11.12. angemeldet, **einmal ab- und wieder anmelden**. Erst dann steht die
  Rolle im Token und in Studio erscheint der Bereich **Access**.
- Die Adresse eurer App, z. B. `https://eg-aa-demo.machasing.com`
  (Hostnamen-Schema aus der Onboarding-Doku des Infra-Teams).

## Regeln

- **Client-ID beginnt mit eurem Mandanten**, z. B. `eg-aa-web`.
- **Nur eigene Clients ändern.** Die Clients der Plattform fasst ihr nicht an:
  alles mit `octo-…`, `energy-community-app`, `octo-pipeline-sa-…` und `<tenant>-api`.
  Ändert ihr sie, funktionieren Studio, App oder Pipelines in eurem Mandanten nicht mehr.
- **Benutzer, Gruppen und Rollen nicht ändern.** Die Rolle UserManagement könnte
  das zwar, freigegeben ist sie nur für Clients. Neue Benutzer und andere Rechte
  bekommt ihr weiterhin über die Betreuung.
- **Nur Rollen vergeben, die der Client wirklich braucht.** Rollen, die ihr selbst
  nicht habt, lehnt der Identity-Dienst ab (`role-not-held`).
- **Ein Client-Secret ist wie ein Passwort** ([Seite 2](02-zugang.md)): nur in ein
  Kubernetes-Secret, nie ins Repo, in einen Chat oder ein Ticket.
- Was ihr nicht mehr braucht, löscht ihr wieder.

## 1. Client in Studio anlegen

`https://studio.machasing.com/<tenant>/identity/clients` (Menü **Access › Clients**),
dann einen neuen Client anlegen.

| Feld | Browser-App (SPA: Angular, React, Vue …) | App mit Server (Python, Node, .NET …) |
|---|---|---|
| Client ID | `<tenant>-web` | `<tenant>-portal` |
| Client Name | sprechender Name, erscheint auf der Anmeldeseite | ebenso |
| Client URI | `https://<tenant>-demo.machasing.com/` | ebenso |
| Allowed Grant Types | `authorization_code` | `authorization_code` |
| Require Client Secret | **aus** (öffentlicher Client, PKCE) | **an**, Secret setzen |
| Redirect URIs | `https://<tenant>-demo.machasing.com/callback` | ebenso |
| Post Logout Redirect URIs | `https://<tenant>-demo.machasing.com/` | ebenso |
| CORS Origins | `https://<tenant>-demo.machasing.com` (ohne `/` am Ende) | nur nötig, wenn der Browser selbst Tokens holt |
| Scopes | `openid`, `profile`, `email`, `role`; `octo_api` nur, wenn die App die OctoMesh-API mit dem Token der Person aufruft | ebenso |
| Offline Access | aus | an, wenn ihr Refresh-Tokens braucht |
| Auto-provision in child tenants | **aus** | **aus** |
| Roles | keine (die App handelt mit den Rechten der angemeldeten Person) | keine |

Für die Entwicklung auf dem eigenen Rechner könnt ihr zusätzlich
`http://localhost:4200/callback` (bzw. euren Port) als Redirect-URI eintragen.
Die Adresse muss **zeichengenau** stimmen: Schema, Host, Port und Pfad.

## 2. App konfigurieren

| Einstellung | Wert |
|---|---|
| Authority / Issuer | `https://connect.machasing.com/` |
| Discovery | `https://connect.machasing.com/.well-known/openid-configuration` |
| Client ID | eure Client-ID, z. B. `eg-aa-web` |
| Response Type | `code`, mit PKCE (`S256`) |
| Scope | `openid profile email role` (plus `octo_api`, siehe oben) |
| Redirect URI | genau wie im Client eingetragen |
| **Zusatzparameter** | **`acr_values=tenant:<tenant>`**, z. B. `tenant:eg-aa` |

**Ohne `acr_values` weiß der Identity-Dienst nicht, in welchem Mandanten sich die
Person anmeldet.** Er zeigt dann eine Mandanten-Auswahl, und euer Client ist dort
unbekannt, weil es ihn nur in eurem Mandanten gibt. Deshalb klappt die Anmeldung über
`connect.machasing.com` allein nicht, über `connect.machasing.com/<tenant>` aber
schon. Fast jede OIDC-Bibliothek kann Zusatzparameter mitschicken, z. B.:

```ts
// angular-auth-oidc-client
customParamsAuthRequest: { acr_values: 'tenant:eg-aa' }
```

```python
# Authlib (Flask)
oauth.register("octo", client_id="eg-aa-portal", client_secret=os.environ["OIDC_SECRET"],
               server_metadata_url="https://connect.machasing.com/.well-known/openid-configuration",
               client_kwargs={"scope": "openid profile email role", "code_challenge_method": "S256"},
               authorize_params={"acr_values": "tenant:eg-aa"})
```

Bei einer App mit Server kommt das Secret aus einem Kubernetes-Secret in eurem
Namespace, z. B. als Umgebungsvariable `OIDC_SECRET`.

## 3. Testen

1. Die App aufrufen und **Anmelden** klicken. Es erscheint die Anmeldeseite **eures
   Mandanten** (`connect.machasing.com/<tenant>/login…`).
2. Mit eurem FH-Kürzel anmelden. Danach landet ihr auf der Redirect-URI.
3. Wer die Person ist (`sub`, `name`) und welche Rollen sie hat (`role`, mit dem
   Scope `role`), steht im ID-Token bzw. kommt vom Userinfo-Endpunkt
   (`https://connect.machasing.com/connect/userinfo`). Daran entscheidet eure App,
   was die Person darf.

## Häufige Fehler

| Meldung | Ursache | Lösung |
|---|---|---|
| Mandanten-Auswahl statt Anmeldeseite | `acr_values` fehlt | `acr_values=tenant:<tenant>` mitschicken |
| `The specified 'client_id' is invalid` | Client in einem anderen Mandanten gesucht, oder Tippfehler | `acr_values` prüfen, Client-ID in Studio vergleichen |
| `The specified 'redirect_uri' is not valid for this client application` | Redirect-URI weicht ab (Port, `/` am Ende, `http`/`https`) | zeichengenau im Client eintragen |
| Bereich **Access** fehlt in Studio, `403` beim Speichern | altes Token ohne UserManagement | ab- und wieder anmelden |
| `You cannot grant built-in roles you do not hold yourself` (`role-not-held`) | Rolle vergeben, die ihr selbst nicht habt | nur eigene Rollen, sonst Betreuung fragen |
| CORS-Fehler im Browser beim Token-Abruf | CORS-Origin fehlt oder hat `/` am Ende | `https://<host>` ohne Pfad eintragen |

Kommt ihr nicht weiter: [Seite 11](11-fallen-und-hilfe.md) oder die Betreuung.
