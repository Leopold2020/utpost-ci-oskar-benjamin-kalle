# CI-pipeline

Pipen definieras i `.github/workflows/ci.yml` och körs automatiskt vid varje pull request samt vid push till `main`.

## Flöde från commit till merge

```mermaid
flowchart LR
  B["branch + commit"] --> PR["pull request"]
  PR --> Q["Kvalitet: lint · format · test"]
  PR --> BU["Bygg"]
  Q --> S{"gröna?"}
  BU --> S
  S -->|ja| M["merge"]
  S -->|nej| F["fixa, pusha igen"]
```

## Körtider

| Steg | Tid |
| --- | --- |
| `npm ci` | 5 s |
| `lint` | 1 s |
| `format:check` | 0 s |
| `test` | 2 s |
| `build` | 1 s |
| **Hela körningen** | **30 s** |

## Ruleset (`main`)

- Pull request med minst **1 godkännande (approval)** krävs innan merge till `main`, och branchen måste vara uppdaterad mot `main`.
- Statuscheckarna **Kvalitet** (`lint`, `format:check`, `test`) och **Bygg** (`build`) måste vara gröna innan merge tillåts.
- Direktpush och force push till `main` är blockerade för alla (tom bypass-lista – reglerna gäller hela teamet).
