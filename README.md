# team-oebs-kafka-manager

Applikasjon for håndtering av Kafka-topics med [kafka-manager](https://github.com/navikt/kafka-manager).

## Lenker til Kafka-manager

- t1: <https://team-oebs-t1-kafka-manager.intern.dev.nav.no>
- q1: <https://team-oebs-q1-kafka-manager.intern.dev.nav.no>
- u1: <https://team-oebs-u1-kafka-manager.intern.dev.nav.no>
- prod: <https://team-oebs-kafka-manager.intern.nav.no>

Hvis du får 404 etter innlogging, slett cookies og prøv igjen.

## Konfigurasjon

Nais-manifestene ligger i `kafka/`:

- [kafka/team-oebs-kafka-manager-t1.yaml](kafka/team-oebs-kafka-manager-t1.yaml)
- [kafka/team-oebs-kafka-manager-q1.yaml](kafka/team-oebs-kafka-manager-q1.yaml)
- [kafka/team-oebs-kafka-manager-u1.yaml](kafka/team-oebs-kafka-manager-u1.yaml)
- [kafka/team-oebs-kafka-manager-prod.yaml](kafka/team-oebs-kafka-manager-prod.yaml)

## Automatiske imageoppdateringer

`kafka/Dockerfile` bruker en numerisk tag fra det offentlige imaget
`ghcr.io/navikt/kafka-manager`. Dependabot sjekker taggen daglig og oppretter PR-er
med nye versjoner. Det eksisterende auto-merge-oppsettet kan merge disse PR-ene.

Ved merge til `main` bygger workflowene et wrapper-image og publiserer det til
teamets GAR. Dockerfile legger ikke til kode eller endrer hvordan appen starter.
Nais-manifestene bruker `{{ image }}`, som deploysteget erstatter med referansen
fra byggsteget. GHCR brukes ikke direkte ved deploy.

Før første deploy må repoet være registrert hos `team-oebs` i Nais Console under
**Repositories**, slik at GitHub Actions får publisere til teamets GAR.
Kontroller også at taggen i Dockerfile finnes og kan hentes uten innlogging.

### Verifisere publisering uten deploy

`.github/workflows/check-image-publish.yaml` bygger for `linux/amd64` og
publiserer et separat testimage med suffikset `registry-check`. Den kjører ved
push til andre brancher enn `main` når testworkflowen, Dockerfile eller
`.dockerignore` endres. Den har ingen deployjobber.

Sjekk at **Check image publishing** er grønn i GitHub Actions før merge.
Fjern testworkflowen og denne seksjonen før merge til `main`.

## Deploy med GitHub Actions

Repoet har to workflows:

- `.github/workflows/deploy-dev.yaml` deployer t1, q1 og u1
- `.github/workflows/deploy-prod.yaml` deployer prod

Workflowene bygger, publiserer og deployer automatisk ved push til `main` når relevante filer endres:

- dev-workflow: `team-oebs-kafka-manager-t1.yaml`, `-q1.yaml`, `-u1.yaml`
- prod-workflow: `team-oebs-kafka-manager-prod.yaml`

Endringer i `kafka/Dockerfile` eller `kafka/.dockerignore` utløser begge
workflowene. Endringer i en deploy-workflow utløser den workflowen.
En merget Dependabot-oppdatering av Dockerfile deployer dermed både dev og prod.
Hvis bygg eller publisering feiler, kjører ikke deployjobbene.

### Trigge manuelt

Du kan trigge workflowene manuelt på to måter:

1. GitHub UI: Actions -> velg workflow -> **Run workflow**.
2. GitHub CLI:
   `gh workflow run deploy-dev.yaml --ref main`
   `gh workflow run deploy-prod.yaml --ref main`

## Deploy med kubectl

Manifestene er maler og kan ikke brukes direkte med `kubectl apply`.
Ved manuell deploy med kubectl må du først erstatte `{{ image }}` i en lokal kopi
med en konkret image-referanse fra et vellykket bygg i GAR.

`kubectl apply -f <lokal-kopi-med-image>`

Sjekk status:

- `kubectl get pods -n team-oebs`
- `kubectl get applications -n team-oebs`
