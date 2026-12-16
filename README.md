# Roamies — version française

Roamies est un compagnon IA de bureau pour macOS, Windows et Linux. Il vit à l’écran, se souvient des tâches, affiche des rappels, explique l’interface, pointe les commandes et peut travailler dans vos applications.

> Cette version est une adaptation française du projet [KenKaiii/Roamies](https://github.com/KenKaiii/Roamies).

## Fonctionnalités

- Discussion vocale ou textuelle depuis n’importe quelle application.
- Capture et lecture de l’écran avec une IA connectée.
- Rappels, mémoire, routines et compétences.
- Dessins, diagrammes, cartes et tutoriels guidés.
- Contrôle optionnel des applications, fichiers et commandes.
- Installation de modèles locaux via Ollama, LM Studio ou un serveur compatible OpenAI.

## Modèle local ajouté : LFM3 Omni 2B

Cette adaptation inclut **LiquidAI LFM3 Omni 2B** dans les recommandations locales.

- **Type** : modèle multimodal texte, image et audio.
- **Taille** : modèle 2B, adapté aux machines disposant de ressources limitées.
- **Ollama** : `ollama pull lfm3-omni:2b`
- **LM Studio** : chargez `LiquidAI/LFM3-Omni-2B-GGUF` puis démarrez le serveur local.
- **Serveur compatible** : ajoutez le modèle à la liste des identifiants sous **Modèle → Serveurs locaux**.

Configurez au moins **32 768 jetons de contexte** pour profiter correctement des instructions, des outils et des conversations longues.

## Modèles locaux

Roamies prend en charge Ollama, LM Studio et les serveurs OpenAI compatibles, notamment llama.cpp, vLLM et oMLX.

Un modèle adapté à Roamies doit :

- reconnaître les images ;
- appeler des outils ;
- pointer précisément sur l’écran ;
- disposer d’au moins 32k jetons de contexte.

Exemples :

```bash
# Ollama
ollama pull qwen3-vl:8b
ollama pull lfm3-omni:2b
OLLAMA_CONTEXT_LENGTH=32768 ollama serve

# LM Studio
# Téléchargez une variante vision, démarrez Developer → Start Server
# puis chargez le modèle avec au moins 32k de contexte.

# llama.cpp
llama-server -m model.gguf --mmproj mmproj.gguf --jinja -c 32768
```

## Installation pour le développement

Prérequis : Rust, Node.js 24 ou plus, Tauri 2 et les outils de compilation propres à votre système.

```bash
git clone https://github.com/limoxcoca57-ai/Roamies-FR.git
cd Roamies-FR/showcase/tauri/sidecar
npm ci
npm test

cd ..
./build.sh dev
```

Pour produire l’application de votre système :

```bash
cd showcase/tauri
./build.sh
```

## Plateformes

| Fonction | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Discussion vocale | Oui | Oui | Oui |
| Captures et pointeurs | Oui | Oui | Oui |
| Rappels et mémoire | Oui | Oui | Oui |
| Dessins et cartes | Oui | Oui | Oui |
| Contrôle des applications | Oui | Oui | Hyprland |

## Confidentialité

Vos messages et captures ne sont envoyés qu’au fournisseur IA que vous sélectionnez. L’authentification est enregistrée localement dans `~/.gg/auth.json`. Consultez [PRIVACY.md](PRIVACY.md) pour les détails.

## Licence

Projet publié sous licence [AGPL-3.0](LICENSE).
