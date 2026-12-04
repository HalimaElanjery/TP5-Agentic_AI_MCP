# TP5 — Agentic AI : LangChain, LangGraph et MCP

## 1. Présentation du projet

Ce travail pratique porte sur la conception, le développement et l'expérimentation de systèmes d'intelligence artificielle agentique à l'aide de **LangChain, LangGraph et du Model Context Protocol (MCP)**.

L'objectif est de mettre en œuvre des agents intelligents capables d'utiliser des outils, de conserver un contexte conversationnel, d'exploiter des sources documentaires et de collaborer au sein de workflows orchestrés.

Le projet est organisé autour de quatre axes principaux :

- **Partie A — LangChain :** création et configuration d'agents intelligents.
- **Partie B — LangGraph :** conception de workflows et de systèmes multi-agents.
- **Partie C — MCP :** communication entre des clients IA et des serveurs exposant des outils.
- **Partie D — Smart SAV AI :** développement d'une application intelligente de service après-vente.

## 2. Environnement technique

Le projet s'appuie sur les technologies et outils suivants :

| Catégorie | Technologies |
|---|---|
| Langage | Python |
| Frameworks agentiques | LangChain, LangGraph |
| Modèles de langage | Ollama, Qwen3:1.7b |
| Embeddings | Nomic Embed Text |
| Recherche vectorielle | ChromaDB |
| Communication entre agents et outils | MCP, MCP Inspector |
| Automatisation | n8n |
| Interface utilisateur | Streamlit |
| Intelligence artificielle visuelle | CLIP, PyTorch, Hugging Face Transformers |
| Gestion des dépendances | uv |
| Versionnement | Git et GitHub |

## 3. Partie A — Développement d'agents avec LangChain

Cette première partie est consacrée à la découverte et à la mise en œuvre des principaux mécanismes de LangChain.

Les travaux réalisés couvrent notamment :

- La création d'agents conversationnels simples.
- L'intégration d'une mémoire conversationnelle.
- La définition et l'utilisation d'outils externes.
- L'exploitation de DuckDuckGo, Tavily et PythonREPLTool.
- Le Dynamic Model Middleware pour adapter le modèle utilisé.
- Le Dynamic Prompt Middleware pour personnaliser les instructions.
- La gestion des erreurs liées à l'utilisation des outils.
- La mise en place de mécanismes de Guardrails.
- L'intégration du Human-in-the-Loop.
- Le développement d'un chatbot reposant sur une approche Agentic RAG.

**Notebook principal :** `agentic_ai_with_langchain_V3.ipynb`

## 4. Partie B — Conception de workflows avec LangGraph

Cette partie explore LangGraph pour construire des workflows structurés, conditionnels et capables de gérer des interactions complexes entre plusieurs agents.

Les concepts expérimentés comprennent :

- La création de graphes de base (Basic Graph).
- L'utilisation des arêtes conditionnelles (Conditional Edges).
- La mise en place de boucles et de transitions dynamiques.
- La création d'agents capables d'utiliser des outils.
- Le streaming des réponses.
- La gestion de la mémoire conversationnelle.
- La construction de workflows Agentic RAG.
- La coordination de systèmes multi-agents.
- L'intégration du Human-in-the-Loop.
- L'expérimentation d'un système multi-agents médical à titre pédagogique.
- L'utilisation de LangGraph Studio.
- La création d'une interface utilisateur avec Streamlit.

**Notebook principal :** `demo_langgraph.ipynb`

*Remarque : les scénarios médicaux présentés dans les exemples sont des simulations pédagogiques et ne constituent pas des outils de diagnostic médical.*

## 5. Partie C — Communication avec le protocole MCP

Cette partie consiste à développer un serveur MCP permettant à un agent IA d'accéder à des outils mathématiques externes.

### 5.1. Développement du serveur

Le serveur MCP expose deux outils :

- `addition` : effectue une opération d'addition.
- `multiplication` : effectue une opération de multiplication.

La communication repose sur le transport **Streamable HTTP**.

### 5.2. Intégrations réalisées

