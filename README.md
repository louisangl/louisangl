<div align="center">
  <img src="./banner.png" alt="Louis Angleys — trouver le vrai problème, puis le résoudre" width="100%"/>
</div>

---

Ingénieur ENAC en data et IA, je conçois des agents LLM branchés sur les systèmes des entreprises et je les emmène de la première démo à la production. Je suis aujourd'hui **AI Solutions Engineer chez [Prisme.ai](https://prisme.ai)**, une plateforme d'IA agentique pour les grandes entreprises : connecteurs MCP vers les outils métier, évaluation et observabilité des agents, livraison chez les clients.

L'aéronautique, c'est mon terrain de formation à l'ENAC et une passion qui ne m'a pas quitté : un domaine où la donnée reste largement sous-exploitée, où les enjeux de **décarbonation** sont massifs, et où physique, données et IA se rejoignent. C'est là que je teste, sur mon temps perso, les briques que j'utilise au quotidien (MCP, agents, évaluation). D'où mon projet du moment :

---

## Projet perso en cours

### ✈️ metar-mcp-copilot `En cours`

Un copilote de régulation des vols (*flight dispatch*) bâti sur le **Model Context Protocol**. Chaque source opérationnelle (météo METAR/TAF, NOTAM, données aéroport, trafic ADS-B, carburant et dégagements) est exposée par un serveur MCP indépendant, et un agent orchestrateur les combine pour répondre en langage naturel : *« Prépare un briefing météo pour un A320 LFBO → LEMD départ 18:00 UTC. »*

Le chatbot compte moins que ce qu'il y a autour : un jeu de 10 scénarios d'évaluation (outils attendus, faits que la réponse doit contenir), l'observabilité de l'agent et une CI qui garde le tout testé.

- ✅ Serveur `metar-taf` fonctionnel et testé (aviationweather.gov)
- 🚧 Serveurs `airport-data`, `flight-tracking`, `fuel-altn`, `notam` et orchestrateur

→ [`metar-mcp-copilot`](https://github.com/louisangl/metar-mcp-copilot)

---

## Expérience

### GraphRAG — Groupe ADP `Stage de fin d'études · 6 mois · Orly`

J'ai conçu un système **GraphRAG** de bout en bout pour répondre à des questions complexes sur le corpus documentaire du Groupe ADP (Aéroports de Paris).

Le problème de départ : les RAG vectoriels classiques échouent sur les requêtes *multi-hop*, celles qui demandent de relier plusieurs documents. Par exemple : *« Quelles procédures de maintenance sont impactées par ce nouveau marché de signalisation ? »* oblige à relier un marché à des équipements, puis ces équipements à des manuels.

La solution : un **graphe de connaissances** (Neo4j, puis Apache AGE en pré-production) interrogé par un pipeline **ReAct** qui décide quand retourner chercher dans le graphe. Sur notre golden dataset interne, la *correctness* des requêtes multi-hop passe de **55 % à 80 %**.

→ Architecture, choix techniques et leçons apprises : [`graphrag-pipeline`](https://github.com/louisangl/graphrag-pipeline)

### IA pour l'aéronautique — Freelance `2026`

Workflows agentiques et orchestration multi-agents (MCP, LangGraph) avec observabilité et évaluation. Entraînement de réseaux de neurones informés par la physique (**PINNs**) pour le jumeau numérique d'un système carburant : la physique n'est pas traitée comme une boîte noire, elle devient une contrainte explicite de la loss.

---

## Stack

**IA & agents**

![MCP](https://img.shields.io/badge/MCP-0f1923?style=for-the-badge&logo=modelcontextprotocol&logoColor=a99de8) ![Claude](https://img.shields.io/badge/Claude-0f1923?style=for-the-badge&logo=claude&logoColor=f0997b) ![LangGraph](https://img.shields.io/badge/LangGraph-0f1923?style=for-the-badge&logo=langchain&logoColor=a99de8) ![Langfuse](https://img.shields.io/badge/Langfuse-0f1923?style=for-the-badge&logoColor=a99de8) ![Groq](https://img.shields.io/badge/Groq-0f1923?style=for-the-badge&logoColor=5dcaa5)

**ML**

![PyTorch](https://img.shields.io/badge/PyTorch-0f1923?style=for-the-badge&logo=pytorch&logoColor=ef9f27) ![Scikit--learn](https://img.shields.io/badge/Scikit--learn-0f1923?style=for-the-badge&logo=scikitlearn&logoColor=ef9f27) ![HuggingFace](https://img.shields.io/badge/Hugging%20Face-0f1923?style=for-the-badge&logo=huggingface&logoColor=ef9f27)

**Langages & backend**

![Python](https://img.shields.io/badge/Python-0f1923?style=for-the-badge&logo=python&logoColor=7ab8e0) ![TypeScript](https://img.shields.io/badge/TypeScript-0f1923?style=for-the-badge&logo=typescript&logoColor=7ab8e0) ![React](https://img.shields.io/badge/React-0f1923?style=for-the-badge&logo=react&logoColor=5dcaa5) ![FastAPI](https://img.shields.io/badge/FastAPI-0f1923?style=for-the-badge&logo=fastapi&logoColor=5dcaa5) ![Docker](https://img.shields.io/badge/Docker-0f1923?style=for-the-badge&logo=docker&logoColor=7ab8e0) ![CI/CD](https://img.shields.io/badge/CI%2FCD-0f1923?style=for-the-badge&logo=githubactions&logoColor=7ab8e0)

**Données**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f1923?style=for-the-badge&logo=postgresql&logoColor=7ab8e0) ![pgvector](https://img.shields.io/badge/pgvector-0f1923?style=for-the-badge&logo=postgresql&logoColor=5dcaa5) ![Neo4j](https://img.shields.io/badge/Neo4j-0f1923?style=for-the-badge&logo=neo4j&logoColor=5dcaa5) ![Apache AGE](https://img.shields.io/badge/Apache%20AGE-0f1923?style=for-the-badge&logo=apache&logoColor=f0997b)

---

## Projets académiques

Projets réalisés à l'ENAC (Toulouse) et à la Sapienza Università di Roma (Erasmus 2024). Détails dans [`academic-projects`](https://github.com/louisangl/academic-projects).

- **Optimisation de trajectoires par algorithme génétique** : optimisation 2D en espace contraint, programmation fonctionnelle (OCaml), ENAC
- **Simulation de trafic aérien Java / MCTS** : moteur de simulation avec agents décisionnels, méthode Agile, ENAC
- **Cinématique inverse par réseau de neurones** : apprentissage de la fonction inverse position → angles, PyTorch, Sapienza

---

## Ailleurs

En dehors du code, je suis de près les marchés financiers : analyse macro, stratégies de couverture, comportement des actifs en période de stress. Un autre terrain où les données et le raisonnement structuré font la différence.

Je voyage quand je peux (Colombie, Chine, États-Unis), je fais du calisthenics, du tennis et du trail.

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-louis--angleys-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/louis-angleys-10110422a/)
&nbsp;
[![Email](https://img.shields.io/badge/Email-louis.angleys%40icloud.com-1a1a1a?style=flat-square&logo=apple&logoColor=white)](mailto:louis.angleys@icloud.com)
