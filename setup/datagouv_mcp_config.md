# Installation datagouv-mcp

## Instance publique (recommandée)

URL : `https://mcp.data.gouv.fr/mcp` — gratuite, pas d'auth requise.

## Configuration Claude Code

```shell
claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp
```

## Configuration Claude Desktop

`~/.config/Claude/claude_desktop_config.json` :

```json
{
  "mcpServers": {
    "datagouv": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.data.gouv.fr/mcp"]
    }
  }
}
```

## Self-hosting (Docker)

```shell
git clone https://github.com/datagouv/datagouv-mcp.git
cd datagouv-mcp
docker compose up -d
```

Endpoint local : `http://127.0.0.1:8000/mcp`

## Outils disponibles

| Outil | Usage |
|-------|-------|
| `search_datasets` | Chercher par mots-clés |
| `get_dataset_info` | Métadonnées d'un dataset |
| `list_dataset_resources` | Fichiers dans un dataset |
| `query_resource_data` | Lire les données (CSV/XLSX via Tabular API) |
| `search_dataservices` | APIs tierces cataloguées |
| `get_dataservice_openapi_spec` | Spec OpenAPI d'une API |
| `get_metrics` | Statistiques visites/téléchargements |

## Datasets clés pour les services business

| Dataset | ID / Requête | Usage |
|---------|-------------|-------|
| DVF | `search_datasets("DVF valeurs foncières")` | Prix immobilier |
| SIRENE | `search_datasets("SIRENE etablissements")` | Vérif entreprises |
| BODACC | `search_datasets("BODACC procédures collectives")` | Entreprises en difficulté |
| DECP | `search_datasets("données essentielles commande publique")` | Marchés publics |
| DPE ADEME | `search_datasets("DPE logements")` | Rénovation énergie |
| Qualité eau | `search_datasets("qualite eau potable")` | App eau |
| Sitadel | `search_datasets("sitadel permis construire")` | Lead gen artisans |
| BAAC accidents | `search_datasets("accidents corporels circulation")` | Scoring route |
| RPG | `search_datasets("registre parcellaire graphique")` | Foncier agricole |
| LOVAC | `search_datasets("logements vacants LOVAC")` | Logement vacant |
