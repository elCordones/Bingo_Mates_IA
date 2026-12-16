<div align="center">
  <img src="favicon.svg" alt="Logo Bingo Matemàtic AI" width="96" height="96">

  <h1>Bingo Matemàtic AI</h1>

  <p>
    <strong>Joc educatiu interactiu de bingo matemàtic multilingüe amb operacions aritmètiques, problemes contextualitzats amb IA (i motor offline) i sistema de recompenses visuals.</strong>
  </p>

  <p>
    <a href="https://elcordones.github.io/Bingo_Mates_IA/"><img src="https://img.shields.io/badge/Demo-GitHub%20Pages-6366f1?style=flat-square&logo=githubpages&logoColor=white" alt="Demo GitHub Pages"></a>
    <img src="https://img.shields.io/badge/Idiomes-CA%20%C2%B7%20ES%20%C2%B7%20GL%20%C2%B7%20EU%20%C2%B7%20EN-0ea5e9?style=flat-square" alt="5 idiomes">
    <img src="https://img.shields.io/badge/IA%20%2B%20Offline-Gemini%20%2F%20Plantilles-10b981?style=flat-square" alt="Gemini i Mode Offline">
    <a href="LICENSE"><img src="https://img.shields.io/badge/Codi-AGPL%20v3-f97316?style=flat-square&logo=gnu&logoColor=white" alt="Llicència codi AGPL v3"></a>
    <a href="https://creativecommons.org/licenses/by-sa/4.0/"><img src="https://img.shields.io/badge/Continguts-CC%20BY--SA%204.0-64748b?style=flat-square&logo=creativecommons&logoColor=white" alt="CC BY-SA 4.0"></a>
  </p>

  <p>
    <a href="https://elcordones.github.io/Bingo_Mates_IA/"><strong>🌐 Obrir l'Aplicació en directe</strong></a>
    &nbsp;·&nbsp;
    <a href="#-guia-ràpida-dús"><strong>🚀 Guia d'ús</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/elCordones/Bingo_Mates_IA/issues"><strong>🐛 Informar d'un error o millora</strong></a>
  </p>
</div>

---

## 📸 Vista prèvia de l'aplicació

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/home-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/home-light.png">
    <img src="docs/screenshots/home-light.png" alt="Pantalla de configuració de Bingo Matemàtic AI amb selector de dificultat, operacions i modalitat" width="100%">
  </picture>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/game-board-light.png" alt="Tauler actiu de Bingo Matemàtic en tema clar amb repte i recompenses" width="100%">
      <br>
      <sub><b>Tauler de joc interactiu (tema clar) · Operacions i problemes contextualitzats</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/game-board-dark.png" alt="Tauler actiu de Bingo Matemàtic en tema fosc" width="100%">
      <br>
      <sub><b>Mode Fosc adaptat, intents controlats i col·lecció de premis visuals</b></sub>
    </td>
  </tr>
</table>

---

## 🎯 Què és i a qui s'adreça?

**Bingo Matemàtic AI** transforma la pràctica de les operacions bàsiques (`+`, `−`, `×`, `÷`) en una experiència gamificada de bingo per a l'aula. Combina el càlcul directe amb un **mode de problemes verbals** generats dinàmicament amb **Google Gemini** i recolzats per un **motor de plantilles *offline* integrat** que garanteix el funcionament immediat fins i tot sense clau d'API.

* **Destinataris:** Alumnat i professorat d'Educació Primària (racons de matemàtiques, càlcul mental, pràctica autònoma a tauletes o dinamització en PDI).
* **Privacitat (RGPD):** Sense comptes d'usuari ni emmagatzematge extern. En mode estàndard/offline funciona 100 % al navegador del dispositiu.

---

## ✨ Funcionalitats principals

* **Dues modalitats de repte:** **Mode Clàssic** (operacions aritmètiques directes) i **Mode Històries / Problemes IA** (enunciats contextualitzats via Gemini AI amb *fallback* automàtic de plantilles *offline* en els 5 idiomes).
* **Configuració a mida:** Selecció de dificultat progressiva, operacions actives (`+`, `−`, `×`, `÷`) i control d'intents per pregunta (`MAX_ATTEMPTS = 3`).
* **Multiidioma en 5 llengües:** Interfície i banc de problemes disponibles en **Català (`ca`)**, **Castellà (`es`)**, **Gallec (`gl`)**, **Euskera (`eu`)** i **Anglès (`en`)**.
* **Gamificació i reforç positiu:** Col·lecció de recompenses visuals, efectes sonors sintetitzats amb *Web Audio API*, música de fons commutable i pantalla final de victòria amb confeti i resum descarregable.
* **Mode Clar / Fosc / Automàtic 🌓** i execució immediata a GitHub Pages sense instal·lació.

---

## 🚀 Guia ràpida d'ús

### Opció 1: Directament en línia (GitHub Pages)
1. Obre **[https://elcordones.github.io/Bingo_Mates_IA/](https://elcordones.github.io/Bingo_Mates_IA/)** des de qualsevol navegador.
2. Introdueix un nom o àlies, tria les operacions i el nivell, i prem **Començar** (sense necessitat d'API key, gràcies al motor *offline* integrat).

### Opció 2: Execució en local amb Vite (i clau Gemini opcional)
1. Clona el repositori i instal·la dependències:
   ```bash
   git clone https://github.com/elCordones/Bingo_Mates_IA.git
   cd Bingo_Mates_IA
   npm install
   ```
2. *(Opcional per a problemes generats per IA)* Crea un fitxer `.env.local` amb la teva clau:
   ```env
   GEMINI_API_KEY=la_teva_clau_aqui
   ```
3. Inicia l'entorn local:
   ```bash
   npm run dev
   ```

---

<details>
<summary><strong>🧱 Arquitectura tècnica i estructura del projecte</strong></summary>

Desenvolupat amb **React 19 + TypeScript + Vite 6**, Tailwind CSS i `@google/genai`, amb suport directe a GitHub Pages mitjançant *importmap* i `@babel/standalone` a `index.html`.

```text
Bingo_Mates_IA/
├── index.html                   # Entrada compatible amb GitHub Pages + Open Graph
├── index.tsx                    # Punt d'entrada i bundle principal per a execució directa
├── App.tsx                      # Estat del joc (setup, playing, win), tema i música
├── constants.ts                 # Traduccions (ca, es, gl, eu, en) i recompenses
├── types.ts                     # Tipus TypeScript del tauler, preguntes i intents
├── components/
│   ├── SetupScreen.tsx          # Configuració de nom, dificultat, operacions i mode
│   ├── GameScreen.tsx           # Tauler de bingo, pregunta activa i col·lecció
│   └── WinScreen.tsx            # Pantalla final amb confeti i resum
├── services/
│   ├── geminiService.ts         # Integració @google/genai + motor de plantilles offline
│   └── audioEngine.ts           # Síntesi d'efectes sonors amb Web Audio API
├── favicon.svg                  # Icona vectorial del projecte
├── docs/screenshots/            # Captures HD clar/fosc de configuració i partida
└── LICENSE                      # Text complet de la llicència GNU AGPL v3
```

</details>

---

## 📄 Llicència i autoria

© **David Cordones · 2026**

* **Codi font:** Llicenciat sota [**GNU AGPL v3**](LICENSE).
* **Continguts i recursos pedagògics:** Llicenciats sota [**Creative Commons BY-SA 4.0**](https://creativecommons.org/licenses/by-sa/4.0/).