Le serveur a été expérimenté avec trois environnements :

- **MCP Inspector :** exploration et test des outils exposés.
- **Client Python avec LangChain :** connexion du serveur à un agent intelligent.
- **n8n avec Ollama :** intégration des outils dans un workflow automatisé.

### 5.3. Architecture de communication

Client IA → Client MCP → Serveur MCP → Outils

### 5.4. Scénario de validation

Une opération de multiplication a été exécutée à travers l'agent :

```text
Entrée : 15 × 8
Outil sélectionné : multiplication
Résultat obtenu : 120
```

Le test confirme que l'agent peut identifier l'outil approprié, transmettre les arguments nécessaires au serveur MCP et exploiter le résultat retourné.

## 6. Partie D — Développement de Smart SAV AI

### 6.1. Présentation de l'application

**Smart SAV AI** est une application intelligente destinée à assister les utilisateurs dans leurs demandes de service après-vente concernant des appareils électroniques.

Elle repose sur une architecture multi-agents permettant de traiter deux catégories principales de demandes :

- **Assistance documentaire :** recherche d'informations dans les manuels techniques et interprétation de figures.
- **Vérification de garantie :** consultation d'un registre local pour déterminer le statut de garantie d'un appareil.

L'application combine LangGraph, MCP, RAG multimodal et CLIP afin de proposer un traitement spécialisé selon la nature de chaque demande.

### 6.2. Architecture globale

Le système s'organise autour d'un orchestrateur LangGraph qui dirige les requêtes vers les agents spécialisés.

```mermaid
graph TD
    START --> O[Orchestrateur LangGraph]
    O -->|Documentation| D[Agent documentaire]
    O -->|Garantie| G[Agent garantie]
    D --> M[Client MCP]
    M --> R[Serveur RAG multimodal]
    R --> DB[Manuels et figures]
    G --> T[consulter_garantie]
    T --> B[Registre local JSON]
    D --> O
    G --> O
    O -->|Réponse disponible| END
```

### 6.3. Agent documentaire

L'agent documentaire est chargé de répondre aux questions relatives au fonctionnement et au dépannage des appareils.

Il utilise un outil distant `rag_multimodal`, exposé par un serveur MCP, pour accéder aux ressources documentaires.

Son fonctionnement repose sur :

- La recherche de passages pertinents dans les manuels.
- La récupération des informations associées aux figures.
- L'exploitation des références documentaires.
- La génération d'une réponse contextualisée et sourcée.

### 6.4. Agent de vérification des garanties

L'agent garantie traite les demandes relatives à la couverture des appareils.

Il utilise l'outil local `consulter_garantie`, qui interroge un registre JSON en lecture seule.

À partir du numéro de série fourni par l'utilisateur, il vérifie les informations disponibles et détermine si la garantie est encore valide.

### 6.5. Recherche visuelle avec CLIP

Le système intègre CLIP pour identifier les figures documentaires correspondant à une image fournie par l'utilisateur.

Le processus comprend les étapes suivantes :

1. Extraction des représentations vectorielles des images.
2. Transformation de l'image importée en vecteur numérique.
3. Calcul de la similarité cosinus entre les représentations.
4. Sélection de la figure présentant la meilleure correspondance.
5. Transmission de sa référence au système RAG documentaire.

Cette approche permet d'associer une image à une figure du manuel et d'améliorer le contexte fourni à l'agent documentaire.

### 6.6. Orchestration multi-agents

L'orchestrateur LangGraph constitue le point central du système.

Il analyse la demande de l'utilisateur, détermine la catégorie correspondante et dirige l'exécution vers l'agent spécialisé.

Une fois le traitement terminé, la réponse est récupérée et le workflow atteint son état final.

## 7. Organisation du dépôt

Le projet est organisé de manière modulaire afin de séparer les notebooks pédagogiques, les démonstrations MCP, les composants LangGraph et l'application Smart SAV AI.

