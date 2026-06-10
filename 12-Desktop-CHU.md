# HERMES CHU Desktop

> Application Electron native basée sur [hermes-desktop (NousResearch)](https://github.com/NousResearch/hermes-agent), adaptée pour les Centres Hospitaliers Universitaires.

---

## Philosophie d'intégration

La couche CHU Desktop adopte une approche **non-destructive** : les 471 fichiers source NousResearch sont intégrés intégralement dans `upstream/hermes-desktop/` et ne sont jamais modifiés. Les extensions CHU se greffent via le système de plugins/slots natif de hermes-agent.

Cette approche garantit que les mises à jour de hermes-agent (NousResearch) peuvent être intégrées par un simple `git pull` dans `upstream/`, sans conflit avec les patches CHU.

---

## Architecture

```
upstream/hermes-desktop/     ← 471 fichiers NousResearch (INCHANGÉS)
chu-desktop/                 ← Patches CHU (non-destructifs)
├── src/
│   ├── i18n/fr.ts           ← Traduction française complète
│   ├── components/
│   │   └── providers-settings-chu.tsx
│   ├── app/
│   │   ├── privacy/privacy-panel.tsx
│   │   └── agents/chu-agents.tsx
├── electron/
│   ├── chu-ipc.cjs
│   └── chu-preload.cjs
└── build-chu-desktop.sh
```

---

## Fonctionnalités CHU

### 1. Interface entièrement en français

Le fichier `src/i18n/fr.ts` traduit l'intégralité de l'interface hermes-desktop, incluant les messages de démarrage, les notifications système, les paramètres et les erreurs.

### 2. Sélection du fournisseur LLM

Le panneau `providers-settings-chu.tsx` permet de choisir entre :

| Fournisseur | Usage recommandé | Anonymisation |
|-------------|-----------------|---------------|
| **Azure OpenAI** | POC et production HDS | Obligatoire avant envoi |
| **vLLM On-Premise** | Production souveraine | Optionnelle (données locales) |
| **Ollama Local** | Développement | Optionnelle |
| **OpenAI** | Tests | Obligatoire avant envoi |

### 3. Privacy Engine RGPD

Le panneau `privacy-panel.tsx` communique avec l'API CHU (port 8001) via IPC Electron pour :

- Activer/désactiver l'anonymisation en temps réel
- Afficher les statistiques (entités PHI anonymisées, sessions actives)
- Gérer le **mode Glass-Break** (urgence médicale) avec justification obligatoire et journalisation immuable

### 4. Agents CHU spécialisés

La page `chu-agents.tsx` expose les 5 agents hospitaliers avec activation individuelle :

| Agent | Emoji | Outils |
|-------|-------|--------|
| Clinique | 🩺 | FHIR R4, PubMed, CIM-10 |
| Administratif | 📋 | GAM, MSSanté |
| Logistique | 📦 | GMAO, SIL |
| Recherche | 🔬 | PubMed, SNDS |
| Qualité | ✅ | APIs Qualité CHU, OSIRIS |

### 5. IPC sécurisé

Le module `chu-ipc.cjs` expose 6 canaux IPC vers l'API CHU :

```
chu:privacy:status      → Statut du Privacy Engine
chu:privacy:toggle      → Activer/désactiver l'anonymisation
chu:privacy:glass-break → Mode Glass-Break avec justification
chu:config:get          → Lire la configuration LLM
chu:config:save         → Sauvegarder la configuration LLM
chu:audit:journal       → Consulter le journal d'audit ISO 27001
chu:health              → Healthcheck de l'API CHU
```

---

## Build et packaging

```bash
# Mode développement
./chu-desktop/build-chu-desktop.sh --dev

# Package Linux (AppImage + .deb + .rpm)
./chu-desktop/build-chu-desktop.sh --linux

# Package Windows (NSIS + MSI)
./chu-desktop/build-chu-desktop.sh --windows

# Package macOS (DMG + ZIP)
./chu-desktop/build-chu-desktop.sh --mac
```

---

## Intégration dans hermes-desktop

Les 5 points d'injection dans le code NousResearch :

1. `electron/main.cjs` → `require('./chu-ipc.cjs').registerCHUIpcHandlers()`
2. `electron/preload.cjs` → merger avec `chu-preload.cjs`
3. `src/i18n/index.ts` → `import { fr } from './fr'`
4. `src/app/settings/index.tsx` → onglets Privacy et Agents CHU
5. `src/app/agents/index.tsx` → `ChuAgentsPage`
