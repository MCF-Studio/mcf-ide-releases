<div align="center">

<!-- capture : logo MCF-IDE (icône de l'app), environ 128 px de large -->

# MCF-IDE : l'IDE pour Windows et Linux avec l'IA intégrée

**Éditeur de code pour Windows avec Claude, Codex, Ollama, les serveurs MCP et un débogueur intégré.**
**Une alternative à VS Code et à Cursor, construite en Rust avec Tauri 2, Vue 3 et Monaco, l'éditeur de VS Code.**

[![Dernière version](https://img.shields.io/github/v/release/MCF-Studio/mcf-ide-releases?label=version&color=E4572E)](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/MCF-Studio/mcf-ide-releases/total?label=t%C3%A9l%C3%A9chargements&color=2b7bb9)](https://github.com/MCF-Studio/mcf-ide-releases/releases)
[![Date de sortie](https://img.shields.io/github/release-date/MCF-Studio/mcf-ide-releases?label=sortie)](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest)
[![Plateforme Windows x64](https://img.shields.io/badge/plateforme-Windows%20x64-0078D6)](#-configuration-requise)
[![Linux (bêta)](https://img.shields.io/badge/Linux-b%C3%AAta%20AppImage%20%2F%20.deb-FCC624?logo=linux&logoColor=black)](https://github.com/MCF-Studio/mcf-ide-releases/releases/tag/v0.0.14-beta.1)
[![Code signé Authenticode : MCF Studio](https://img.shields.io/badge/code%20sign%C3%A9-MCF%20Studio%20(Authenticode)-2ea44f)](#-sécurité)

[![Tauri 2](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white)](https://tauri.app)
[![Rust](https://img.shields.io/badge/Rust-backend-000000?logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org)
[![Monaco](https://img.shields.io/badge/%C3%A9diteur-Monaco-1e1e1e)](https://github.com/microsoft/monaco-editor)

### [⬇️ Télécharger MCF-IDE pour Windows (dernière version)](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest/download/MCF-IDE_x64-setup.exe)

[![Télécharger MCF-IDE pour Windows](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-MCF--IDE%20pour%20Windows-E4572E?style=for-the-badge)](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest/download/MCF-IDE_x64-setup.exe)

Le bouton télécharge directement l'installateur signé pour Windows (`MCF-IDE_x64-setup.exe`).

**🐧 Linux (bêta)** : [AppImage et .deb de la 0.0.14-beta.1](https://github.com/MCF-Studio/mcf-ide-releases/releases/tag/v0.0.14-beta.1). Toutes les versions : [Releases](https://github.com/MCF-Studio/mcf-ide-releases/releases).

</div>

![MCF-IDE, l'IDE pour Windows avec l'IA intégrée : arborescence, plan du projet et chat Claude](images/mcf-ide-plan-du-projet.png)

MCF-IDE est l'éditeur de code de [MCF Studio](https://mcfstudio.fr), pour Windows, et maintenant Linux en bêta.
Tu ouvres un projet, tu codes, tu débogues, tu lances tes scripts, tu commites.
L'IA travaille avec toi dans le même écran, et elle te demande avant d'agir.

> Ce dépôt ne contient pas le code source : seulement les versions publiées.
> L'app installée le consulte pour se mettre à jour toute seule.

## Sommaire

- [Fonctions](#-fonctions)
- [Sécurité](#-sécurité)
- [Installation](#-installation)
- [Configuration requise](#-configuration-requise)
- [FAQ](#-faq)
- [Feuille de route](#-feuille-de-route)
- [Communauté](#-communauté)
- [Licence](#-licence)
- [English summary](#-english-summary)

## ✨ Fonctions

### 🤖 IA intégrée : Claude, Codex, Ollama et d'autres

- **Chat IA à côté du code**, et **mode Agent** (Ctrl+Maj+A) : la conversation prend toute la fenêtre, avec la liste des fichiers changés.
- **Claude** passe par le programme officiel Claude Code installé sur ton PC. Choix du modèle et de la réflexion selon ton compte.
- **Codex** est branché aussi. Il est marqué « non essayé » dans l'app.
- **IA locale** : Ollama et LM Studio. Le chat affiche « Reste sur ce PC ».
- **Services par clé** : OpenAI, Mistral, Gemini, OpenRouter, ou toute adresse au format OpenAI. La clé reste dans le coffre de Windows.
- **L'IA agit dans l'IDE** : elle lit, cherche, crée et modifie les fichiers du dossier ouvert, et lance des commandes, avec ton accord.
- **Actions sur une ligne**, comme dans Cursor : fichier, lignes ajoutées et retirées, état.
- **Récapitulatif à la fin de chaque message** : voir chaque fichier changé, l'annuler seul, ou tout annuler.
- **Ctrl+I** : l'IA réécrit la sélection. Tu compares côte à côte avant d'accepter.
- **Alt+Entrée** : corriger avec l'IA le problème de la ligne, expliquer, extraire dans un fichier, renommer, aller à la définition.
- **« Refactoriser et optimiser avec l'IA »** au clic droit sur un fichier, un dossier ou un onglet. L'IA dit d'abord s'il y a besoin.
- **« Découper avec l'IA »** sur un fichier trop long : plusieurs fichiers plus petits, chaque changement attend ton accord.
- **@ pour joindre** un fichier ou un dossier. Glisser un fichier ou un onglet sur le chat le joint aussi.
- **Jusqu'à 4 chats en même temps**. Si deux chats veulent le même fichier, le second attend. Les commandes passent une à une.
- **Historique des conversations** : en rouvrir une reprend le contexte.
- **Règles du projet** : un `AGENTS.md`, `CLAUDE.md` ou `.mcf-ide/regles.md` est proposé dans le chat. L'IA ne le suit qu'après ton accord, redemandé si le texte change. Tes consignes et ces règles vont à tous les modèles.
- **Bouton Stop** : arrête tout de suite l'IA et ses commandes.

<!-- capture : chat IA avec une action repliée sur une ligne et le récapitulatif des fichiers changés -->

### 🔌 Serveurs MCP (Model Context Protocol)

- Ajoute un serveur MCP : **programme local** (stdio, par exemple `npx`) ou **adresse web** (Streamable HTTP).
- **Importe** les serveurs de Claude Desktop, Claude Code, VS Code ou Cursor. Un serveur importé arrive éteint.
- Bouton **Tester**, liste des outils avec leur description entière, interrupteur par outil.
- L'IDE donne les outils MCP à tous les modèles du chat : Claude, Codex et les autres.
- Chaque appel s'affiche dans le chat, avec le serveur, l'outil et ses arguments.

<!-- capture : Réglages > IA et chat > Serveurs MCP, un serveur « Prêt » avec ses outils -->

### ✍️ Éditeur de code (Monaco)

- **Monaco**, le composant d'édition de VS Code : coloration, multi-curseur, chercher et remplacer.
- **45 langages colorés**, et des grammaires TextMate en plus par les plugins.
- **Palette de commandes** (Ctrl+Maj+P), **ouvrir par nom** (Ctrl+P), **fichiers récents** (Ctrl+R).
- **« Chercher partout »** (Maj deux fois), comme dans IntelliJ : fichiers, fonctions, commandes et réglages.
- **Écran coupé en volets**, à droite et en bas, jusqu'à 6, chacun avec ses onglets. Glisser-déposer entre volets.
- **Raccourcis proches de VS Code**, modifiables dans les Réglages, avec une alerte en cas de conflit.
- **Zoom de toute l'interface** (Ctrl +, Ctrl -, Ctrl 0). Ctrl+D duplique la ligne ou la sélection.
- **Un guillemet ou une parenthèse tapé sur une sélection l'entoure.**
- **En-tête de fichier automatique** à la création, selon le langage (nom, auteur, description…).
- **Aperçus** : Markdown, images (png, jpg, webp, svg…), polices (ttf, otf, woff).
- **Comparaison côte à côte**, aussi pour les images.
- **Texte rendu après un plantage** : il revient dans son onglet. Il est gardé chiffré sur ton PC.
- **Historique local de chaque fichier** : à chaque enregistrement, la version d'avant est gardée chiffrée sur ton PC (50 versions, 30 jours). Compare une ancienne version et remets-la en un clic.

![Historique local de MCF-IDE : anciennes versions d'un fichier, gardées à chaque enregistrement](images/mcf-ide-historique-local.png)
- **Fichier changé par un autre programme** : relu, et l'IDE demande quoi garder si tu as du texte non enregistré.
- **Ouvrir un fichier seul**, sans dossier, et **« Ouvrir avec »** depuis l'explorateur de Windows.
- **Corbeille du dossier** : retrouve, regarde et restaure ce qui a été supprimé.

### 🧠 Langages, recherche, terminal

- **Serveurs de langage (LSP)** : Rust (rust-analyzer), Python (Pyright ou pylsp), Go (gopls), C et C++ (clangd), s'ils sont installés sur le PC. L'IDE n'en télécharge aucun en douce.
- **Panneau Problèmes** (Ctrl+Maj+M) : les erreurs du code.
- **Recherche dans le projet** (Ctrl+Maj+F) : expression régulière, mot entier, fichiers à inclure ou exclure. Respecte `.gitignore`.
- **Remplacer dans le dossier** avec aperçu, cases à cocher, confirmation et annulation.
- **Terminal intégré**, en onglets. Un chemin affiché s'ouvre d'un clic dans l'éditeur.
- **Panneau Scripts** : les scripts de `package.json` (npm, pnpm, yarn, bun), `Cargo.toml`, du `Makefile` et de `deno.json` se lancent d'un clic, chacun dans son terminal.

![Panneau Scripts de MCF-IDE : scripts npm et cargo du projet, lancés d'un clic](images/mcf-ide-scripts.png)

### 🐞 Débogueur (nouveau en 0.0.13)

- **Points d'arrêt** d'un clic dans la marge ou avec F9. Ils suivent leur ligne quand tu modifies le code.
- **F5** lancer ou continuer, **F10** pas à pas, **F11** entrer, **Maj+F11** sortir, **Maj+F5** arrêter.
- **Pile d'appels, variables dépliables, console** pour évaluer une expression pendant la pause.
- **Python** avec debugpy, **Rust, C et C++** avec lldb-dap (protocole DAP de VS Code).
- Débogueur absent ? Un bouton **Installer** lance `pip install debugpy` ou `winget install LLVM.LLVM` dans un terminal, après t'avoir montré la commande.

![Débogueur de MCF-IDE : point d'arrêt dans la marge et panneau Débogage](images/mcf-ide-debogueur.png)

### 🌿 Git complet

- Panneau Git (Ctrl+Maj+G) : fichiers changés, index et morceaux, commit et modification du dernier commit.
- Historique avec graphe, auteur de chaque ligne (blame), remises (stash), branches, étiquettes (tags).
- Fusion, rebase, cherry-pick, gestion des conflits, envoi et récupération (push, pull, fetch).
- Utilise le `git.exe` de ton PC : tes identifiants, tes hooks et tes réglages restent les tiens.
- Un fichier au nom de secret (`.env`, clé…) est signalé avant le commit.

![Panneau Git de MCF-IDE : index, comparaison côte à côte et fichier secret signalé](images/mcf-ide-git.png)

### 🗺️ Plan du projet

- Ctrl+Alt+P : l'architecture du projet en blocs et en flèches. « A → B » se lit « A utilise B ».
- **Mis à jour tout seul** en arrière-plan après un enregistrement, une opération Git ou un message de l'IA.
- Lu dans les fichiers, sans IA : TypeScript, JavaScript, Vue, Svelte, Astro, HTML, Rust, Python.
- Alertes calculées : boucles, fichiers énormes, modules centraux, fichiers sans lien.
- Le plan dit ce qu'il ne sait pas : liens non résolus, fichiers non lus, dossiers ignorés.
- « Demander une explication » à l'IA sur un bloc, et « Voir dans le plan » un changement proposé par l'IA.



### 🧩 Plugins et thèmes : Open VSX, VS Code, plugins maison

- **Open VSX** et fichiers **`.vsix`** : thèmes de couleurs, thèmes d'icônes, grammaires, snippets.
- **Import depuis VS Code**, VS Code Insiders, VSCodium et Cursor : extensions déclaratives, thème, réglages de l'éditeur et raccourcis, au choix.
- Chaque plugin dit clairement s'il **marche entièrement**, **en partie** ou **pas ici**, et pourquoi.
- **Créer un plugin sans coder** : assistant, essai dans l'IDE, export en `.zip`.
- **Fournis avec l'IDE** : Tâches Markdown (Alt+T) et Frappe animée (particules à la frappe, coupée au départ).
- **5 thèmes** : MCF, Sombre, Clair, Néon, Rétro. Couleurs d'accent réglables, contraste du texte vérifié.

> Promesse honnête : MCF-IDE prend **certains** plugins VS Code, jamais tous. Il n'exécute le code d'aucune extension.

### ⚙️ Confort

- Réglages dans un onglet à côté du code, avec recherche, effet en direct, export et import.
- Mise à jour automatique : un bouton « Mise à jour » apparaît en haut, un clic installe et relance l'IDE avec tes onglets.
- Compte [mcfstudio.fr](https://mcfstudio.fr) facultatif : pseudo, avatar et statut premium. Les comptes premium peuvent choisir le **canal bêta** des mises à jour.
- **Statistiques de travail** : temps actif par jour, projet et langage, caractères tapés, lignes ajoutées, série de jours. Tout reste sur ton PC.
- Barre de titre aux couleurs de l'IDE, icône dans la zone de notification.

## 🔒 Sécurité

La sécurité est au cœur de MCF-IDE. C'est **Rust** qui décide, pas le modèle d'IA ni la page.

**Dossiers de confiance**
- Un dossier inconnu s'ouvre en **mode restreint** : édition et recherche seulement.
- Terminal, Git, serveurs de langage, commandes de plugin et actions de l'IA attendent ton accord.
- La question vient d'une fenêtre de Windows, pas de la page. Rien n'est exécuté à l'ouverture d'un dossier.

**Mode Bypass encadré**
- Par défaut, l'IA **demande** : tu vois le vrai avant/après, ou la commande entière, avant d'accepter.
- Bypass s'allume **seulement par ton clic**, après un avertissement clair. L'IA et les plugins ne peuvent pas l'allumer.
- Actif, il se voit : bouton rouge **BYPASS** dans le chat et dans la barre d'état.
- Il vaut pour **ce dossier et cette session**. Il s'éteint au redémarrage, au changement de dossier et sur Stop.
- Un outil MCP réglé « Demander à chaque fois » **demande quand même en Bypass**.
- L'IA n'a aucun outil pour changer le mode, la confiance, le compte, les réglages ou les plugins.
- À savoir : en Bypass, une commande de terminal lancée par l'IA a tes droits. C'est écrit avant l'activation.

**Tes secrets restent à toi**
- Les outils de l'IA refusent de lire, chercher ou modifier les fichiers secrets : `.env*`, `*.pem`, `*.key`, `*.pfx`, `id_*`, `.npmrc`, `credentials*`…
- Clés d'API et valeurs secrètes des serveurs MCP : dans le **coffre de Windows**, jamais dans un fichier, le journal ou le chat.
- Le chat affiche toujours où part ton code (« Ton code part chez… » ou « Reste sur ce PC »).
- Les brouillons rendus après un plantage sont chiffrés par Windows (DPAPI), jamais gardés pour un fichier secret.

**Un projet piégé ne prend pas la main**
- Chaque chemin est résolu puis contrôlé : pas de sortie du dossier par `..`, un lien ou une jonction.
- Pour lire un dépôt, Git est lancé sans fsmonitor, sans hooks, sans diff externe ni pager.
- Les plugins sont des données : aucun code d'extension n'est exécuté.
- Chaque terminal, commande et programme d'IA est attaché à un Job Object de Windows, fermé avec l'app.
- Interface verrouillée par une CSP stricte : aucune page, image ou adresse distante.

**Signature du code et mises à jour signées**
- Le programme et l'installateur sont **signés Authenticode au nom de « MCF Studio »**, avec horodatage, par Azure Artifact Signing.
- Chaque mise à jour porte une **signature propre à MCF-IDE**, vérifiée par l'app avant de garder le fichier et avant de l'installer. Signature refusée : rien n'est installé.
- Une version plus ancienne présentée comme neuve est ignorée.
- Les mises à jour viennent seulement de ce dépôt, en HTTPS.

## 📦 Installation

1. Ouvre la [dernière version](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest).
2. Dans **Assets**, télécharge `MCF-IDE_<version>_x64-setup.exe`.
3. Lance-le. L'installation se fait pour ton compte Windows, sans droits d'administrateur. L'installateur est en français.
4. Ouvre un dossier et code. Au premier usage du terminal, de Git ou du chat, l'IDE te demande si tu fais confiance à ce dossier.

Les versions suivantes arrivent toutes seules : l'IDE vérifie 10 secondes après le démarrage, puis toutes les heures.

**Vérifier le fichier (facultatif, PowerShell)**

```powershell
# Signature Windows : doit afficher « Valid » et « CN=MCF Studio, ... »
Get-AuthenticodeSignature .\MCF-IDE_<version>_x64-setup.exe | Format-List Status, SignerCertificate

# Empreinte : à comparer avec le fichier SHA256SUMS de la même version
Get-FileHash .\MCF-IDE_<version>_x64-setup.exe -Algorithm SHA256
```

<!-- capture : propriétés du fichier > Signatures numériques, signataire « MCF Studio » -->

## 💻 Configuration requise

| Élément | Besoin |
|---|---|
| Système | Windows 64 bits (x64), conçu et essayé sous Windows 11. **Linux 64 bits en bêta** : AppImage (distributions de 2022 et plus) ou .deb (Debian, Ubuntu, Mint), essayé sur Ubuntu 24.04 et Debian 12 |
| Moteur d'affichage | Microsoft Edge WebView2 (déjà présent sur Windows 11) ; WebKitGTK sous Linux (inclus dans l'AppImage) |
| Git (facultatif) | Git pour Windows, pour le panneau Git |
| Chat Claude (facultatif) | [Claude Code](https://code.claude.com/docs/en/setup) installé, avec une connexion faite depuis l'IDE |
| Chat Codex (facultatif) | [Codex CLI](https://developers.openai.com/codex/cli) installé |
| IA locale (facultatif) | [Ollama](https://ollama.com) ou [LM Studio](https://lmstudio.ai) |
| Serveurs de langage (facultatif) | rust-analyzer, Pyright ou pylsp, gopls, clangd |
| Débogueur (facultatif) | debugpy pour Python, lldb-dap (LLVM) pour Rust, C et C++ : installables d'un clic depuis le panneau Débogage |

L'IDE n'installe rien sans te le demander. S'il manque un programme, il le dit, et pour les débogueurs il propose de lancer l'installation officielle sous tes yeux.

## ❓ FAQ

**MCF-IDE est-il une alternative à VS Code ?**
Oui, pour Windows. Il reprend Monaco, l'éditeur de VS Code, des raccourcis proches, et il importe tes thèmes, réglages et raccourcis de VS Code.

**Est-ce une alternative à Cursor ?**
Oui : chat et mode Agent, actions de l'IA sur une ligne, Ctrl+I sur la sélection, annulation fichier par fichier. Avec Claude, Codex ou une IA locale.

**Mes extensions VS Code marchent-elles ?**
Une partie. Les thèmes, icônes, grammaires et snippets marchent, depuis Open VSX, un `.vsix` ou ton VS Code. Le code des extensions n'est pas exécuté : la page Plugins dit ce qui marche pour chacune.

**Pourquoi Open VSX et pas le Marketplace de Microsoft ?**
Les conditions du Marketplace réservent ses extensions aux produits Microsoft. Open VSX est le registre ouvert, utilisé aussi par VSCodium.

**Puis-je coder avec une IA locale, sans envoyer mon code ?**
Oui, avec Ollama ou LM Studio. Le chat affiche « Reste sur ce PC ».

**Qu'est-ce qu'un serveur MCP ?**
Un programme ou une adresse web qui donne de nouveaux outils à l'IA (fichiers, GitHub, bases de données…). MCF-IDE les branche à tous ses modèles, avec ton accord pour chaque appel.

**L'IA peut-elle casser mon projet ?**
En mode Demander, rien ne change sans ton accord. Chaque message s'annule, fichier par fichier ou en entier. Une commande de terminal, elle, ne s'annule pas, et l'IDE le dit.

**Le code source est-il ouvert ?**
Non. Ce dépôt public contient seulement les installateurs et les fichiers de mise à jour.

**Windows affiche un avertissement au premier lancement ?**
L'installateur est signé « MCF Studio ». SmartScreen peut encore prévenir pour un éditeur récent. Vérifie la signature comme indiqué dans [Installation](#-installation).

**Peut-on déboguer son code ?**
Oui depuis la 0.0.13 : Python, Rust, C et C++, avec points d'arrêt, pas à pas, variables et console. JavaScript et TypeScript sous Node arrivent ensuite.

**Y a-t-il une version Linux ?**
Oui, en bêta depuis la 0.0.14-beta.1 : AppImage avec mise à jour automatique, et paquet .deb. Terminaux bash, zsh ou fish, clés dans le trousseau du bureau (GNOME Trousseau, KWallet), corbeille du gestionnaire de fichiers.

**Et macOS ?**
Pas pour l'instant.

## 🧭 Feuille de route

Livré dans la **0.0.13** : débogueur, scripts du projet, historique local, règles de projet pour l'IA, plan mis à jour tout seul, canal bêta, statistiques de travail.

Prochaines étapes :

- [ ] **Déboguer JavaScript et TypeScript sous Node** (js-debug).
- [ ] **Points d'arrêt conditionnels** et fichier de lancement par projet (`.mcf-ide/lancement.json`).
- [ ] **Statistiques sur mcfstudio.fr**, pour les comptes qui le veulent.

À l'étude, sans date : exécuter le code de certains plugins dans un programme isolé, sans réseau ni accès aux fichiers par défaut.
## 💬 Communauté

- Site du studio : **[mcfstudio.fr](https://mcfstudio.fr)**, et la [page de MCF-IDE](https://mcfstudio.fr/telechargements/mcf-ide).
- Nouveautés de chaque version : onglet [Releases](https://github.com/MCF-Studio/mcf-ide-releases/releases).

<!-- lien Discord à ajouter ici quand l'invitation publique est connue -->

## 📄 Licence

La licence de MCF-IDE **n'est pas encore choisie**. Elle sera indiquée ici quand elle le sera.

Les extensions installées depuis Open VSX gardent chacune leur propre licence.

MCF-IDE n'est affilié ni à Microsoft, ni à Anthropic, ni à OpenAI, ni à Cursor. Les noms cités appartiennent à leurs propriétaires et servent seulement à décrire la compatibilité.

---

## 🌍 English summary

**MCF-IDE is an AI-powered IDE and code editor for Windows**, made by [MCF Studio](https://mcfstudio.fr).
It is an alternative to VS Code and Cursor, built with **Tauri 2, Rust, Vue 3 and the Monaco editor**.

- **AI built in**: chat and Agent mode with **Claude** (through Claude Code), **Codex**, local models with **Ollama** and LM Studio, or OpenAI, Mistral, Gemini, OpenRouter and any OpenAI-compatible endpoint. Inline edit (Ctrl+I), per-file undo, up to 4 parallel chats.
- **MCP servers** (Model Context Protocol): local stdio or Streamable HTTP, import from Claude Desktop, Claude Code, VS Code or Cursor, per-tool approval.
- **Editor**: Monaco, split panes, command palette, search everywhere, LSP for Rust, Python, Go and C/C++, project-wide search and replace, integrated terminal, full Git client, self-updating project architecture map.
- **Debugger** (DAP): breakpoints, stepping, call stack, variables and debug console for Python (debugpy), Rust, C and C++ (lldb-dap), with one-click adapter install.
- **Workflow tools**: one-click project scripts (npm, cargo, make, deno), encrypted local file history, project rules for the AI (AGENTS.md, CLAUDE.md) applied only after approval, local work statistics, beta update channel for premium members.
- **Plugins**: themes, icon themes, grammars and snippets from **Open VSX**, `.vsix` files or your VS Code install. No extension code is executed.
- **Security first**: workspace trust, a clearly marked and session-only Bypass mode, secrets never read by the AI, API keys in the Windows Credential Manager, **Authenticode-signed installer ("MCF Studio")** and signed automatic updates.
- **Interface in French.** Windows x64, and **Linux x64 in beta** (AppImage with auto-update, .deb). Source code is not public; the license is not chosen yet.

**[Download the latest version for Windows](https://github.com/MCF-Studio/mcf-ide-releases/releases/latest/download/MCF-IDE_x64-setup.exe)**