```text
TP5-Agentic-AI-MCP/
├── agentic_ai_with_langchain_V3.ipynb
├── demo_langgraph.ipynb
├── app.py
├── main.py
├── langgraph.json
├── studio/
│   └── agent.py
├── mcp_demo/
│   ├── server.py
│   ├── client.py
│   └── n8n_workflow.json
├── sav/
│   ├── agents.py
│   ├── orchestrateur.py
│   ├── garantie.py
│   ├── rag_multimodal.py
│   ├── mcp_server.py
│   ├── vision.py
│   ├── create_images.py
│   ├── app_sav.py
│   └── data/
│       ├── manuels.json
│       ├── garanties.json
│       └── images/
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

## 8. Installation et configuration

### 8.1. Récupération du projet

Cloner le dépôt GitHub et accéder au répertoire du projet :

```bash
git clone https://github.com/HalimaElanjery/TP5-Agentic_AI_MCP.git
cd TP5-Agentic-AI-MCP
```

### 8.2. Installation des dépendances

Installer les dépendances déclarées dans le projet avec `uv` :

```bash
uv sync
```

### 8.3. Configuration des modèles Ollama

Télécharger les modèles nécessaires :

```bash
ollama pull qwen3:1.7b
ollama pull qwen3:4b
ollama pull nomic-embed-text
```

Ollama doit être installé et son service doit être démarré avant l'exécution des applications qui l'utilisent.

### 8.4. Prérequis complémentaires

- Node.js est nécessaire pour exécuter MCP Inspector et n8n.
- Le modèle CLIP est téléchargé automatiquement lors de sa première utilisation.
- Certains exemples des notebooks nécessitent des clés API externes.
- Le PDF du support de cours est requis pour les démonstrations RAG qui s'appuient sur ce document.

Les clés API doivent être configurées localement et ne doivent jamais être publiées dans le dépôt GitHub.

## 9. Lancement des applications et des services

### 9.1. LangGraph Studio

```bash
uv run langgraph dev
```

### 9.2. Chatbot RAG avec Streamlit

```bash
uv run streamlit run app.py
```

Interface web : `http://localhost:8501`

### 9.3. Serveur MCP mathématique

```bash
uv run python mcp_demo/server.py
```

Endpoint MCP : `http://127.0.0.1:8000/mcp`

### 9.4. Client MCP avec LangChain

Dans un autre terminal :

```bash
uv run python mcp_demo/client.py
```

### 9.5. MCP Inspector

```bash
npx -y @modelcontextprotocol/inspector
```

### 9.6. n8n

```bash
npx -y n8n@2
```

Interface web : `http://localhost:5678`

### 9.7. Serveur MCP documentaire Smart SAV AI

```bash
uv run python sav/mcp_server.py
```

Endpoint MCP : `http://127.0.0.1:8001/mcp`

### 9.8. Test de l'orchestrateur Smart SAV AI

Dans un autre terminal :

```bash
uv run python sav/orchestrateur.py
```

### 9.9. Test du module CLIP

```bash
uv run python sav/vision.py
```

### 9.10. Lancement de l'application Smart SAV AI

Après avoir démarré le serveur MCP documentaire, lancer :

```bash
uv run streamlit run sav/app_sav.py --server.port 8502
```

Interface web : `http://localhost:8502`

## 10. Scénarios de validation et résultats

Plusieurs scénarios ont été exécutés afin de vérifier le fonctionnement des différents composants du système Smart SAV AI.

### 10.1. Scénario 1 — Assistance documentaire

**Question utilisateur :**

> Mon imprimante PX-200 affiche un voyant clignotant. Que signifie le pictogramme sur la photo jointe ?

**Résultats obtenus :**

| Élément | Résultat |
|---|---|
| Catégorie détectée | Documentation |
| Agent mobilisé | `agent_documentaire` |
| Image identifiée | `img_px200_01` |
| Référence documentaire | `PX200-p4` |
| Réponse obtenue | Problème d'alimentation du papier |
| Statut du workflow | `FINISH` |

Le système a identifié la figure correspondante et exploité les informations du manuel pour produire une réponse contextualisée.

### 10.2. Scénario 2 — Vérification de garantie

