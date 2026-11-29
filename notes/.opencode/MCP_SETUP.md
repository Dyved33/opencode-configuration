# Setup server MCP (una volta per PC)

I due server sono già dichiarati in `opencode.json`. Nessuno dei due va avviato manualmente: OpenCode li lancia da solo quando serve.

## 1. Verifica Node.js (richiesto da entrambi, deve essere >= v22)

```bash
node --version   # deve essere v22 o superiore
npm --version
npx --version
```

Se hai una versione inferiore, aggiorna Node.js (es. con `nvm install 22`).

## 2. filesystem — ricerca locale nel vault (sostituisce obsidian-search)

Non richiede installazione globale né avvio manuale. OpenCode lo avvia automaticamente con `npx` al primo utilizzo, puntato alla radice del vault (`.`):

```bash
npx -y @modelcontextprotocol/server-filesystem .
```

Se sposti il vault in un altro percorso, sostituisci `.` con il percorso assoluto del vault.

## 3. fetch — server locale

Richiede installazione globale (permessi di root):

```bash
sudo npm install -g mcp-server-fetch
```

Verifica: `which mcp-server-fetch`

## Verifica finale

Riavvia OpenCode. I due server dovrebbero risultare connessi, senza errori di "command not found" né "connection refused". Non devi avviare nulla a mano.