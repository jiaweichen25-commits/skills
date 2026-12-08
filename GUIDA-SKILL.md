# Guida skill installate

Tutte partono **solo quando le chiami tu**, Ponytail compreso (modalità spenta di default).
Blocchi in `~/.claude/settings.json`: `permissions.deny` (plugin) e `skillOverrides` (skill singole). Regole in `~/.claude/CLAUDE.md`.

**Proposte, mai attivazioni automatiche** (regola in CLAUDE.md, vale per ogni skill, anche superpowers e Anthropic): se una skill servirebbe, Claude chiede "Vuoi usare /X?" e aspetta. Eccezione: le skill richiamate da una che hai chiamato tu (es. `grill-me` → `grilling`). Per superpowers e Anthropic è una regola, non un blocco tecnico.

**Vedere tutte le skill:** `/` nel box messaggi · `claude plugin list` · `npx skills ls -g` · questa guida.

## Riepilogo

| Skill | Comando | A cosa serve | Aggiornamento |
|---|---|---|---|
| Hallmark | `/hallmark <prompt>` · `redesign <path>` · `audit <path>` | pagine web **nuove** che non sembrano fatte dall'AI | auto (plugin) |
| Impeccable | `/impeccable <comando> [target]` | **rifinire / valutare** UI esistenti, anche app native | auto (plugin) |
| Ponytail | `/ponytail lite\|full\|ultra\|off` | modalità "senior dev pigro": modifica più piccola che risolve | auto (plugin) |
| ponytail-review | `/ponytail-review` | review di una modifica | auto (plugin) |
| ponytail-audit | `/ponytail-audit` | audit di tutto il repo, non modifica nulla | auto (plugin) |
| ponytail-debt | `/ponytail-debt` | elenco dei commenti `shortcut:` lasciati | auto (plugin) |
| ponytail-gain / -help | `/ponytail-gain` · `/ponytail-help` | risparmi misurati · guida rapida | auto (plugin) |
| grill-me / grilling | `/grill-me <piano>` o scrivi "grill" | interrogatorio spietato su un piano o una decisione | `npx skills update -g` |
| wizard | `/wizard` | genera uno script bash che ti guida nei passi manuali (credenziali, dashboard, segreti CI) | `npx skills update -g` |
| codebase-design | `/codebase-design` | vocabolario per progettare moduli "profondi", interfacce, seam | `npx skills update -g` |
| security-audit | `/security-audit` | audit di sicurezza (Cloudflare): domande/review mirate, o audit completo in 6 fasi con report | `npx skills update -g` |
| anatomy | `/anatomy <idea>` | figure SVG isometriche interattive che spiegano un concetto come una macchina reale | `npx skills update -g` |
| fastapi-patterns | `/fastapi-patterns` | FastAPI: struttura, Pydantic v2, dependency injection, auth, transazioni (ECC) | `npx skills update -g` |
| postgres-patterns | `/postgres-patterns` | PostgreSQL: schema, indici, query, sicurezza (ECC) | `npx skills update -g` |
| database-migrations | `/database-migrations` | migrazioni DB sicure e reversibili (ECC) | `npx skills update -g` |
| docker-patterns | `/docker-patterns` | Docker e Compose: reti, volumi, sicurezza container (ECC) | `npx skills update -g` |
| api-design | `/api-design` | REST: risorse, status code, paginazione, errori, versioning (ECC) | `npx skills update -g` |
| neon | `/neon` | panoramica Neon (Postgres cloud gratis, Auth, Storage, Functions), setup CLI | `npx skills update -g` |
| neon-postgres | `/neon-postgres` | Neon: connessioni, branching, migrazioni, limiti piano gratis, scale-to-zero | `npx skills update -g` |
| tailscale | `/tailscale` | VPN mesh: installazione, exit node, accessi (grants), Docker, Serve/Funnel | `npx skills update -g` |
| mongodb-schema-design | `/mongodb-schema-design` | MongoDB: modellazione, embed vs reference, migrazione da SQL | `npx skills update -g` |
| mongodb-connection | `/mongodb-connection` | MongoDB: pool di connessioni, timeout, driver | `npx skills update -g` |
| mysql | `/mysql` | MySQL/InnoDB: schema, indici, lock, operazioni (PlanetScale) | `npx skills update -g` |
| vercel-react-best-practices | `/vercel-react-best-practices` | React/Next: prestazioni (Vercel) | `npx skills update -g` |
| vue-best-practices | `/vue-best-practices` | Vue 3: Composition API, `<script setup>`, TS, Pinia, Router | `npx skills update -g` |
| pwa-development | `/pwa-development` | PWA: manifest, service worker, cache, Workbox, offline | `npx skills update -g` |
| htmx | `/htmx` | HTMX: interattività con attributi HTML (con Jinja2 + FastAPI) | `npx skills update -g` |
| deploy-to-vercel | `/deploy-to-vercel` | deploy su Vercel: git push, CLI, anteprima | `npx skills update -g` |
| sqlite-best-practices | `/sqlite-best-practices` | SQLite: configurazione (WAL…), schema, query, prestazioni | `npx skills update -g` |
| dotnet-webapi | `/dotnet-webapi` | ASP.NET Core Web API: endpoint, OpenAPI, errori (ufficiale .NET) | `npx skills update -g` |
| dotnet-patterns | `/dotnet-patterns` | C# idiomatico: DI, async, EF Core, Minimal API (ECC) | `npx skills update -g` |
| springboot-patterns | `/springboot-patterns` | Spring Boot: REST, service, DTO, eccezioni, cache (ECC) | `npx skills update -g` |
| jpa-patterns | `/jpa-patterns` | JPA/Hibernate: entità, N+1, transazioni, paginazione (ECC) | `npx skills update -g` |
| typescript-patterns | `/typescript-patterns` | TypeScript stretto: tipi, narrowing, async, errori (ECC) | `npx skills update -g` |
| backend-patterns | `/backend-patterns` | backend Node/Express/Next: API, DB, cache, auth, code di lavoro (ECC) | `npx skills update -g` |
| csharp-testing | `/csharp-testing` | test C#: xUnit, FluentAssertions, NSubstitute, test di integrazione ASP.NET (ECC) | `npx skills update -g` |
| java-coding-standards | `/java-coding-standards` | stile Java: nomi, immutabilità, Optional, stream, eccezioni (ECC) | `npx skills update -g` |
| typescript-advanced-types | `/typescript-advanced-types` | tipi TS avanzati: generics, conditional, mapped, template literal | `npx skills update -g` |
| diretto | `/diretto` | risposte brevi e strutturate, task uno alla volta, studio a livelli | manuale (questo repo) |

