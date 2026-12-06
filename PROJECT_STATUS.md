# Bingo Matemàtic AI - Estat i Documentació

## 1. Descripció i Especificacions del Projecte
- **Objectiu principal**: Joc educatiu de bingo matemàtic interactiu que combina operacions aritmètiques clàssiques (`+`, `-`, `×`, `÷`) amb problemes verbals generats per IA (Gemini) i un sistema de recompenses visuals per a l'alumnat.
- **Públic destinatari / Usuaris**: Alumnat i docents de matemàtiques (entorn escolar).
- **Stack tecnològic**:
  - React `^19.2.3` + ReactDOM `^19.2.3` + TypeScript `~5.8.2`
  - Vite `^6.2.0` (`@vitejs/plugin-react` `^5.0.0`)
  - `@google/genai` `^1.33.0` (integració amb Gemini AI)
  - Tailwind CSS (via CDN), Font Awesome `6.4.0`, Google Fonts (`Comic Neue`), `canvas-confetti` `1.6.0` i `@babel/standalone` (transpilació al navegador a `index.html`)
  - Web Audio API (`services/audioEngine.ts`) per a efectes sonors sintetitzats
- **Arquitectura i fitxers clau**:
  - `index.html`: Estructura HTML base, càrrega de CDNs (Tailwind, Font Awesome, Babel, `canvas-confetti`) i estils/animacions CSS.
  - `index.tsx`: Punt d'entrada de l'aplicació React (inclou també codi/muntatge principal).
  - `App.tsx`: Component arrel amb la gestió d'estat del joc (`setup`, `playing`, `win`), generació de nivells, control d'intents (`MAX_ATTEMPTS = 3`), tema (`light`/`dark`/`auto`), música de fons i crides a IA.
  - `types.ts`: Definició de tipus TypeScript (`Language`, `Difficulty`, `Operation`, `GameMode`, `BingoCell`, `Question`, `UserData`, `AttemptRecord`, `Translations`).
  - `constants.ts`: Diccionari de traduccions multiidioma (`ca`, `es`, `en`, `gl`, `eu`) i llista d'emojis de recompensa (`REWARD_EMOJIS`).
  - `components/SetupScreen.tsx`: Pantalla de configuració inicial (nom, dificultat, operacions i mode de joc).
  - `components/GameScreen.tsx`: Tauler de joc de bingo, pregunta activa, puntuació, intents i col·lecció.
  - `components/WinScreen.tsx`: Pantalla final de victòria amb confeti, resum de recompenses, descàrrega i reinici.
  - `services/geminiService.ts`: Integració amb `@google/genai` per generar problemes verbals i motor de plantilles *offline* de reserva (`TEMPLATES` en 5 idiomes).
  - `services/audioEngine.ts`: Generador d'efectes sonors (`correct`, `pop`, `wrong`, `fail`, `win`) amb Web Audio API.
  - `vite.config.ts`: Configuració de Vite amb exposició de `GEMINI_API_KEY` i servidor al port `3000`.
  - `LICENSE.txt`: Llicència GNU Affero General Public License v3 (AGPL v3).

## 2. Estat Actual i Punt de Control (Darrera sessió: 2025-12-16)
- **Estat general**: Funcional (aplicació web completa amb mode clàssic, mode IA amb *fallback offline*, multiidioma i llicència aplicada).
- **Funcionalitats completades**:
  - [x] Inicialització de l'aplicació React + TypeScript + Vite (`e21e744`).
  - [x] Mode de joc clàssic i mode IA (`ai_story`) amb motor de plantilles *offline* de reserva en `ca`, `es`, `en`, `gl` i `eu` (`8e1e4ae`, `74b78a5`).
  - [x] Integració de Babel per a transpilació al navegador a `index.html` (`ce38e7a`).
  - [x] Efectes sonors sintetitzats (`services/audioEngine.ts`), música de fons, selector de tema (`light`/`dark`/`auto`) i animació de confeti a la pantalla de victòria (`components/WinScreen.tsx`).
  - [x] Incorporació de la llicència GNU AGPL v3 (`LICENSE.txt` i capçalera a `index.html`) (`7172a0b`).
- **Punt exacte on ens hem quedat**:
  - El darrer commit registrat al repositori és `7172a0b` (2025-12-16, `feat: Add GNU AGPL v3 license`), sense canvis pendents al *working tree* (`git status` net). L'aplicació es troba operativa en local configurant `GEMINI_API_KEY` a `.env.local` i executant `npm run dev`.
- **Decisions tècniques i incidències conegudes**:
  - `services/geminiService.ts` utilitza un sistema de plantilles *offline* (`getOfflineProblem`) com a *fallback* quan no hi ha una `API_KEY` vàlida configurada.
  - `index.html` carrega Tailwind CSS i `@babel/standalone` via CDN, mentre que `package.json` defineix el flux de construcció estàndard amb Vite (`npm run dev` / `npm run build`).
  - No hi ha suite de proves automatitzades configurada a `package.json`.

## 3. Full de Ruta d'Implementació (Roadmap / Propers Passos)
- **Tasques immediates per a la següent sessió**:
  - [ ] Verificar el funcionament complet executant `npm install` i `npm run build` / `npm run dev` amb una clau `GEMINI_API_KEY` a `.env.local`.
  - [ ] Revisar la coherència entre `index.tsx` i `App.tsx` (atès que `index.tsx` té una mida elevada respecte a `App.tsx`) per evitar codi duplicat o mort.
  - [ ] Actualitzar `README.md` amb instruccions específiques del projecte en català (funcionalitats, modes de joc i llicència AGPL v3).
- **Millores futures i backlog**:
  - [ ] Afegir proves unitàries per a la generació de nivells (`generateLevel`) i el motor *offline* (`getOfflineProblem`).
  - [ ] Substituir la càrrega de Tailwind per CDN per una configuració integrada en temps de compilació si es vol optimitzar per a producció.
  - [ ] Valorar la persistència local de puntuacions o historial de partides (`localStorage`).
