# Termes

- **Agent** : Boucle de réflexion via modèle, appel d'outils et vérification.
- **Tool** : Fonction qui réalise une tâche **technique** spécifique (comme une API via MCP)
- **MCP** (Model Context Protocol) : protocole client-serveur basé sur JSON-RPC 2.0 pour appeler des fonctions (*tools*)
- **Skill** : Savoir utiliser les *Tools* pour réaliser une tâche plus complexe : “composable resources for Claude, transforming general-purpose agents into specialized agents.”
- **System prompt**

# Commandes

Ajouter le skill `redmine-cli` via npm :

```bash
npx skills add aarondpn/redmine-cli
```

# Liens

- https://awesome-copilot.github.com/
- https://www.skills.sh/
- https://agentskills.io/home

## Vidéos

- [Spécialisez vos Agents avec les Skills](https://www.youtube.com/watch?v=MJopGwDS4d8)

# MCP

Inspecter un serveur MCP : 

```shell
npx @modelcontextprotocol/inspector npx tsx src/index.ts
```

Envoie de message de log : 

```typescript
const server = new McpServer(
        {
            name: "mcp-server",
            version: "0.1.0",
        }, {
            capabilities: {
                logging: {}
            }
        });
await server.server.sendLoggingMessage({
            level: "debug",       // debug | info | notice | warning | error | critical | alert | emergency
            logger: "mcp-server",
            data: { message: "Résolution de catégorie"},
        });
```

Sinon, log sur stderr (pour serveur "stdio") : https://ts.sdk.modelcontextprotocol.io/v2/servers/logging-progress-cancellation