## Dettagli

### Hallmark (nutlope/hallmark)
- 16 regole fisse anti-"look da AI": colori/font solo via token, niente gradienti viola-blu, niente card in card, niente emoji-icone, mai numeri o testimonial inventati, ~80 parole per schermata.
- Flusso: legge il progetto → 1 domanda (materiale, pubblico, azione, tono) → pesca un tema → costruisce → lint.
- Crea `.hallmark/`, `tokens.css`, `base.css`. Serve Node. ~5x token di una build normale.
- `TOGETHER_API_KEY` impostata → genera immagini via Together AI; senza, nessuna chiamata esterna.

### Impeccable (pbakaus/impeccable)
- Modalità: Persuade (landing) · Operate (app) · Read (docs) · Experience (portfolio).
- Comandi: `shape` `init` `document` `extract` · `critique` `audit` · `polish` `bolder` `quieter` `distill` `harden` `onboard` · `animate` `colorize` `typeset` `layout` `delight` `overdrive` · `clarify` `adapt` `optimize` · `live` `generate`.
- Usa `PRODUCT.md` e `DESIGN.md`. Hook rilevatore spento ovunque (`IMPECCABLE_HOOK_DISABLED=1`); per riaccenderlo togli la variabile.

### Ponytail (DietrichGebert/ponytail)
- **Modalità spenta di default** (`PONYTAIL_DEFAULT_MODE=off` in `settings.json` → `env`). Accendere nella sessione: `/ponytail` (o `lite`/`ultra`): carica regole + mappa del codebase. Spegnere: `/ponytail off` o "stop ponytail". Per riaverla sempre attiva: togli la variabile.
- Quando è accesa valgono le regole in CLAUDE.md: minimo se basta chiaramente, nel dubbio chiede.
- Livelli: lite (propone l'opzione minima, scegli tu) · full (applica il minimo) · ultra (mette in discussione la richiesta).
- Barra sopra il prompt nascosta (`~/.claude/.ponytail-band` = off); riattivare: `/ponytail band on`.
- Registro CSV locale attivo in `~/.config/ponytail/band/`; webhook spento.

### Matt Pocock (mattpocock/skills) — installate solo 4 su 27
- `grill-me` rimanda a `grilling`: per questo `grilling` non è bloccata, ma parte solo se scrivi "grill".
- `wizard`: legge setup e workflow per capire i passi; **non legge `.env`** (regola in CLAUDE.md). Lo script lo lanci tu.
- `codebase-design`: file extra `DEEPENING.md`, `DESIGN-IT-TWICE.md`.
- Le altre 23 (tdd, code-review, to-spec, to-tickets, handoff…) non installate: coperte da superpowers o servono solo con GitHub Issues.

### security-audit (cloudflare/security-audit-skill)
- **Guidance** (predefinito): domande e review mirate, nessun file scritto. **Full audit** solo se chiedi "audit completo / pen test / report".
- Full audit: ricognizione → caccia con sottoagenti → verifica di ogni candidato → `findings.json` + validatori Node → seconda verifica → `REPORT.md`.
- Output fuori dal progetto: `~/security-audit-skill/<repo>/run-N/`. Non modifica il codice, descrive le correzioni.
- Esegue codice solo in sandbox (niente rete); su Windows di solito solo analisi statica → casi `needs_validation`. Mai test su sistemi live.
- Profili `quick` · `standard` · `deep`, o limitato a cartelle/diff. ⚠️ Costoso: su progetti piccoli usa `quick` + budget di sottoagenti.
- Snyk MEDIO (W011): legge codice e documenti del progetto analizzato, che potrebbero contenere testo malevolo. Rischio intrinseco di ogni audit.

### anatomy (wheresryan22/anatomy)
- Concetto → oggetto fisico (es. cache → serratura a cilindro). Output: HTML/SVG standalone o componenti React/Next. Extra: WebGL, 3D (beta), PDF A4.
- Taglie: Figure 40–80 parti (<1h) · Hero 80–150 (2–4h) · Epic 6h+ (solo col tuo ok). ⚠️ Costosa: sempre molto dettagliata, verifiche via Chrome headless.
- Requisiti: Node 20.10+, Chrome/Chromium. Copia ~27 MB in `~/.claude/skills/anatomy/` (esempi inclusi).
- Gallery: pubblica su GitHub (`anatomy-community`) **solo se lo chiedi**, prima dry-run e poi il tuo sì. Invia username, titolo, prompt, modello, minuti e token della sessione (`session.mjs` legge solo il log della sessione corrente, in locale, e ne ricava 2 numeri).
- Agent Trust Hub MEDIO: legge il log sessione (vedi sopra), lancia Chrome/git/gh, esegue JS in Chrome headless per i controlli, push su repo pubblico (solo pubblicazione).

### Stack (Neon, Tailscale, MongoDB, MySQL, React, Vue, PWA, HTMX, Vercel)
- Ufficiali: neon, neon-postgres (Neon) · tailscale · mongodb-* (MongoDB) · mysql (PlanetScale) · vercel-react-best-practices, deploy-to-vercel (Vercel). Community: vue-best-practices (vuejs-ai, **non** il team Vue), pwa-development, htmx.
- Escluse: mongodb-query-optimizer (richiede MongoDB MCP), sqlite (pensata per Tauri, impone TDD), vercel-cli-with-tokens (legge token da `.env`). Jinja2: nessuna skill valida, basta fastapi-patterns + htmx.
- Avvisi Snyk verificati:
  - **neon / neon-postgres (ALTO):** stringhe di connessione nel contesto, scrittura di `DATABASE_URL` in `.env`, comandi distruttivi (`neon claim delete`, `neon branches reset`, `computes delete`). → regole in CLAUDE.md: mai stampare segreti, conferma prima di cancellare/resettare.
  - **tailscale (MEDIO):** legge la documentazione online; installazione con `curl … | sh` e `sudo`. → conferma prima di installare.
  - **deploy-to-vercel (MEDIO):** Snyk cita script `deploy.sh` verso server esterni, ma la versione installata contiene **solo SKILL.md** (analisi vecchia). Da sola fa link e deploy `--temporary` senza chiedere → conferma obbligatoria in CLAUDE.md; `--prod` solo su richiesta esplicita.
  - **mongodb-schema-design (MEDIO):** può leggere i log delle query lente di Atlas, solo se scegli quella fonte.
  - **mysql:** pubblicizza l'hosting PlanetScale; scarica i riferimenti da GitHub mentre lavora.

### Stack backend (SQLite, C#/.NET, Java Spring Boot, TypeScript/Node)
- Tutte solo testo, nessuno script. dotnet-webapi è ufficiale del team .NET; sqlite-best-practices è community (erayack); le altre 5 sono ECC.
- Facoltative installate anche loro: `csharp-testing`, `java-coding-standards` (ECC), `typescript-advanced-types` (wshobson, community). Solo testo, nessuno script. Escluse: `nodejs-core` (serve per contribuire a Node.js stesso), `sqlite-expert`, `java-springboot`, `nodejs-backend-patterns`, `dotnet-best-practices` (troppo brevi o solo indici).

## Conflitti noti

| Tra | Su cosa | Chi vince (regola CLAUDE.md) |
|---|---|---|
| Hallmark ↔ Impeccable | animazioni, immagini stock/illustrazioni, contenuti mancanti, domande iniziali | mai insieme nello stesso compito |
| Ponytail ↔ Hallmark/Impeccable | minimo vs ricchezza del design | la skill chiamata; nel dubbio chiede |
| Ponytail ↔ superpowers TDD | test sulle modifiche banali | superpowers se richiede TDD; nel dubbio chiede |
| Ponytail ↔ codebase-design | niente astrazioni vs moduli progettati | nel dubbio chiede |
| Ponytail ↔ diretto | 1–2 righe finali di rischi vs niente riassunti | lieve: sono avvisi, non riassunti |
| wizard ↔ sicurezza | lettura `.env` | vietata in CLAUDE.md |
| security-audit ↔ `/security-review` (Claude Code) · `/ponytail-audit` | sicurezza | lieve: security-review = modifiche in sospeso; ponytail-audit = qualità generale; security-audit = intero repo, specialistico |

| anatomy ↔ Hallmark | Hallmark vieta illustrazioni disegnate nelle pagine | mai una figura Anatomy dentro una pagina Hallmark senza chiedere |
| anatomy ↔ Ponytail (se acceso) | dettaglio massimo vs minimo | nel dubbio chiede |
| neon-postgres ↔ postgres-patterns | Postgres | lieve: una è specifica di Neon, l'altra generale |
| csharp-testing ↔ superpowers TDD · Ponytail | regole sui test | csharp-testing dice *come* scrivere test xUnit, non *quando*: decide superpowers; nel dubbio chiede |
| backend-patterns ↔ api-design · fastapi-patterns | API e backend | lieve: stessi concetti, linguaggi diversi (Node vs Python) |
| vue-best-practices ↔ vercel-react-best-practices | framework frontend | mai insieme: un progetto usa uno solo dei due |
| deploy-to-vercel / neon / tailscale ↔ regole | azioni autonome nel cloud o sul sistema | CLAUDE.md: conferma sempre |

ECC (affaan-m/ECC): non installato come plugin (328 skill, hook, sovrapposizioni). Prese solo 5 skill "pattern" per lo stack FastAPI + PostgreSQL + Docker; tutte valutate a rischio basso. Da evitare: `python-testing` (3ª regola sui test), `prompt-caching-strategy` e `cost-aware-llm-pipeline` (coperte da `claude-api`).