**Question utilisateur :**

> Est-ce que mon imprimante est encore sous garantie ? Son numéro de série est PX200-0042.

**Résultats obtenus :**

| Élément | Résultat |
|---|---|
| Catégorie détectée | Garantie |
| Agent mobilisé | `agent_garantie` |
| Numéro de série | `PX200-0042` |
| Statut de garantie | Active lors du test |
| Date d'expiration | 10/06/2028 |
| Source | Registre local des garanties |
| Statut du workflow | `FINISH` |

Le système a consulté le registre local et retourné les informations correspondant au numéro de série fourni.

### 10.3. Scénario 3 — Évaluation de la recherche visuelle CLIP

Les tests de recherche visuelle ont été effectués sur trois images documentaires.

| Image de référence | Similarité cosinus |
|---|---:|
| `img_px200_01` | 0.9971 |
| `img_px200_02` | 0.8624 |
| `img_px200_03` | 0.8375 |

La meilleure correspondance obtenue est `img_px200_01`.

Ces scores ont été mesurés à partir d'une image de référence redimensionnée. Lors d'un test Streamlit utilisant l'image de référence originale, une similarité de `1.0000` a été obtenue.

Les valeurs représentent des scores de similarité entre les représentations visuelles et non des probabilités de diagnostic.

### 10.4. Validation du chatbot Agentic RAG

Un chatbot documentaire basé sur LangGraph a également été développé et testé.

**Technologies utilisées :**

- LangGraph pour l'orchestration du workflow.
- Qwen3:1.7b pour la génération des réponses.
- ChromaDB pour la recherche vectorielle.
- Nomic Embed Text pour la représentation des documents sous forme de vecteurs.

Le système exploite le support PDF du cours comme source documentaire. Il recherche les passages les plus pertinents avant de générer une réponse contextualisée.

Le graphe repose sur trois nœuds principaux :

1. `agent_recherche` : analyse la demande et lance la recherche documentaire.
2. `tools` : exécute les outils nécessaires à la récupération des passages.
3. `generer_reponse` : construit une réponse à partir du contexte récupéré.

Le chatbot a été testé avec succès dans **LangGraph Studio** ainsi que dans une interface **Streamlit**. Cette dernière permet également de consulter les passages documentaires récupérés.

## 11. Limites et considérations techniques

Malgré les résultats obtenus, certaines limites doivent être prises en compte :

- Les manuels techniques, les pictogrammes et les données de garantie utilisés sont fictifs et destinés aux démonstrations.
- Les scores de similarité CLIP indiquent une proximité entre des représentations visuelles ; ils ne constituent pas des probabilités de diagnostic.
- La recherche visuelle est effectuée dans l'interface Smart SAV AI avant l'appel du RAG distant.
- Certains workflows reposent sur un routage déterministe ou des mécanismes de secours afin d'améliorer leur stabilité.
- Certains tests secondaires présents dans les notebooks restent à confirmer.
- Les performances des agents dépendent notamment des modèles utilisés, des ressources matérielles disponibles et de la qualité des données documentaires.

## 12. Conclusion et perspectives

Ce travail pratique a permis d'explorer et de mettre en œuvre plusieurs concepts fondamentaux de l'intelligence artificielle agentique : création d'agents avec LangChain, orchestration de workflows avec LangGraph, intégration d'outils externes via MCP et développement de systèmes de génération augmentée par récupération (RAG).

La réalisation de **Smart SAV AI** constitue une mise en application concrète de ces concepts. Grâce à son architecture multi-agents, l'application est capable de distinguer les demandes documentaires des demandes de vérification de garantie et de mobiliser les composants spécialisés correspondants.

L'intégration de CLIP apporte également une dimension visuelle au traitement des demandes, en facilitant la correspondance entre les images fournies par les utilisateurs et les figures présentes dans les manuels techniques.

Ce projet constitue ainsi une expérience pratique de conception de systèmes intelligents modulaires, combinant raisonnement agentique, recherche documentaire, traitement multimodal et communication entre services.