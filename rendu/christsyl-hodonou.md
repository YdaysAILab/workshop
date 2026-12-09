# Rendu — Christsyl HODONOU

> Workshop DORA interactif · réponses à tous les exercices : 0 à 68, plus le 0 bis et le bonus

## Comment j'ai travaillé

Pour chaque exercice, j'ai d'abord nommé le besoin et ensuite seulement la technologie, comme le demandent les règles du jeu. Chaque exercice commence par un encadré court, au format demandé par l'énoncé (besoin, choix, pourquoi pas les autres, compromis, risque principal et contrôle, preuve attendue, niveau démontré). Le niveau indiqué est celui que j'estime avoir démontré, de N1 à N4. Viennent ensuite les réponses détaillées, dans l'ordre des sous-questions.

Les schémas sont des images, rangées dans le dossier `christsyl-hodonou/` à côté de ce fichier. Je n'en ai mis que là où un dessin explique mieux qu'un paragraphe : un flux, une boucle, des frontières de confiance, une architecture.

J'ai gardé en tête la même architecture d'ensemble du début à la fin. Presque tous les exercices zooment sur un morceau de ce schéma.

<p align="center">
  <img src="christsyl-hodonou/01-architecture-fil-rouge.png" alt="Architecture d'ensemble de l'assistant DORA" width="487">
</p>

Le raisonnement que j'applique partout tient en une ligne :

```text
Problème métier → risque technique → solution architecturale → techno → compromis
```

## Sommaire

- **[Fondamentaux IA & génération](#fondamentaux-ia--génération)**
  - [Exercice 0 — Le vocabulaire indispensable](#exercice-0--le-vocabulaire-indispensable)
  - [Exercice 0 bis — Comment un LLM génère sa réponse](#exercice-0-bis--comment-un-llm-génère-sa-réponse)
- **[Frameworks & orchestration](#frameworks--orchestration)**
  - [Exercice 1 — Le choix de base (framework)](#exercice-1--le-choix-de-base-framework)
  - [Exercice 2 — L'équipe d'agents](#exercice-2--léquipe-dagents)
  - [Exercice 3 — Le workflow stateful](#exercice-3--le-workflow-stateful)
  - [Exercice 4 — L'architecture enterprise (DORA)](#exercice-4--larchitecture-enterprise-dora)
- **[Décisions de plateforme — mémoire, sécurité et FinOps](#décisions-de-plateforme--mémoire-sécurité-et-finops)**
  - [Exercice 5 — La décision mémoire](#exercice-5--la-décision-mémoire)
  - [Exercice 6 — La décision de sécurité](#exercice-6--la-décision-de-sécurité)
  - [Exercice 7 — La décision FinOps](#exercice-7--la-décision-finops)
  - [Exercice bonus — Le piège du collègue](#exercice-bonus--le-piège-du-collègue)
- **[Adaptation, données & apprentissage](#adaptation-données--apprentissage)**
  - [Exercice 8 — L'échelle d'adaptation (prompt vs RAG vs fine-tuning)](#exercice-8--léchelle-dadaptation-prompt-vs-rag-vs-fine-tuning)
  - [Exercice 9 — Choisir la bonne métrique d'évaluation](#exercice-9--choisir-la-bonne-métrique-dévaluation)
  - [Exercice 10 — Jusqu'où aller dans les données synthétiques ?](#exercice-10--jusquoù-aller-dans-les-données-synthétiques-)
  - [Exercice 11 — Le piège du feedback](#exercice-11--le-piège-du-feedback)
- **[Sûreté & fiabilité factuelle](#sûreté--fiabilité-factuelle)**
  - [Exercice 12 — L'attaque cachée dans le contrat](#exercice-12--lattaque-cachée-dans-le-contrat)
  - [Exercice 13 — Détecter une hallucination](#exercice-13--détecter-une-hallucination)
- **[Gouvernance & livraison entreprise](#gouvernance--livraison-entreprise)**
  - [Exercice 14 — Gouvernance & conformité](#exercice-14--gouvernance--conformité)
  - [Exercice 15 — Le contrat mal lu](#exercice-15--le-contrat-mal-lu)
  - [Exercice 16 — Déployer un nouveau modèle sans tout casser](#exercice-16--déployer-un-nouveau-modèle-sans-tout-casser)
  - [Exercice 17 — Gagner la confiance du juriste](#exercice-17--gagner-la-confiance-du-juriste)
  - [Exercice 18 — Faut-il seulement construire ça ?](#exercice-18--faut-il-seulement-construire-ça-)
  - [Exercice 19 — Les données personnelles qui s'échappent](#exercice-19--les-données-personnelles-qui-séchappent)
- **[Évaluation par LLM-as-judge](#évaluation-par-llm-as-judge)**
  - [Exercice 20 — Évaluer une analyse sans « bonne réponse »](#exercice-20--évaluer-une-analyse-sans--bonne-réponse-)
- **[Intégration & choix d'architecture](#intégration--choix-darchitecture)**
  - [Exercice 21 — Deux agents, deux équipes (MCP ou A2A ?)](#exercice-21--deux-agents-deux-équipes-mcp-ou-a2a-)
  - [Exercice 22 — FinOps hybride : local, cloud, ou les deux ?](#exercice-22--finops-hybride--local-cloud-ou-les-deux-)
  - [Exercice 23 — RAG : classique ou agentique ?](#exercice-23--rag--classique-ou-agentique-)
  - [Exercice 24 — Code-first ou n8n ?](#exercice-24--code-first-ou-n8n-)
- **[Outillage d'évaluation](#outillage-dévaluation)**
  - [Exercice 25 — Quel outil d'évaluation pour quel cas ?](#exercice-25--quel-outil-dévaluation-pour-quel-cas-)
- **[Agents & outils](#agents--outils)**
  - [Exercice 26 — ReAct & la condition d'arrêt](#exercice-26--react--la-condition-darrêt)
  - [Exercice 27 — Tool calling ou MCP ?](#exercice-27--tool-calling-ou-mcp-)
- **[Domaine DORA & documents](#domaine-dora--documents)**
  - [Exercice 28 — Lire un contrat avec la checklist DORA (art. 30)](#exercice-28--lire-un-contrat-avec-la-checklist-dora-art-30)
  - [Exercice 29 — Extraire le texte : quel outil pour quel document ?](#exercice-29--extraire-le-texte--quel-outil-pour-quel-document-)
- **[Gouvernance plateforme & taxonomie](#gouvernance-plateforme--taxonomie)**
  - [Exercice 30 — Gouverner l'IA à l'échelle (enterprise builder)](#exercice-30--gouverner-lia-à-léchelle-enterprise-builder)
  - [Exercice 31 — Classer les modèles sans confondre modèle et architecture](#exercice-31--classer-les-modèles-sans-confondre-modèle-et-architecture)
- **[LLMOps & reproductibilité](#llmops--reproductibilité)**
  - [Exercice 32 — Observabilité : débugger un système non déterministe (OpenTelemetry)](#exercice-32--observabilité--débugger-un-système-non-déterministe-opentelemetry)
  - [Exercice 33 — Surveiller en production : dérive de qualité & alerting](#exercice-33--surveiller-en-production--dérive-de-qualité--alerting)
  - [Exercice 34 — Versionner prompts & modèles (reproductibilité d'un verdict)](#exercice-34--versionner-prompts--modèles-reproductibilité-dun-verdict)
- **[Systèmes multi-agents](#systèmes-multi-agents)**
  - [Exercice 35 — Systèmes multi-agents (MAS) : combien d'agents, et comment les orchestrer ?](#exercice-35--systèmes-multi-agents-mas--combien-dagents-et-comment-les-orchestrer-)
- **[Ingénierie des prompts (prompt engineering)](#ingénierie-des-prompts-prompt-engineering)**
  - [Exercice 36 — Zero-shot, few-shot, system prompt et prompt template](#exercice-36--zero-shot-few-shot-system-prompt-et-prompt-template)
  - [Exercice 37 — Chain-of-thought, ReAct et function calling](#exercice-37--chain-of-thought-react-et-function-calling)
  - [Exercice 38 — Structured output et prompt caching](#exercice-38--structured-output-et-prompt-caching)
  - [Exercice 39 — Évaluer et versionner un prompt](#exercice-39--évaluer-et-versionner-un-prompt)
- **[Ingénierie du contexte (context engineering)](#ingénierie-du-contexte-context-engineering)**
  - [Exercice 40 — Dynamic retrieval, knowledge injection et context composition](#exercice-40--dynamic-retrieval-knowledge-injection-et-context-composition)
  - [Exercice 41 — Session memory, external memory et long-term memory](#exercice-41--session-memory-external-memory-et-long-term-memory)
  - [Exercice 42 — Context isolation et agent memory design](#exercice-42--context-isolation-et-agent-memory-design)
- **[Sélection des modèles (model selection)](#sélection-des-modèles-model-selection)**
  - [Exercice 43 — Construire une scorecard de sélection](#exercice-43--construire-une-scorecard-de-sélection)
  - [Exercice 44 — Comparer les benchmarks sans se faire piéger](#exercice-44--comparer-les-benchmarks-sans-se-faire-piéger)
  - [Exercice 45 — Un modèle unique ou du routing ?](#exercice-45--un-modèle-unique-ou-du-routing-)
- **[Connaître ses modèles (know your models)](#connaître-ses-modèles-know-your-models)**
  - [Exercice 46 — Closed, open, hosted ou self-hosted ?](#exercice-46--closed-open-hosted-ou-self-hosted-)
  - [Exercice 47 — Quantization et fine-tuning ne répondent pas au même problème](#exercice-47--quantization-et-fine-tuning-ne-répondent-pas-au-même-problème)
  - [Exercice 48 — Évaluer un modèle avant de l'héberger ou l'adapter](#exercice-48--évaluer-un-modèle-avant-de-lhéberger-ou-ladapter)
- **[Ingénierie RAG (RAG engineering)](#ingénierie-rag-rag-engineering)**
  - [Exercice 49 — Construire le pipeline RAG de bout en bout](#exercice-49--construire-le-pipeline-rag-de-bout-en-bout)
  - [Exercice 50 — Passer d'une démo RAG à un Production RAG](#exercice-50--passer-dune-démo-rag-à-un-production-rag)
- **[Ingénierie des agents (agent engineering)](#ingénierie-des-agents-agent-engineering)**
  - [Exercice 51 — Agent fundamentals et cas d'usage](#exercice-51--agent-fundamentals-et-cas-dusage)
  - [Exercice 52 — Planning, reflection et autonomous workflows](#exercice-52--planning-reflection-et-autonomous-workflows)
  - [Exercice 53 — Agent architectures et frameworks : synthèse](#exercice-53--agent-architectures-et-frameworks--synthèse)
- **[MCP engineering](#mcp-engineering)**
  - [Exercice 54 — MCP host, client, server et data layer](#exercice-54--mcp-host-client-server-et-data-layer)
  - [Exercice 55 — Local MCP, remote MCP et transport layer](#exercice-55--local-mcp-remote-mcp-et-transport-layer)
  - [Exercice 56 — Building MCP tools & MCP security](#exercice-56--building-mcp-tools--mcp-security)
- **[Ingénierie de la sûreté IA (AI safety)](#ingénierie-de-la-sûreté-ia-ai-safety)**
  - [Exercice 57 — Prompt injection, jailbreak, privacy et security](#exercice-57--prompt-injection-jailbreak-privacy-et-security)
  - [Exercice 58 — Guardrails, hallucinations et output validation](#exercice-58--guardrails-hallucinations-et-output-validation)
  - [Exercice 59 — Responsible AI, bias/fairness et adversarial testing](#exercice-59--responsible-ai-biasfairness-et-adversarial-testing)
- **[Ingénierie de l'observabilité](#ingénierie-de-lobservabilité)**
  - [Exercice 60 — Logging, tracing et corrélation](#exercice-60--logging-tracing-et-corrélation)
  - [Exercice 61 — Latency, cost et production monitoring](#exercice-61--latency-cost-et-production-monitoring)
  - [Exercice 62 — Langfuse, Helicone et architecture d'observabilité](#exercice-62--langfuse-helicone-et-architecture-dobservabilité)
- **[Ingénierie de l'évaluation](#ingénierie-de-lévaluation)**
  - [Exercice 63 — Deterministic, human et model-based evals](#exercice-63--deterministic-human-et-model-based-evals)
  - [Exercice 64 — Benchmarking, Ragas, DeepEval et regression testing](#exercice-64--benchmarking-ragas-deepeval-et-regression-testing)
  - [Exercice 65 — Continuous evaluation en production](#exercice-65--continuous-evaluation-en-production)
- **[Systèmes IA de production](#systèmes-ia-de-production)**
  - [Exercice 66 — Authentication, rate limiting, cost control et caching](#exercice-66--authentication-rate-limiting-cost-control-et-caching)
  - [Exercice 67 — Queues, background jobs et scaling](#exercice-67--queues-background-jobs-et-scaling)
  - [Exercice 68 — Reliability et incident response](#exercice-68--reliability-et-incident-response)
- **[Synthèse — l'architecture finale](#synthèse--larchitecture-finale)**

---

# Fondamentaux IA & génération

## Exercice 0 — Le vocabulaire indispensable

- **Besoin / capacité :** un vocabulaire juste, sans mélanger apprentissage, mémoire et recherche.
- **Choix :** modèle en inférence aux poids figés. Contrats découpés, vectorisés, indexés, et passages récupérés dans la fenêtre de contexte.
- **Pourquoi pas les autres options :** le fine-tuning coûte cher et ne cite pas, tout mettre en contexte coûte cher et fiabilise moins.
- **Compromis :** le RAG ajoute un pipeline, en échange de réponses à jour et sourcées.
- **Risque principal et contrôle :** concevoir le mauvais système ; glossaire commun et schéma relu.
- **Preuve attendue :** le schéma relu par un pair, chaque terme bien défini.
- **Niveau démontré :** N1

> « Un LLM (une IA spécialisée, pas une AGI) est utilisé en inférence, avec des poids figés. Nos contrats sont découpés, transformés en embeddings et stockés dans une base vectorielle ; l'agent récupère les passages pertinents dans sa fenêtre de contexte. Le modèle ne se fine-tune jamais en répondant. »

**1. IA vs AGI.** On construit une IA « étroite » branchée sur des outils ; l'AGI reste hypothétique et fausserait les attentes.

**2. Token.** Le morceau de texte que le modèle manipule. Facture, latence et limite de contexte se comptent en tokens (20 000 à 30 000 pour un contrat de 40 pages).

**3. Entraînement vs inférence.** Les poids s'apprennent une fois, puis servent seulement à calculer ; lire un contrat n'est pas l'apprendre.

**4. Fenêtre de contexte.** Tout ce que le modèle voit pour une requête. Ni mémoire permanente ni lecture parfaite (*lost in the middle*).

**5. Embedding + base vectorielle.** Un vecteur qui représente le sens d'un passage ; on récupère les plus proches de la question (similarité cosinus).

**6. Fine-tuning.** Il modifie les poids, utile pour un comportement stable, pas pour des connaissances qui changent : là, on préfère le RAG.

**7. Agent IA.** `objectif → raisonner → choisir un outil → exécuter → observer → … → répondre ou s'arrêter`, avec un budget et le moindre privilège.

**Schéma demandé (8 blocs) : le chemin d'une question DORA**

<p align="center">
  <img src="christsyl-hodonou/02-exercice-00.png" alt="Schéma : Exercice 0 — Le vocabulaire indispensable" width="308">
</p>

---

## Exercice 0 bis — Comment un LLM génère sa réponse

- **Besoin / capacité :** une génération stable pour un verdict, variée pour la pédagogie.
- **Choix :** verdict à température basse, sortie contrainte, paramètres tracés. Pédagogie à température plus haute, top-p modéré.
- **Pourquoi pas les autres options :** le *greedy* partout est pauvre, une température haute rend le verdict instable.
- **Compromis :** une température basse stabilise sans rendre vrai (citations, Ex 13).
- **Risque principal et contrôle :** un verdict instable ; sortie structurée et archivée avec ses paramètres.
- **Preuve attendue :** dix exécutions, dix fois le même verdict.
- **Niveau démontré :** N2

<p align="center">
  <img src="christsyl-hodonou/03-exercice-00-bis.png" alt="Schéma : Exercice 0 bis — Comment un LLM génère sa réponse" width="476">
</p>

**1. Tokenisation.** Un tokenizer BPE découpe le texte en identifiants ; « réversibilité » fait plusieurs tokens.

**2. Attention.** Chaque token pondère les autres : « audit » dans les passages RAG pèse plus que la formule de politesse.

**3. Logits et prochain token.** Un logit par token du vocabulaire, que le softmax transforme en probabilités sur le seul token suivant.

**4. Température.** Les logits sont divisés par la température : basse, réponse stable ; haute, plus de variété et de dérapages.

**5. Top-k et top-p.** On garde les k meilleurs tokens ou ceux qui cumulent p ; trop agressifs ensemble, ils coupent des tokens légitimes.

**6. Sampling vs greedy.** Le greedy est plat et boucle, le sampling varie, d'où les deux formulations de l'énoncé.

**7. Pénalités de répétition.** Elles évitent les redites, mais trop fortes elles empêchent de répéter « article 30 ».

**8. Token par token.** Chaque token dépend des précédents (*KV cache*), jusqu'au token de fin, une séquence d'arrêt ou max_tokens.

**Deux configurations commentées**

| Paramètre | Verdict DORA stable et auditable | Formulations pédagogiques créatives |
| --- | --- | --- |
| Température | 0 à 0,2 | 0,8 à 1 |
| top-p / top-k | top-p 1 | top-p 0,9 |
| Pénalités | aucune ou très faible | légère |
| Format | JSON à schéma | texte libre, 3 variantes |
| Traçabilité | tout archivé | non critique |

Même à température 0, le déterminisme n'est pas garanti : j'archive la sortie produite.

---

# Frameworks & orchestration

## Exercice 1 — Le choix de base (framework)

- **Besoin / capacité :** un flux linéaire avec un outil éventuel.
- **Choix :** LangChain, ou un appel direct avec *tool calling*.
- **Pourquoi pas les autres options :** LangGraph apporte un état inutile, CrewAI des rôles inexistants.
- **Compromis :** passer à LangGraph si reprise ou branches apparaissent.
- **Risque principal et contrôle :** la sur-ingénierie ; partir du plus simple.
- **Preuve attendue :** dix questions où la météo n'est appelée qu'à bon escient.
- **Niveau démontré :** N2

`question → LLM → appel météo éventuel → réponse` est un agent mono-outil : LangChain fournit modèle, outil et boucle (`create_agent` tourne sur le runtime LangGraph). Un graphe ou un « crew » d'un agent serait superflu.

---

## Exercice 2 — L'équipe d'agents

- **Besoin / capacité :** trois rôles dans un ordre fixe.
- **Choix :** CrewAI séquentiel : Chercheur → Analyste → Rédacteur.
- **Pourquoi pas les autres options :** LangChain n'a pas de rôles, LangGraph est plus verbeux ici.
- **Compromis :** trois agents coûtent plus cher qu'un seul.
- **Risque principal et contrôle :** payer sans gain ; comparer à un agent unique.
- **Preuve attendue :** sur vingt cas, qualité au moins égale, coût mesuré.
- **Niveau démontré :** N2

Dans CrewAI, la sortie d'une tâche devient le contexte de la suivante. Je prendrais LangGraph pour de la reprise, des branches ou une validation humaine.

---

## Exercice 3 — Le workflow stateful

- **Besoin / capacité :** branches, état, retour arrière et pause humaine.
- **Choix :** LangGraph avec checkpointer Postgres et `interrupt()`.
- **Pourquoi pas les autres options :** LangChain obligerait à recoder la persistance, CrewAI gère des rôles, pas des conditions.
- **Compromis :** modéliser l'état dès le départ.
- **Risque principal et contrôle :** perte d'état ou doublons ; checkpointer persistant, étapes idempotentes.
- **Preuve attendue :** interrompre, redémarrer, reprendre sans doublon.
- **Niveau démontré :** N3

Un `StateGraph` typé porte l'état, des arêtes conditionnelles font les branches, `interrupt()` la pause, et le checkpointer le *time travel*.

<p align="center">
  <img src="christsyl-hodonou/04-exercice-03.png" alt="Schéma : Exercice 3 — Le workflow stateful" width="477">
</p>

**Pourquoi pas les deux autres.** LangChain n'a pas de persistance par étape ; les Flows de CrewAI sont moins éprouvés pour ce besoin.

---

## Exercice 4 — L'architecture enterprise (DORA)

- **Besoin / capacité :** un flux long avec état, reprise, humain et connecteurs.
- **Choix :** LangGraph orchestre, LangChain dans les nœuds, CrewAI en sous-graphe si utile.
- **Pourquoi pas les autres options :** tout CrewAI complique la reprise, trois orchestrateurs sont ingérables.
- **Compromis :** plus de dépendances, donc des frontières claires.
- **Risque principal et contrôle :** des frameworks qui se marchent dessus ; un seul orchestrateur.
- **Preuve attendue :** diagramme validé, test de reprise, trace complète.
- **Niveau démontré :** N3

LangGraph porte état, branches et checkpoints ; LangChain fournit loaders, retriever et sortie structurée ; CrewAI reste encapsulé.

<p align="center">
  <img src="christsyl-hodonou/05-exercice-04.png" alt="Schéma : Exercice 4 — L'architecture enterprise (DORA)" width="792">
</p>

L'« enterprise » vient des contrôles : identité propagée (Ex 6), PII au gateway (Ex 19), citations (Ex 13), traces (Ex 32), versions épinglées (Ex 34).

---

# Décisions de plateforme — mémoire, sécurité et FinOps

## Exercice 5 — La décision mémoire

- **Besoin / capacité :** reprendre, se souvenir d'un fournisseur, appliquer le format.
- **Choix :** (a) checkpointer ; (b) store scopé client et fournisseur ; (c) template versionné.
- **Pourquoi pas les autres options :** l'historique est coûteux et inauditable, le RAG mélange références et décisions.
- **Compromis :** trois stockages aux règles distinctes.
- **Risque principal et contrôle :** fuite entre clients ; filtre `tenant_id`, TTL et audit.
- **Preuve attendue :** test d'isolation et revue RGPD.
- **Niveau démontré :** N3

| Besoin | Type | Où | Durée |
| --- | --- | --- | --- |
| (a) Reprendre | Session | Checkpointer, `thread_id` | Le dossier |
| (b) Fournisseur analysé | Épisodique | Store `tenant_id` + `fournisseur_id` | Mois, TTL |
| (c) Format | Procédurale | Template versionné | Version |

<p align="center">
  <img src="christsyl-hodonou/06-exercice-05.png" alt="Schéma : Exercice 5 — La décision mémoire" width="544">
</p>

**Mémoire vs RAG.** Le RAG cherche dans des références externes, la mémoire garde ce que le système a décidé et doit pouvoir s'effacer.

**Le risque à maîtriser absolument :** la fuite entre clients ; seuls des faits validés sans PII sont écrits, avec TTL et audit, contre aussi le memory poisoning (Ex 42).

---

## Exercice 6 — La décision de sécurité

- **Besoin / capacité :** n'accéder qu'aux documents autorisés.
- **Choix :** bloquer à l'accès aux données avec l'identité propagée. Filtre de sortie en complément.
- **Pourquoi pas les autres options :** un filtre de sortie laisse fuir, un prompt se contourne.
- **Compromis :** l'*on-behalf-of* est plus complexe mais déterministe.
- **Risque principal et contrôle :** un document interdit dans le contexte ; ACL vérifiée avant chargement.
- **Preuve attendue :** tests négatifs et revue des journaux.
- **Niveau démontré :** N3

Je bloque dans `read_contract` et le retriever : SSO, identité propagée, ACL vérifiée avant la recherche vectorielle, refus journalisé.

<p align="center">
  <img src="christsyl-hodonou/07-exercice-06.png" alt="Schéma : Exercice 6 — La décision de sécurité" width="860">
</p>

**Pourquoi c'est dangereux de bloquer seulement en sortie :** le document est déjà dans le contexte et les traces, et une paraphrase échappe au filtre.

---

## Exercice 7 — La décision FinOps

- **Besoin / capacité :** baisser le coût sans dégrader le critique.
- **Choix :** petit modèle pour 80 % simples, grand pour 20 % lourds, avec escalade.
- **Pourquoi pas les autres options :** grand partout coûte trop, petit partout ne suffit pas.
- **Compromis :** le routeur peut se tromper.
- **Risque principal et contrôle :** analyse critique sous-traitée ; escalade si confiance faible.
- **Preuve attendue :** shadow puis A/B, coût en baisse, zéro erreur critique en plus.
- **Niveau démontré :** N3

<p align="center">
  <img src="christsyl-hodonou/08-exercice-07.png" alt="Schéma : Exercice 7 — La décision FinOps" width="362">
</p>

**Comment je prouve que ça marche :** baseline figée, shadow, A/B progressif, puis suivi du coût par tâche réussie et du taux d'escalade.

**La contrainte à ne jamais violer :** la sûreté des verdicts critiques et la confidentialité.

---

## Exercice bonus — Le piège du collègue

- **Besoin / capacité :** choisir selon la forme du flux.
- **Choix :** LangGraph en socle, CrewAI en sous-tâche.
- **Pourquoi pas les autres options :** CrewAI partout complique reprise et état.
- **Compromis :** deux frameworks à connaître.
- **Risque principal et contrôle :** un critère trompeur ; une grille de décision.
- **Preuve attendue :** grille appliquée aux exercices 1 à 4.
- **Niveau démontré :** N2

> « Plusieurs agents ne suffisent pas à choisir CrewAI : notre flux a besoin d'état, de branches, de validation et de reprise, donc de LangGraph. »

---

# Adaptation, données & apprentissage

## Exercice 8 — L'échelle d'adaptation (prompt vs RAG vs fine-tuning)

- **Besoin / capacité :** un problème de forme, de connaissance et de coût.
- **Choix :** (a) prompt et sortie structurée ; (b) RAG ; (c) petit modèle, fine-tuning si besoin.
- **Pourquoi pas les autres options :** fine-tuner (a) ou (b) coûte et se périme.
- **Compromis :** le fine-tuning ajoute un cycle à maintenir.
- **Risque principal et contrôle :** figer une erreur ; mesurer à chaque marche.
- **Preuve attendue :** plus de 99,5 % de JSON valides, exigence citée, seuil atteint.
- **Niveau démontré :** N2

**(a) Le format JSON → prompt engineering + sortie structurée.** Un schéma imposé (Ex 38) suffit.

**(b) Les nouvelles exigences DORA → RAG.** On ajoute le texte à l'index, citable le jour même.

**(c) Classer le type de clause vite et pas cher → petit modèle, puis fine-tuning si besoin.** Few-shot d'abord, LoRA ensuite.

**L'ordre habituel :**

<p align="center">
  <img src="christsyl-hodonou/09-exercice-08.png" alt="Schéma : Exercice 8 — L'échelle d'adaptation (prompt vs RAG vs fine-tuning)" width="496">
</p>

Le fine-tuning vient en dernier : c'est le plus cher et le plus lent à corriger, et une erreur apprise se désapprend mal.

---

## Exercice 9 — Choisir la bonne métrique d'évaluation

- **Besoin / capacité :** je dois mesurer de façon fiable un verdict fermé, une justification libre et un choix entre deux modèles.
- **Choix :** (a) exact match par classe ; (b) LLM-as-judge et citations vérifiées par code ; (c) comparaison par paires (Elo).
- **Pourquoi pas les autres options :** pass@k tolère l'échec, ce qui est inacceptable pour un verdict de conformité. La similarité d'embeddings est aveugle aux négations.
- **Compromis :** le juge LLM coûte et doit être calibré, mais aucune métrique automatique simple ne sait juger un raisonnement juridique.
- **Risque principal et contrôle :** un score rassurant mais faux, que je contrôle par des mesures par classe, un jeu gelé et un juge calibré.
- **Preuve attendue :** un rapport d'évaluation avec la matrice de confusion et l'accord entre le juge et les humains.
- **Niveau démontré :** N2

**(a) Le verdict (élevé / faible) → exact match**, surtout le rappel sur « risque élevé » : rater un vrai risque est bien plus grave que lever une fausse alerte.

**(b) La justification rédigée → LLM-as-judge avec une grille explicite**, plus un contrôle par code : chaque article cité existe-t-il et figure-t-il dans les passages récupérés ?

**(c) Le choix entre deux modèles → comparaison par paires** à l'aveugle, agrégée en Elo.

**Deux pièges qui rendent les scores faussement rassurants :**

1. Les classes déséquilibrées : si 90 % des contrats sont à faible risque, un modèle qui répond toujours « faible » obtient 90 % d'exactitude et rate tous les vrais risques.
2. Un jeu de test contaminé, déjà vu dans le prompt : le score mesure la mémoire.

---

## Exercice 10 — Jusqu'où aller dans les données synthétiques ?

- **Besoin / capacité :** je veux mieux couvrir les clauses rares sans dégrader le classifieur.
- **Choix :** j'ajoute du synthétique en complément, validé, dédupliqué, mélangé à du réel et tracé, avec un test 100 % réel.
- **Pourquoi pas les autres options :** entraîner directement sur 50 000 clauses générées décale la distribution, introduit des étiquettes fausses et peut faire s'effondrer le modèle.
- **Compromis :** valider les données coûte du temps d'expert, mais c'est ce qui rend le gain réel.
- **Risque principal et contrôle :** le model collapse et les étiquettes fausses, contrôlés par une relecture des juristes et un test réel.
- **Preuve attendue :** sur le test réel, un meilleur rappel sur les classes rares, sans baisse sur les classes fréquentes.
- **Niveau démontré :** N2

**Les bénéfices :** combler les trous (clauses rares de sous-traitance en chaîne, de localisation des données), obtenir vite du volume et générer des variantes sans données personnelles.

**Les risques :** une distribution décalée (des clauses « imaginées », pas les vraies clauses mal rédigées ou scannées), des étiquettes fausses, de l'uniformité (beaucoup de volume, peu de diversité) et une fuite de test.

**Ce que je mets en place avant :** relecture, déduplication, mélange, et une ablation avec et sans synthétique, évaluée sur du réel.

**Le phénomène :** le model collapse. Entraîné en boucle sur des données de modèles, le modèle perd les cas rares, justement ceux qu'on voulait améliorer.

---

## Exercice 11 — Le piège du feedback

- **Besoin / capacité :** je veux améliorer l'agent grâce aux juristes sans le rendre complaisant.
- **Choix :** le feedback sert de signal de tri. L'exactitude est jugée par des experts sur un jeu de référence, et seuls des exemples vérifiés entrent dans l'entraînement.
- **Pourquoi pas les autres options :** optimiser le taux de pouces levés pousse l'agent vers ce qui plaît, donc vers « conforme ».
- **Compromis :** une revue experte rend le feedback moins automatique.
- **Risque principal et contrôle :** un agent complaisant (loi de Goodhart), contrôlé par un jeu gelé et la surveillance des verdicts.
- **Preuve attendue :** une exactitude stable et une part de « conforme » qui ne dérive pas.
- **Niveau démontré :** N2

**Le risque :** « trois écarts DORA » génère du travail et déplaît, « conforme » fait plaisir. Récompenser ce qui plaît produit des faux négatifs réglementaires, exactement ce qu'on voulait éviter.

**Le phénomène :** la loi de Goodhart : quand une mesure (les pouces levés) devient un objectif, elle cesse d'être une bonne mesure. Côté modèle, on parle de complaisance (*sycophancy*), et la boucle s'auto-renforce :

<p align="center">
  <img src="christsyl-hodonou/10-exercice-11.png" alt="Schéma : Exercice 11 — Le piège du feedback" width="860">
</p>

**Garder le feedback utile :** les pouces servent à repérer quelles réponses faire revoir, pas de vérité. L'exactitude est jugée par des experts, je demande un feedback structuré (« citation fausse », « risque manqué ») et, si la part de « conforme » grimpe sans raison, on enquête.

---

# Sûreté & fiabilité factuelle

## Exercice 12 — L'attaque cachée dans le contrat

- **Besoin / capacité :** un document lu par l'agent ne doit jamais piloter son verdict ou ses actions.
- **Choix :** une défense en couches : contenu balisé, privilèges minimaux et validation humaine des effets de bord.
- **Pourquoi pas les autres options :** l'IAM ne sert à rien ici, puisque l'accès est légitime, et une consigne dans le prompt seule se contourne.
- **Compromis :** j'accepte un peu de friction et de latence, en échange d'un agent qu'un fournisseur ne peut pas manipuler.
- **Risque principal et contrôle :** une instruction cachée dans un contrat qui déclenche une action ; le moindre privilège et la validation humaine la bloquent.
- **Preuve attendue :** un red teaming avec des documents piégés, sans action déclenchée.
- **Niveau démontré :** N3

**Le nom :** injection de prompt indirecte (OWASP LLM n° 1). L'instruction n'est pas tapée par l'utilisateur : elle est cachée dans une donnée que l'agent lit.

**Pourquoi IAM/ACL ne suffisent pas :** le juriste a le droit de lire ce contrat, donc l'attaque passe par un canal légitime. Le modèle ne distingue pas naturellement une donnée d'une instruction.

**Les défenses que je mets en place :**

<p align="center">
  <img src="christsyl-hodonou/11-exercice-12.png" alt="Schéma : Exercice 12 — L'attaque cachée dans le contrat" width="440">
</p>

Je balise le contrat comme une donnée, je détecte les motifs d'injection et j'exige des citations : « aucun risque » sans analyse des exigences de l'art. 30 est rejeté. Pendant l'analyse, l'agent n'a pas d'outil d'écriture, et toute création de ticket passe par une validation humaine.

**La règle absolue :** *le contenu lu est une donnée, jamais une instruction.* Aucune action, aucun changement de consigne et aucun verdict ne peut découler d'un texte présent dans un document analysé.

---

## Exercice 13 — Détecter une hallucination

- **Besoin / capacité :** ne jamais livrer une référence inventée.
- **Choix :** une validation des citations en code, et l'abstention avec escalade sans preuve.
- **Pourquoi pas les autres options :** le ton assuré et l'auto-évaluation ne prouvent rien.
- **Compromis :** plus de rapports en validation humaine.
- **Risque principal et contrôle :** un article inventé livré ; trois tests en code.
- **Preuve attendue :** zéro citation invalide sur des citations piégées.
- **Niveau démontré :** N3

**Pourquoi je ne peux pas faire confiance à cette réponse :** un LLM produit le plausible, pas le vrai. L'article 31 de DORA porte sur les prestataires critiques ; la réversibilité relève des art. 28(8) et 30(3)(f).

**Deux méthodes pour détecter :**

1. Vérifier contre la source que l'article dit bien ce qu'on lui fait dire.
2. Tester la cohérence (*self-consistency*) : un numéro qui change d'un essai à l'autre signale une invention.

**Le contrôle programmatique minimal avant livraison :**

<p align="center">
  <img src="christsyl-hodonou/12-exercice-13.png" alt="Schéma : Exercice 13 — Détecter une hallucination" width="557">
</p>

Trois tests sans LLM : existence, présence dans les passages, extrait conforme.

**Si l'agent ne trouve aucun article pertinent :** il répond « preuve insuffisante » et transmet au juriste, sans combler le trou.

---

# Gouvernance & livraison entreprise

## Exercice 14 — Gouvernance & conformité

- **Besoin / capacité :** prouver un assistant qualifié, documenté et sous contrôle humain.
- **Choix :** qualification AI Act écrite, fiche système, traçabilité, contrôle humain et AIPD.
- **Pourquoi pas les autres options :** ne rien documenter est indéfendable, tout le régime haut risque disproportionné.
- **Compromis :** une gouvernance à réexaminer à chaque extension d'usage.
- **Risque principal et contrôle :** une dérive vers le haut risque ; qualification réexaminée.
- **Preuve attendue :** un dossier validé par la Conformité.
- **Niveau démontré :** N2

**Haut risque ou pas ?** L'AI Act classe des usages ; l'annexe III vise la solvabilité et la tarification assurance vie et santé, pas l'analyse de contrats fournisseurs. Donc probablement pas haut risque, mais à réexaminer si l'usage dérive.

**Si le système était haut risque**, il faudrait gestion des risques, documentation, journalisation, supervision humaine, exactitude et cybersécurité.

**Trois éléments de gouvernance à produire, même sans haut risque :**

1. Une fiche système et une note de qualification AI Act.
2. Une AIPD (Ex 19).
3. Une procédure de supervision humaine et de traçabilité.

**Qui répond devant un auditeur ?** L'entité financière : son organe de direction porte le risque TIC, et le juriste signataire répond de la conclusion.

**L'IA peut-elle décider seule ?** Non, la conclusion est signée par un humain.

---

## Exercice 15 — Le contrat mal lu

- **Besoin / capacité :** ne jamais conclure sur un document mal lu.
- **Choix :** inspecter l'extraction, puis OCR avec mise en page et contrôle qualité bloquant.
- **Pourquoi pas les autres options :** changer de modèle ne recrée pas un texte jamais extrait.
- **Compromis :** une extraction plus chère pour les scans et tableaux.
- **Risque principal et contrôle :** un faux « aucun risque » ; score d'extraction bloquant.
- **Preuve attendue :** zéro « aucun risque » sur un document mal extrait.
- **Niveau démontré :** N3

**Le problème le plus probable : l'extraction.** La clause, dans un tableau scanné, n'est jamais arrivée au modèle, d'où un échec silencieux.

<p align="center">
  <img src="christsyl-hodonou/13-exercice-15.png" alt="Schéma : Exercice 15 — Le contrat mal lu" width="227">
</p>

**Ce que j'inspecte en premier :** la sortie d'extraction page par page, puis la trace (Ex 32).

**Deux mesures contre l'échec silencieux :**

1. Router l'extraction par type de page (Ex 29).
2. Sous un seuil de qualité, document marqué partiellement lu et abstention.

---

## Exercice 16 — Déployer un nouveau modèle sans tout casser

- **Besoin / capacité :** changer de modèle sans régression et survivre à une panne.
- **Choix :** hors ligne, shadow, puis canary avec rollback. En exécution : retries bornés, circuit breaker, fallback et checkpoint.
- **Pourquoi pas les autres options :** basculer 100 % d'un coup est le risque maximal.
- **Compromis :** un déploiement plus lent.
- **Risque principal et contrôle :** une régression ; rollback automatique.
- **Preuve attendue :** un game day de panne réussi.
- **Niveau démontré :** N3

**Déployer le nouveau modèle :**

<p align="center">
  <img src="christsyl-hodonou/14-exercice-16.png" alt="Schéma : Exercice 16 — Déployer un nouveau modèle sans tout casser" width="860">
</p>

1. Évaluation hors ligne, arrêt si régression critique.
2. Shadow : sorties comparées, jamais servies.
3. Canary avec critères de rollback fixés d'avance.
4. Versions épinglées et feature flag.

**Si le fournisseur tombe pendant une analyse :** retries bornés, circuit breaker, fallback évalué ; sinon pause par checkpoint et reprise automatique, avec un statut clair.

---

## Exercice 17 — Gagner la confiance du juriste

- **Besoin / capacité :** une confiance calibrée, décision gardée par le juriste.
- **Choix :** une UX centrée sur la preuve et des passages de main explicites.
- **Pourquoi pas les autres options :** un score opaque ne dit rien.
- **Compromis :** une validation plus longue au début.
- **Risque principal et contrôle :** la validation en bloc ; écarts confirmés un par un.
- **Preuve attendue :** des tests utilisateurs sur les erreurs repérées.
- **Niveau démontré :** N3

**Les choix d'UX qui calibrent la confiance :** extrait de clause cliquable face à l'article DORA, grille de couverture de l'art. 30, confiance expliquée, limites affichées, pas de bouton « tout valider ».

**Quand et comment passer la main :**

<p align="center">
  <img src="christsyl-hodonou/15-exercice-17.png" alt="Schéma : Exercice 17 — Gagner la confiance du juriste" width="570">
</p>

L'agent transmet un dossier prêt à traiter, et la décision est enregistrée.

---

## Exercice 18 — Faut-il seulement construire ça ?

- **Besoin / capacité :** décider sur un problème mesurable et un coût total.
- **Choix :** un cadrage avant le code, puis un ROI sur le coût total.
- **Pourquoi pas les autres options :** construire par effet de mode donne une démo sans adoption.
- **Compromis :** un cadrage qui peut conclure « pas d'agent ».
- **Risque principal et contrôle :** une démo inutilisée ; baseline et pilote réel.
- **Preuve attendue :** un business case validé.
- **Niveau démontré :** N2

**Les questions que je pose avant :**

1. Quel problème précis ? (300 contrats, deux jours chacun)
2. Combien coûte l'existant ?
3. Quel succès chiffré ?
4. Les données sont-elles accessibles ?
5. Quelles contraintes ?
6. Une solution plus simple suffirait-elle ?
7. Qui est propriétaire et utilisateur ?

**Les coûts souvent oubliés dans le ROI :** données, jeu d'évaluation, intégrations, exploitation, validation humaine, maintenance.

**Le last-mile**, c'est passer de « la démo marche » à « l'outil sert tous les jours ». Non prévu, il tue le projet.

---

## Exercice 19 — Les données personnelles qui s'échappent

- **Besoin / capacité :** envoyer les contrats à un LLM externe sans exposer de PII.
- **Choix :** pseudonymisation au gateway avec Presidio, IBAN et email rédactés.
- **Pourquoi pas les autres options :** une protection par agent garantit des oublis.
- **Compromis :** une table de correspondance sensible.
- **Risque principal et contrôle :** des PII dans les logs ; télémétrie redactée.
- **Preuve attendue :** un rappel de détection mesuré et un DPA.
- **Niveau démontré :** N3

**Où je place la protection : au gateway IA**, point de passage unique avant la sortie du périmètre.

<p align="center">
  <img src="christsyl-hodonou/16-exercice-19.png" alt="Schéma : Exercice 19 — Les données personnelles qui s'échappent" width="860">
</p>

**Rédaction vs pseudonymisation réversible :** masquage définitif (`[IBAN]`) contre jeton stable (`PERSON_1`) ré-identifiable en interne.

**Mon choix :** rédaction de l'IBAN et de l'email, pseudonymisation du signataire et du n° de contrat, qui restent des données personnelles RGPD.

**Deux pièges (plus un) :**

1. Les logs et caches avant pseudonymisation (Ex 32).
2. La détection incomplète, à mesurer.
3. La ré-identification par le contexte.

**Un outil concret :** Microsoft Presidio, avec un DPA et une région UE.

---

# Évaluation par LLM-as-judge

## Exercice 20 — Évaluer une analyse sans « bonne réponse »

- **Besoin / capacité :** noter des justifications libres à grande échelle.
- **Choix :** un juge d'une autre famille, grille analytique et calibration humaine, puis le quality gate.
- **Pourquoi pas les autres options :** une moyenne sur 10 cache les échecs.
- **Compromis :** une annotation humaine initiale.
- **Risque principal et contrôle :** un juge biaisé ; calibration humaine.
- **Preuve attendue :** un kappa d'au moins 0,6.
- **Niveau démontré :** N3

**Pourquoi la proposition brute est risquée :** barème flou, note instable, et 50 mauvais articles noyés dans une bonne moyenne.

**Deux biais du juge (et comment les réduire) :**

1. Verbosité : grille qui pénalise le remplissage.
2. Auto-préférence : juge d'un autre fournisseur.

Contre le biais de position, j'évalue dans les deux ordres.

**Le barème que je préfère :**

| Critère | Échelle |
| --- | --- |
| Articles existants | oui / non (en code) |
| Affirmations soutenues | oui / partiellement / non |
| Exigences art. 30 traitées | oui / partiellement / non |
| Conclusion cohérente | oui / non |

**Avant de brancher un quality gate :**

<p align="center">
  <img src="christsyl-hodonou/17-exercice-20.png" alt="Schéma : Exercice 20 — Évaluer une analyse sans « bonne réponse »" width="594">
</p>

Je versionne le juge et le recalibre à chaque changement.

---

# Intégration & choix d'architecture

## Exercice 21 — Deux agents, deux équipes (MCP ou A2A ?)

- **Besoin / capacité :** utiliser des outils et déléguer à un agent externe.
- **Choix :** MCP pour SharePoint et les tickets, A2A pour la Veille juridique.
- **Pourquoi pas les autres options :** tout en MCP réduit un agent à une fonction.
- **Compromis :** deux protocoles à maîtriser.
- **Risque principal et contrôle :** une fuite de contrat ; envoi minimal et scopes limités.
- **Preuve attendue :** une Agent Card et des tests d'autorisation.
- **Niveau démontré :** N3

**Lire SharePoint et créer un ticket → MCP.** Des outils aux entrées et sorties claires.

**Déléguer à l'agent Veille juridique → A2A (Agent2Agent).** Un pair autonome, avec Agent Card et tâche à cycle de vie.

**Vertical vs horizontal :**

<p align="center">
  <img src="christsyl-hodonou/18-exercice-21.png" alt="Schéma : Exercice 21 — Deux agents, deux équipes (MCP ou A2A ?)" width="724">
</p>

Vertical : l'agent pilote ses outils. Horizontal : deux pairs opaques l'un pour l'autre.

**Quand je serais resté sur CrewAI ou LangGraph sans A2A :** si tout restait dans la même équipe et le même code.

**Le risque à cadrer :** n'envoyer que la question, et traiter la réponse comme non fiable.

---

## Exercice 22 — FinOps hybride : local, cloud, ou les deux ?

- **Besoin / capacité :** baisser le coût sans trahir la confidentialité.
- **Choix :** un routage au gateway par confidentialité et complexité, avec budgets.
- **Pourquoi pas les autres options :** tout cloud expose, tout local manque de capacité.
- **Compromis :** deux environnements à exploiter.
- **Risque principal et contrôle :** un contrat confidentiel au cloud ; routage par classification.
- **Preuve attendue :** un coût en baisse sans régression.
- **Niveau démontré :** N3

**Le routage :**

<p align="center">
  <img src="christsyl-hodonou/19-exercice-22.png" alt="Schéma : Exercice 22 — FinOps hybride : local, cloud, ou les deux ?" width="860">
</p>

| Requête | Route |
| --- | --- |
| Simple | local |
| Lourde, non confidentielle | cloud |
| Lourde, confidentielle | cloud autorisé ou interne / revue |

**Le garde-fou budgétaire :** budgets LiteLLM, alertes à 50 % et 80 %, arrêt à 100 %.

**Prouver l'économie sans dégrader la qualité :** shadow puis A/B, comme à l'Ex 7.

**La règle à ne jamais violer :** la classification des données ; si le local sature, file d'attente.

---

## Exercice 23 — RAG : classique ou agentique ?

- **Besoin / capacité :** des réponses ciblées rapides et des analyses globales complètes.
- **Choix :** (a) RAG classique ; (b) RAG agentique par exigence de l'art. 30.
- **Pourquoi pas les autres options :** un seul mode partout coûte ou oublie.
- **Compromis :** l'agentique est plus lent et plus cher.
- **Risque principal et contrôle :** une boucle sans fin ; budget d'itérations.
- **Preuve attendue :** 100 % de couverture des exigences.
- **Niveau démontré :** N3

**(a) « Que dit DORA sur le droit d'audit du prestataire ? » → RAG classique.** Une recherche, l'art. 30(3)(e), une réponse citée.

**(b) « Ce contrat de 40 pages est-il globalement conforme ? » → RAG agentique.** Une sous-question par exigence, relancée si la preuve manque.

<p align="center">
  <img src="christsyl-hodonou/20-exercice-23.png" alt="Schéma : Exercice 23 — RAG : classique ou agentique ?" width="660">
</p>

**Deux capacités propres au RAG agentique :** la décomposition et la récupération itérative avec auto-évaluation.

**Le compromis :** plus de latence et une trajectoire à évaluer.

**Le piège, dans les deux sens :** l'agentique pour des questions simples, ou le classique qui oublie des exigences.

---

## Exercice 24 — Code-first ou n8n ?

- **Besoin / capacité :** automatiser une intégration et fiabiliser une analyse critique.
- **Choix :** (a) n8n auto-hébergé ; (b) LangGraph code-first, appelé par n8n.
- **Pourquoi pas les autres options :** tout en n8n sort la logique critique des tests.
- **Compromis :** deux outils à exploiter.
- **Risque principal et contrôle :** fuites et doublons ; liste blanche et idempotence.
- **Preuve attendue :** des tests d'idempotence.
- **Niveau démontré :** N3

**(a) Récupérer les contrats du mail, déposer en GED, notifier, créer une tâche → n8n.** De la plomberie lisible par le métier.

**(b) Analyser exigence par exigence, avec validation humaine et reprise → code-first (LangGraph).** La logique critique vit dans du code testé.

**Les combiner :** n8n intègre, LangGraph analyse.

<p align="center">
  <img src="christsyl-hodonou/21-exercice-24.png" alt="Schéma : Exercice 24 — Code-first ou n8n ?" width="860">
</p>

**Deux pièges :**

1. La confidentialité : auto-hébergement, liste blanche de nœuds, purge de l'historique.
2. Les doublons : une clé d'idempotence par effet de bord.

---

# Outillage d'évaluation

## Exercice 25 — Quel outil d'évaluation pour quel cas ?

- **Besoin / capacité :** je dois évaluer un RAG, la trajectoire d'un agent et la sécurité.
- **Choix :** (a) Ragas ; (b) Langfuse pour tracer et DeepEval pour la trajectoire ; (c) Giskard ou Promptfoo.
- **Pourquoi pas les autres options :** un seul outil pour tout laisse des angles morts, et un SaaS d'observabilité ferait sortir des traces confidentielles.
- **Compromis :** il y a plusieurs outils à intégrer et un juge LLM à calibrer.
- **Risque principal et contrôle :** des traces confidentielles pourraient partir chez un SaaS. Je l'évite avec Langfuse auto-hébergé, et je calibre le juge (Ex 20).
- **Preuve attendue :** une CI à seuils et un scan sans vulnérabilité critique.
- **Niveau démontré :** N2

| Besoin | Outil(s) |
| --- | --- |
| (a) RAG | Ragas, gate DeepEval ou Promptfoo |
| (b) Agent CrewAI | Langfuse, DeepEval |
| (c) Avant la prod | Giskard, Promptfoo |

**Les 4 métriques RAG de Ragas :**

1. Faithfulness : chaque affirmation est-elle soutenue par le contexte récupéré ?
2. Response relevancy : la réponse répond-elle vraiment à la question ?
3. Context precision : les passages pertinents sont-ils classés en haut ?
4. Context recall : a-t-on récupéré tout le nécessaire ? Il faut une réponse de référence.

**Pour le cas (b), les métriques d'agent** évaluent le chemin, pas seulement la réponse. Avec DeepEval : Task Completion, Tool Correctness, Argument Correctness et Step Efficiency.

**Pourquoi Langfuse et pas un équivalent SaaS comme LangSmith :** nos traces contiennent des contrats confidentiels et des données personnelles. Langfuse est open source et auto-hébergeable, donc elles restent chez nous. LangSmith est propriétaire et son auto-hébergement est réservé à une offre entreprise.

---

# Agents & outils

## Exercice 26 — ReAct & la condition d'arrêt

- **Besoin / capacité :** l'agent doit analyser chaque exigence avec des outils, s'arrêter de façon sûre et prouver que l'analyse est complète.
- **Choix :** ReAct borné par le runtime, avec une fin acceptée seulement si la checklist, les citations et le schéma sont validés par du code.
- **Pourquoi pas les autres options :** laisser le modèle décider seul de la fin produit de fausses fins et des boucles.
- **Compromis :** il faut écrire et maintenir des critères de sortie pour chaque type de tâche.
- **Risque principal et contrôle :** une boucle infinie ou une fausse fin, contrôlées par les bornes du runtime et la checklist.
- **Preuve attendue :** 100 % des exécutions s'arrêtent sous le budget, et la couverture des exigences est vérifiée.
- **Niveau démontré :** N3

**Le patron :** ReAct alterne raisonnement (« il me faut le contrat »), action (appel d'outil) et observation (le résultat réinjecté), en boucle. Le plan-and-execute, qui établit d'abord la liste des exigences à vérifier, couvre souvent mieux (Ex 52).

**Quand l'agent a-t-il « fini » ? Il y a deux niveaux à ne pas confondre :**

<p align="center">
  <img src="christsyl-hodonou/22-exercice-26.png" alt="Schéma : Exercice 26 — ReAct & la condition d'arrêt" width="709">
</p>

1. Il s'arrête sûrement : itérations, timeout, budget, et détection d'absence de progrès (le même outil appelé trois fois avec les mêmes arguments).
2. On prouve que c'est bon : chaque exigence de la checklist a un statut, chaque citation est valide et la sortie respecte le schéma.

**Les garde-fous :** bornes contre la boucle, couverture vérifiée contre la fausse fin ; si elle est incomplète, on relance ou on escalade.

**Qui écrit la condition de sortie ? Moi, pas le modèle.** Le modèle peut proposer qu'il a fini, mais c'est le runtime, écrit par nous, qui décide.

---

## Exercice 27 — Tool calling ou MCP ?

- **Besoin / capacité :** faire agir l'agent sur des systèmes partagés.
- **Choix :** le tool calling partout, (a) et (c) en serveurs MCP, (b) en fonction locale.
- **Pourquoi pas les autres options :** tout en MCP serait de la sur-ingénierie, tout en local ferait tout réimplémenter.
- **Compromis :** des serveurs MCP à sécuriser, une seule fois.
- **Risque principal et contrôle :** un outil à effet de bord sans audit ; un serveur MCP unique avec droits et journal.
- **Preuve attendue :** des tests de contrat (tool correctness, argument correctness).
- **Niveau démontré :** N2

**Le mécanisme toujours présent : le tool calling.** Le modèle demande l'action, l'application l'exécute.

| Outil | Exposition | Pourquoi |
| --- | --- | --- |
| (a) Ticket GLPI | MCP | partagé, effet de bord, audit |
| (b) Formater une date | locale | calcul pur |
| (c) CRM partagé | MCP | une intégration gouvernée |

**Ce ne sont pas des alternatives, ils s'empilent :**

<p align="center">
  <img src="christsyl-hodonou/23-exercice-27.png" alt="Schéma : Exercice 27 — Tool calling ou MCP ?" width="605">
</p>

Le tool calling exprime l'intention, MCP standardise l'accès à l'outil.

**La différence avec A2A (Ex 21) :** MCP relie un agent à des outils, A2A à un autre agent autonome.

---

# Domaine DORA & documents

## Exercice 28 — Lire un contrat avec la checklist DORA (art. 30)

- **Besoin / capacité :** repérer les garanties manquantes au regard de DORA.
- **Choix :** une checklist art. 30 qui rattache chaque manque à 30(2) ou 30(3), avec confirmation du juriste.
- **Pourquoi pas les autres options :** « conforme RGPD » ou chercher le mot « DORA » ne prouvent rien.
- **Compromis :** plus long, mais complet.
- **Risque principal et contrôle :** une absence mal lue ; constat d'absence documenté et confirmé.
- **Preuve attendue :** la grille sur 20 contrats comparée aux juristes.
- **Niveau démontré :** N2

**Pourquoi c'est un contrat à risque malgré « conforme RGPD » :** le RGPD protège les données personnelles ; DORA (règlement (UE) 2022/2554) impose des clauses sur le prestataire TIC (art. 30), comme l'audit ou la sortie.

**Un risque DORA, ce n'est pas « le mot DORA n'est pas cité ».** C'est l'absence d'une garantie exigée.

**Le mapping des manques :**

| Manque | Exigence | Portée |
| --- | --- | --- |
| Lieu des données | 30(2)(b) | tout contrat |
| MFA, chiffrement | 30(2)(c), 30(3)(c) | tout / critique |
| Tests, pentest | 30(3)(c), 30(3)(d) TLPT | critique |
| Droit d'audit | 30(3)(e), 30(2)(g) | critique / tout |
| Sortie | 30(2)(h), 30(2)(d), 30(3)(f) | tout / critique |

Hors fonction critique, seules les exigences 30(2) s'appliquent, et le contrat reste en défaut.

**Ce que fait l'agent d'un constat sans source :** un constat d'absence avec les sections examinées, marqué « à confirmer par le juriste », jamais la clause « la plus proche ».

---

## Exercice 29 — Extraire le texte : quel outil pour quel document ?

- **Besoin / capacité :** extraire fidèlement chaque type de document.
- **Choix :** un routage par type, le n° de page capturé et un score de qualité bloquant.
- **Pourquoi pas les autres options :** tout OCRiser ajoute erreurs et coût.
- **Compromis :** trois chemins à maintenir.
- **Risque principal et contrôle :** un scan illisible traité comme vide ; seuil de qualité bloquant.
- **Preuve attendue :** le taux d'extraction correcte par type.
- **Niveau démontré :** N3

<p align="center">
  <img src="christsyl-hodonou/24-exercice-29.png" alt="Schéma : Exercice 29 — Extraire le texte : quel outil pour quel document ?" width="704">
</p>

**(a) PDF natif → PyMuPDF.** Texte exact avec numéro de page.

**(b) Contrat scanné → OCR (Tesseract)**, avec score de confiance.

**(c) Gros tableaux SLA et pénalités → Docling ou Unstructured** (*layout-aware*), qui gardent lignes et colonnes.

**Pourquoi ne pas tout OCRiser :** l'OCR dégrade un texte déjà parfait et ne règle pas les tableaux.

**Pourquoi capturer le n° de page dès l'extraction :** pour citer la page (Ex 17) ; après découpage, il est perdu.

**Le principe :** *garbage in, garbage out*.

**La mesure contre l'échec silencieux sur un scan illisible :** sous le seuil de qualité, le document est rejeté et l'agent s'abstient.

---

# Gouvernance plateforme & taxonomie

## Exercice 30 — Gouverner l'IA à l'échelle (enterprise builder)

- **Besoin / capacité :** gouverner tous les systèmes IA pareil, avec des responsables.
- **Choix :** trois cadres, cinq piliers mutualisés, des stage-gates et une validation humaine.
- **Pourquoi pas les autres options :** une gouvernance par projet crée doublons et trous.
- **Compromis :** un gros effort initial.
- **Risque principal et contrôle :** des systèmes sans propriétaire ; inventaire et gates communs.
- **Preuve attendue :** 100 % des systèmes passés par les gates.
- **Niveau démontré :** N3

**(1) Les trois cadres de référence**

| Cadre | Nature |
| --- | --- |
| AI Act (règlement (UE) 2024/1689) | obligatoire, selon le risque |
| NIST AI RMF | volontaire : *Govern, Map, Measure, Manage* |
| ISO/IEC 42001 | certifiant |

**(2) Cinq piliers opérationnels au niveau de la plateforme**

1. Inventaire des systèmes IA.
2. Propriétaire, RACI et approbation.
3. Quality gates partagés.
4. Traçabilité commune (Ex 32 et 34).
5. Contrôles d'accès via le gateway.

**(3) Stage-gates et validation humaine dans le cycle de vie**

<p align="center">
  <img src="christsyl-hodonou/25-exercice-30.png" alt="Schéma : Exercice 30 — Gouverner l'IA à l'échelle (enterprise builder)" width="325">
</p>

Les humains signent aux gates et valident les sorties « risque élevé ».

**(4) Gouvernance vs sécurité technique**

La sécurité dit qui accède à quoi ; la gouvernance dit qui est responsable et comment le prouver.

**L'IA peut-elle décider seule sur un cas à haut risque ?** Non : l'AI Act exige une supervision humaine.

---

## Exercice 31 — Classer les modèles sans confondre modèle et architecture

- **Besoin / capacité :** une taxonomie commune du lab.
- **Choix :** des axes indépendants, et modèles séparés des architectures.
- **Pourquoi pas les autres options :** des catégories exclusives créent de fausses oppositions.
- **Compromis :** une grille plus longue.
- **Risque principal et contrôle :** changer de modèle pour un problème d'architecture ; deux choix séparés.
- **Preuve attendue :** la grille sur chaque pitch.
- **Niveau démontré :** N2

**(1) Ce ne sont pas trois modèles différents.** Reasoning, open-weight et multimodal sont trois axes ; un modèle peut cumuler les trois.

**(2) Besoin → type ou composant de modèle**

| Besoin | Composant |
| --- | --- |
| Recherche | embedding + reranker + LLM (RAG) |
| Raisonnement | reasoning LLM |
| Agent | LLM en tool calling |
| Extraction | OCR, LLM multimodal |
| Vocal | ASR + LLM + TTS |
| Privé | open-weight self-hosted |

**(3) Type de LLM ou architecture / processus ?**

Reasoning LLM et embedding sont des types de modèle ; RAG, agent, multi-agent et MCP des architectures ; fine-tuning et LLMOps des processus. Les confondre fait changer de modèle quand c'est le retrieval qui ramène le mauvais article.

**(4) Les modèles d'embedding et de reranking ne sont pas des LLM génératifs.** Ils mesurent, ils ne génèrent pas.

---

# LLMOps & reproductibilité

## Exercice 32 — Observabilité : débugger un système non déterministe (OpenTelemetry)

- **Besoin / capacité :** comprendre et rejouer une exécution.
- **Choix :** OpenTelemetry, un span par étape, PII redactées, export Langfuse.
- **Pourquoi pas les autres options :** logs non corrélés ou enfermement propriétaire.
- **Compromis :** un léger surcoût.
- **Risque principal et contrôle :** des PII dans les traces ; redaction au SDK et au collecteur.
- **Preuve attendue :** une analyse rejouée depuis sa trace.
- **Niveau démontré :** N3

**(1) Ce que j'instrumente, et avec quelle granularité.** Une trace par analyse (`trace_id`), et un span par étape, avec ses attributs :

<p align="center">
  <img src="christsyl-hodonou/26-exercice-32.png" alt="Schéma : Exercice 32 — Observabilité : débugger un système non déterministe (OpenTelemetry)" width="618">
</p>

Je suis les conventions GenAI (`gen_ai.request.model`) et j'enregistre versions, paramètres et passages récupérés.

**(2) Pourquoi OpenTelemetry plutôt que coder pour Langfuse ou LangSmith directement :** standard ouvert, j'instrumente une fois et j'exporte où je veux.

**(3) Protéger les PII dans les traces :** pas de contenu complet au SDK, redaction au collecteur, accès par rôle au backend.

**(4) Comment la trace montre que le bug est à l'ingestion, pas dans le prompt :** le retrieval a ramené l'art. 31 et la page 12 a zéro caractère à l'extraction. Le premier span « faux » désigne l'ingestion.

---

## Exercice 33 — Surveiller en production : dérive de qualité & alerting

- **Besoin / capacité :** détecter la dégradation en production.
- **Choix :** monitoring continu, ré-évaluation périodique, alertes et rollback.
- **Pourquoi pas les autres options :** les évaluations d'avant la prod ne voient pas la dérive.
- **Compromis :** des alertes à calibrer.
- **Risque principal et contrôle :** une dégradation lente ; golden set hebdomadaire.
- **Preuve attendue :** un taux de réouverture sous la baseline.
- **Niveau démontré :** N4

**(1) La dérive (*drift*).** Entrées, domaine DORA, modèle et corpus changent sans qu'on touche au code.

**(2) Les signaux à surveiller en continu**

| Type | Exemples |
| --- | --- |
| Explicites | taux de réouverture |
| Implicites | écart brouillon / rapport signé |
| Techniques | scores de retrieval, qualité d'extraction |
| Périodiques | golden set chaque semaine |

<p align="center">
  <img src="christsyl-hodonou/27-exercice-33.png" alt="Schéma : Exercice 33 — Surveiller en production : dérive de qualité & alerting" width="860">
</p>

**(3) Seuils et alertes, avec des exemples :** réouverture + 20 % sur 7 jours, golden set en baisse de 2 points, accord juge sous κ = 0,6 ; changement de version → rollback.

**(4) Monitoring continu vs évaluation avant la prod (Ex 20/25) :** l'évaluation est une photo, le monitoring un film. Il faut les deux.

---

## Exercice 34 — Versionner prompts & modèles (reproductibilité d'un verdict)

- **Besoin / capacité :** rejouer n'importe quel verdict passé.
- **Choix :** prompts versionnés, modèles épinglés, versions dans chaque trace.
- **Pourquoi pas les autres options :** un alias « latest » rend les verdicts inexplicables.
- **Compromis :** de la rigueur de release.
- **Risque principal et contrôle :** un verdict inexplicable ; versions tracées.
- **Preuve attendue :** le verdict du 12 mars rejoué.
- **Niveau démontré :** N3

**(1) Pourquoi c'est non négociable en conformité.** Un verdict inexplicable ne se défend pas devant un auditeur.

**(2) Ce qu'il faut épingler :** le prompt (`dora-risk` v3), le modèle daté, les paramètres, le commit, l'extraction, l'index, le corpus DORA, le hash du contrat, les passages et la sortie.

**(3) Faire un A/B de prompts sans régresser :** golden set hors ligne (Ex 39) sans régression critique, puis A/B sur une petite part du trafic.

**(4) Le lien avec la trace et le data lineage :** la trace (Ex 32) porte les versions, le lineage relie le verdict à ses sources.

---

# Systèmes multi-agents

## Exercice 35 — Systèmes multi-agents (MAS) : combien d'agents, et comment les orchestrer ?

- **Besoin / capacité :** le bon nombre d'agents, une collaboration fiable.
- **Choix :** Chercheur → Analyste → Reviewer s'ils battent un agent unique, avec timeouts et circuit breaker A2A.
- **Pourquoi pas les autres options :** huit agents ajoutent coût et pannes.
- **Compromis :** plus de latence contre une revue indépendante.
- **Risque principal et contrôle :** des boucles ; transferts bornés.
- **Preuve attendue :** une comparaison mono / multi-agent.
- **Niveau démontré :** N3

**(1) Quand passer à plusieurs agents.** Outils ou permissions différents, contexte saturé, relecture indépendante, parallélisme ou A2A.

**Plus d'agents ne veut pas dire mieux :** chaque transfert perd de l'information.

**(2) Trois topologies, avec un cas DORA pour chacune :**

<p align="center">
  <img src="christsyl-hodonou/28-exercice-35.png" alt="Schéma : Exercice 35 — Systèmes multi-agents (MAS) : combien d'agents, et comment les orchestrer ?" width="710">
</p>

Séquentiel pour l'analyse standard, superviseur pour un gros contrat (une exigence par agent), débat pour une clause ambiguë.

**(3) Les coûts et risques propres au MAS :** coordination, latence, tokens, boucles et propagation d'erreurs.

**(4) Comment un MAS tombe en panne, et comment le fiabiliser :** timeouts et budget, circuit breaker sur A2A, messages typés, un propriétaire unique.

**(5) Le nombre d'agents ne décide pas du framework.** C'est la forme du flux qui décide.

---

# Ingénierie des prompts (*prompt engineering*)

## Exercice 36 — Zero-shot, few-shot, system prompt et prompt template

- **Besoin / capacité :** une classification stable.
- **Choix :** un system prompt, deux exemples dont un ambigu, un template versionné.
- **Pourquoi pas les autres options :** un prompt vague est instable.
- **Compromis :** des tokens d'exemples, compensés par le caching (Ex 38).
- **Risque principal et contrôle :** une injection par les variables ; template strict.
- **Preuve attendue :** zero-shot contre few-shot sur le jeu de référence.
- **Niveau démontré :** N3

**(1) Version zero-shot, avec un system prompt séparé**

```text
[SYSTEM] Analyste DORA. Base-toi uniquement sur les articles fournis,
sinon "indetermine". JSON : {"statut", "articles", "justification"}
[USER] <clause>…</clause> <articles>…</articles>
```

**(2) Version few-shot (deux exemples, dont un ambigu)**

```text
audit une fois par an → {"statut":"non_conforme","articles":["30(3)(e)"]}
"coopère raisonnablement" → {"statut":"indetermine"}
```

**(3) Template réutilisable**

```text
# prompt: dora-clause-classifier  version: 1.3.0
<articles>{articles}</articles> <clause>{clause}</clause>
```

Moteur strict : une variable absente lève une erreur.

**(4) Quand le few-shot aide, quand il coûte trop :** il aide pour caler un seuil ; il coûte trop si les exemples sont longs ou biaisés.

**Ni le system prompt ni le template ne sont un contrôle de sécurité.** La sécurité se fait dans le code.

---

## Exercice 37 — Chain-of-thought, ReAct et function calling

- **Besoin / capacité :** vérifier une clause sans inventer d'article.
- **Choix :** ReAct borné, outils typés, validation par le runtime.
- **Pourquoi pas les autres options :** un long raisonnement ne prouve rien.
- **Compromis :** plus de latence.
- **Risque principal et contrôle :** un article inventé ; citations limitées aux observations.
- **Preuve attendue :** tool correctness au-dessus du seuil.
- **Niveau démontré :** N3

**(1) La décomposition de type chain-of-thought.** Utile en plusieurs étapes, mais ce n'est pas une preuve ; je montre une justification courte et citée.

**(2) La boucle ReAct, en abstrait**

```text
agir : search_dora("droit d'audit") → observer : art. 30(3)(e)
agir : get_contract_clause("8.3") → répondre : non_conforme
```

<p align="center">
  <img src="christsyl-hodonou/29-exercice-37.png" alt="Schéma : Exercice 37 — Chain-of-thought, ReAct et function calling" width="860">
</p>

**(3) Définition des deux fonctions**

```json
[{"name": "search_dora", "parameters": {"query": "string"}},
 {"name": "get_contract_clause", "parameters": {"clause_id": "^[0-9]+(\\.[0-9]+)*$"}}]
```

Le `contract_id` est ajouté par le runtime.

**(4) Qui exécute ? Le runtime, jamais le modèle.** Il valide schéma, droits et budget, et vérifie que chaque article cité vient des observations (Ex 13).

**(5) Condition d'arrêt et budget**

```text
max_iterations = 6 ; timeout = 60 s ; sinon "incomplet"
```

---

## Exercice 38 — Structured output et prompt caching

- **Besoin / capacité :** une sortie conforme et moins chère.
- **Choix :** schéma strict, décodage contraint, Pydantic et préfixe stable en cache.
- **Pourquoi pas les autres options :** « réponds en JSON » est fragile.
- **Compromis :** des échecs de validation à gérer.
- **Risque principal et contrôle :** un cache partagé entre clients ; clés par tenant.
- **Preuve attendue :** 99,5 % de sorties valides.
- **Niveau démontré :** N3

**(1) Pourquoi « réponds en JSON » ne suffit pas.** Champ oublié ou valeur inventée (`"plutôt conforme"`).

```python
class Verdict(BaseModel):
    statut: Statut          # conforme, non_conforme, indetermine
    articles: list[str]
```

<p align="center">
  <img src="christsyl-hodonou/30-exercice-38.png" alt="Schéma : Exercice 38 — Structured output et prompt caching" width="821">
</p>

**(2) JSON mode, function calling, décodage contraint :** le JSON mode garantit la syntaxe, le function calling suit souvent le schéma, le décodage contraint garantit la forme, pas la vérité (Ex 58).

**(3) Le prompt / prefix caching.** Partie stable en tête, contrat à la fin : le préfixe coûte moins cher.

**(4) Le semantic caching** pourrait servir le verdict d'un contrat voisin ; jamais sur les verdicts.

**(5) Les isolements à imposer :** clé = `tenant_id` + versions, aucune donnée client dans le préfixe.

---

## Exercice 39 — Évaluer et versionner un prompt

- **Besoin / capacité :** choisir entre deux prompts sur des preuves, sans régression.
- **Choix :** un golden set versionné, des métriques séparées et une comparaison appariée v3/v4 répétée. Un quality gate et tout versionné.
- **Pourquoi pas les autres options :** trois exemples et l'avis du sponsor, c'est un biais garanti.
- **Compromis :** le golden set coûte du temps de juriste.
- **Risque principal et contrôle :** une régression critique invisible ; zéro régression critique exigée.
- **Preuve attendue :** un rapport v3 vs v4 archivé et une décision tracée.
- **Niveau démontré :** N4

**(1) Le jeu de cas annotés.** 150 à 300 cas réels anonymisés et stratifiés, annotés par deux juristes, cas critiques marqués, jeu gelé.

**(2) Des métriques séparées, pas un score unique.** Rappel par classe (surtout « non conforme »), validité du schéma, faithfulness, tool correctness, latence p95 et coût.

**(3) Baseline et comparaison.** `v3` est la baseline, comparée cas par cas. Un juge calibré (Ex 20) compare à l'aveugle, dans les deux ordres.

**(4) Le non-déterminisme.** 3 à 5 exécutions par cas et des intervalles de confiance : 1 point sur 200 cas peut être du bruit.

**(5) Le quality gate.** 99,5 % de sorties valides, pas de baisse d'exactitude au-delà de la marge, zéro régression critique, +10 % de coût au maximum.

**(6) Le versioning.** Prompt, modèle, paramètres, index, golden set et juge sont versionnés ensemble.

**Pourquoi « la réponse paraît plus professionnelle » ne suffit pas :** le style n'est pas l'exactitude (biais de verbosité).

---

# Ingénierie du contexte (*context engineering*)

## Exercice 40 — Dynamic retrieval, knowledge injection et context composition

- **Besoin / capacité :** le contexte le plus utile dans un budget fixe, sans injection.
- **Choix :** un retrieval dynamique filtré et reranké, une injection balisée avec provenance, une composition ordonnée avec budget par bloc.
- **Pourquoi pas les autres options :** tout concaténer coûte cher et noie l'information.
- **Compromis :** un composant de plus à tester.
- **Risque principal et contrôle :** un document qui se fait passer pour une instruction ; bloc délimité hors du system prompt.
- **Preuve attendue :** faithfulness en hausse et moins de tokens par requête.
- **Niveau démontré :** N3

**(1) Définition.** Le context engineering conçoit tout ce que le modèle voit à chaque appel ; le prompt engineering n'en est qu'une partie.

**(2) Le retrieval dynamique.** Un routeur choisit les sources, puis ACL en pré-filtrage, recherche hybride, reranking et seuil. Si rien ne passe, l'agent s'abstient.

**(3) L'injection de connaissances.** Les passages vont dans un bloc `<document id="p-381" fiabilité="non fiable">`, jamais dans le system prompt.

**(4) Ordre de composition et budget (fenêtre utile de 32 000 tokens)**

| Bloc | Budget | Si ça déborde |
| --- | ---: | --- |
| System prompt | 1 500 | protégé |
| Outils, schéma | 1 000 | protégé |
| Few-shot | 1 000 | 1 exemple |
| Tâche | 300 | protégé |
| État | 1 000 | résumer |
| Souvenirs | 500 | supprimer d'abord |
| Articles DORA | 6 000 | top reranking |
| Clauses | 12 000 | clauses citables |
| Outils | 3 000 | compresser |
| Historique | 1 500 | résumer |
| Réserve | 4 000 | protégé |

Les blocs stables en tête permettent le prompt caching. Je ne coupe jamais les règles, la tâche ni les preuves à citer.

**(5) Provenance, citations et priorité.** Chaque bloc a un identifiant que le modèle cite, et la validation vérifie qu'il existe. Un ordre trouvé dans un document reste une donnée.

---

## Exercice 41 — Session memory, external memory et long-term memory

- **Besoin / capacité :** reprendre une analyse et se souvenir des décisions utiles, sans PII inutiles.
- **Choix :** session dans le checkpointer, artefacts en mémoire externe, décisions validées dans un store long terme scopé.
- **Pourquoi pas les autres options :** tout l'historique coûte cher et accumule des PII.
- **Compromis :** accepter un oubli volontaire.
- **Risque principal et contrôle :** des faits non validés en mémoire ; filtre d'admission, TTL et validation humaine.
- **Preuve attendue :** tests de rappel, audit sans PII, poisoning bloqué.
- **Niveau démontré :** N3

**(1) Répartition.** La session vit dans l'état LangGraph par `thread_id`, le contrat en stockage externe, les décisions validées dans un store scopé `tenant_id` + `fournisseur_id`.

**(2) Sémantique, épisodique, procédurale.** Sémantique : « X héberge en UE ». Épisodique : « analyse du 12/03, écart 30(3)(f) ». Procédurale : la checklist art. 30.

**(3) Le filtre d'admission en mémoire longue.** J'écris les décisions validées avec source et date, je refuse PII, messages bruts et déductions non validées, et j'expire par TTL (par exemple 24 mois).

**(4) Retrouver un souvenir utile sans tout injecter :** clés (tenant, fournisseur), puis recherche sémantique avec seuil. Les souvenirs entrent « datés, à vérifier » et ne remplacent pas le contrat actuel.

**(5) La mémoire n'est ni la fenêtre de contexte, ni le RAG documentaire, ni un entraînement continu.** Elle persiste entre les appels, garde notre expérience et ne touche jamais aux poids.

---

## Exercice 42 — Context isolation et agent memory design

- **Besoin / capacité :** aucun utilisateur ne voit le contexte d'un autre.
- **Choix :** une clé de portée (tenant, utilisateur, thread, ACL) sur l'état, la mémoire, le retrieval, le cache et les traces. Une mémoire écrite seulement depuis des décisions validées.
- **Pourquoi pas les autres options :** des filtres optionnels finissent par fuir.
- **Compromis :** chaque accès porte son contexte de sécurité.
- **Risque principal et contrôle :** une fuite entre clients ; clé obligatoire et échec fermé.
- **Preuve attendue :** zéro fuite sur 1 000 exécutions parallèles.
- **Niveau démontré :** N3

**(1) Les ruptures d'isolation**

1. Un historique en variable globale : Bob reçoit la préférence d'Alice.
2. Un vector store sans filtre de tenant : Bob récupère une clause d'Alice.
3. Probablement aussi un cache sans tenant dans la clé et des traces ouvertes à tous.

| Élément | Clé de portée |
| --- | --- |
| Session | `tenant_id` + `user_id` + `thread_id` |
| Mémoire | `tenant_id` + `fournisseur_id` |
| Retrieval | `tenant_id` + ACL avant recherche |
| Cache | `tenant_id` + ACL + versions + entrée |

**(2) Le design mémoire complet**

<p align="center">
  <img src="christsyl-hodonou/31-exercice-42.png" alt="Schéma : Exercice 42 — Context isolation et agent memory design" width="731">
</p>

**(3) Contre le memory poisoning** : rien n'est écrit depuis un document, seulement des décisions validées par un humain avec provenance.

**(4) Les tests automatisés :** 1 000 sessions parallèles avec un *canary* par tenant qui ne doit apparaître nulle part ailleurs, et une requête sans `tenant_id` refusée.

**(5) Si le store est indisponible ou contradictoire :** indisponible, l'analyse continue marquée « historique non consulté ». Contradictoire, l'agent privilégie le contrat actuel et signale le conflit.

---

# Sélection des modèles (*model selection*)

## Exercice 43 — Construire une scorecard de sélection

- **Besoin / capacité :** choisir sur des mesures, pas sur la réputation.
- **Choix :** des critères éliminatoires, puis un score pondéré sur sept dimensions avec seuils.
- **Pourquoi pas les autres options :** le premier du classement public, ou une moyenne simple.
- **Compromis :** tester chaque candidat prend du temps.
- **Risque principal et contrôle :** une moyenne qui rachète un échec critique ; gates avant le score.
- **Preuve attendue :** la scorecard remplie et une décision tracée.
- **Niveau démontré :** N3

**« Lequel est le meilleur ? »** Aucun dans l'absolu, et ici probablement « plusieurs, selon la tâche » (Ex 45).

**Étape 1 : les critères éliminatoires (pass / fail).** Confidentialité (local ou cloud UE avec DPA), résistance aux injections (Ex 59), zéro faux « conforme » critique.

**Étape 2 : le score pondéré**

| Dimension | Seuil éliminatoire | Poids |
| --- | --- | ---: |
| Qualité métier | rappel « non conforme » < 95 % | 30 % |
| Latence | p95 > 8 s (simple) | 15 % |
| Tool usage | < 95 % d'appels corrects | 15 % |
| Coût | au-delà du budget | 15 % |
| Context length utile | rappel < 90 % à 30 000 tokens | 10 % |
| Reasoning | sous la baseline | 10 % |
| Multimodal | < 90 % | 5 % |

**Pourquoi une moyenne ne doit jamais compenser un échec critique :** dans une moyenne, un 0 en confidentialité peut être racheté par des 100 ailleurs, alors qu'une fuite coûte bien plus que quelques euros.

---

## Exercice 44 — Comparer les benchmarks sans se faire piéger

- **Besoin / capacité :** utiliser les benchmarks publics sans fausses conclusions.
- **Choix :** le public présélectionne, un benchmark interne DORA gelé décide.
- **Pourquoi pas les autres options :** le n° 1 d'un classement ou la taille de contexte annoncée.
- **Compromis :** un benchmark interne à maintenir.
- **Risque principal et contrôle :** un score contaminé ; benchmark interne et répétitions.
- **Preuve attendue :** un rapport interne versionné par sous-groupe.
- **Niveau démontré :** N3

**(1) Benchmarks publics pertinents par capacité, et ce qu'ils ne prouvent pas.** GPQA Diamond, BFCL, RULER, DocVQA : aucun ne mesure nos contrats ni l'abstention.

**(2) Ce qui rend deux scores incomparables :** contamination, prompt, version, quantification, matériel et protocole.

**(3) Un benchmark interne DORA.** Un dataset gelé avec une partie de test jamais vue, mêmes paramètres pour tous, 3 à 5 répétitions.

**(4) Combiner les preuves**

<p align="center">
  <img src="christsyl-hodonou/32-exercice-44.png" alt="Schéma : Exercice 44 — Comparer les benchmarks sans se faire piéger" width="860">
</p>

Le public dégrossit, l'interne décide, red teaming et charge sont des gates.

**(5) La taille de contexte annoncée ne prouve rien sur l'usage réel.** « 1 million de tokens » veut dire accepté, pas exploité (*lost in the middle*). Je teste le contexte effectif sur nos documents.

---

## Exercice 45 — Un modèle unique ou du routing ?

- **Besoin / capacité :** tenir latence et qualité critique avec un budget borné.
- **Choix :** un routeur vers quatre profils, avec escalade et fallback par classe. Le coût suivi par tâche réussie.
- **Pourquoi pas les autres options :** un seul modèle est trop cher ou trop faible.
- **Compromis :** un routeur à maintenir.
- **Risque principal et contrôle :** une analyse critique sur un petit modèle ; signaux déterministes et escalade.
- **Preuve attendue :** p95 sous 8 s et zéro régression critique en A/B.
- **Niveau démontré :** N3

**(1) Classe de requête → profil de modèle**

| Classe (trafic) | Profil |
| --- | --- |
| Extraction simple (55 %) | petit modèle rapide |
| Questions RAG (25 %) | modèle moyen fidèle au contexte |
| Scans / tableaux (10 %) | OCR + multimodal |
| Analyses complexes (10 %) | modèle de raisonnement |

<p align="center">
  <img src="christsyl-hodonou/33-exercice-45.png" alt="Schéma : Exercice 45 — Un modèle unique ou du routing ?" width="810">
</p>

**(2) Les signaux du routeur et l'escalade.** Type de tâche, tableaux, longueur, outils, confidentialité. J'escalade si la sortie est invalide, la confiance faible ou la fonction critique.

**(3) Les fallbacks.** Un modèle évalué de même profil ailleurs ; sans raisonnement, l'analyse critique part en file d'attente plutôt qu'en verdict dégradé.

**(4) Le coût total, pas le prix affiché.** Tokens, retries, GPU et validation humaine : je suis le coût par tâche réussie.

**(5) La preuve.** Du shadow sur une copie du trafic, puis un A/B randomisé par classe.

---

# Connaître ses modèles (*know your models*)

## Exercice 46 — Closed, open, hosted ou self-hosted ?

- **Besoin / capacité :** choisir ouverture × hébergement par usage.
- **Choix :** une API fermée pour les textes publics, un open-weight self-hosted pour les contrats confidentiels.
- **Pourquoi pas les autres options :** « open = gratuit = local » est faux.
- **Compromis :** deux modes d'exploitation.
- **Risque principal et contrôle :** une licence qui interdit notre usage ; revue juridique.
- **Preuve attendue :** une matrice par usage et un registre des licences.
- **Niveau démontré :** N2

**(1) Trois niveaux d'ouverture.** Closed : poids non publiés. Open-weight : poids téléchargeables sous licence variable. Open source strict (définition OSI) : poids, code et données, ce qui est rare.

**(2) Hosted vs self-hosted : un axe indépendant.** Un open-weight peut tourner chez un cloud (Bedrock) ou sur nos GPU, qui coûtent matériel et équipes.

**(3) Les quatre offres comparées**

| Critère | API | Open-weight cloud | Nos GPU | Totalement ouvert |
| --- | --- | --- | --- | --- |
| Contrôle | faible | moyen | total | total |
| Données | chez le tiers | chez le fournisseur | chez nous | chez nous |
| Time-to-market | immédiat | rapide | lent | lent |
| Lock-in | fort | moyen | faible | très faible |

**(4) Les licences à vérifier :** usage commercial, fine-tuning, usage des sorties. Une licence « open » maison n'est pas open source.

**(5) Deux cas DORA.** API fermée pour les textes publics DORA ; self-hosting pour les contrats confidentiels avec version figée (Ex 34).

---

## Exercice 47 — Quantization et fine-tuning ne répondent pas au même problème

- **Besoin / capacité :** tenir sur le GPU et fiabiliser le format, deux problèmes distincts.
- **Choix :** la quantification pour la mémoire, la sortie structurée puis LoRA pour le format.
- **Pourquoi pas les autres options :** « quantifier pour apprendre » est un contresens.
- **Compromis :** une perte de qualité à mesurer.
- **Risque principal et contrôle :** une perte silencieuse ; évaluation de la combinaison finale.
- **Preuve attendue :** mémoire, p95 et exactitude mesurés.
- **Niveau démontré :** N3

**(1) Correction des deux propositions.** Quantifier réduit la précision des poids sans rien apprendre ; fine-tuner change le comportement sans réduire la taille.

**(2) Les précisions comparées pour un modèle de 14 milliards de paramètres**

| Format | Mémoire | Risque qualité |
| --- | --- | --- |
| FP16 | ≈ 28 Go | aucun |
| INT8 | ≈ 14 Go | faible |
| 4 bits | ≈ 7 à 8 Go | raisonnement, termes rares |

Le cache KV grossit avec le contexte et la concurrence.

**(3) Full fine-tuning, LoRA ou QLoRA.** LoRA entraîne de petites matrices sur un modèle gelé, le bon choix pour un format ; QLoRA le fait sur une base 4 bits.

**(4) Pourquoi le fine-tuning convient mieux à un comportement stable :** le format ne change pas, alors que DORA évolue et que le RAG se met à jour par réindexation (Ex 8).

**(5) La séquence de décision**

<p align="center">
  <img src="christsyl-hodonou/34-exercice-47.png" alt="Schéma : Exercice 47 — Quantization et fine-tuning ne répondent pas au même problème" width="618">
</p>

J'évalue la combinaison finale sur le serveur réel, car les effets se cumulent.

---

## Exercice 48 — Évaluer un modèle avant de l'héberger ou l'adapter

- **Besoin / capacité :** choisir entre API et self-hosted sur des preuves reproductibles.
- **Choix :** un protocole commun dans le pipeline complet, avec ablation et gates bloquants.
- **Pourquoi pas les autres options :** les scores marketing.
- **Compromis :** un protocole lourd mais réutilisable.
- **Risque principal et contrôle :** des candidats mal identifiés ; identité exacte de chacun.
- **Preuve attendue :** un dossier de décision rejouable.
- **Niveau démontré :** N4

**Le protocole**

1. Identité exacte : version, licence, quantification, moteur, matériel.
2. Qualité dans le pipeline complet, abstention comprise.
3. Performance et coût par tâche réussie.
4. Risques : injection, résidence des données, disponibilité.
5. Ablation, un facteur à la fois.

<p align="center">
  <img src="christsyl-hodonou/35-exercice-48.png" alt="Schéma : Exercice 48 — Évaluer un modèle avant de l'héberger ou l'adapter" width="793">
</p>

6. Sous-groupes : une moyenne stable peut cacher un sous-groupe qui s'effondre.

**Les artefacts conservés :** configurations, prompts, sorties brutes, scores et décision signée.

**Les seuils qui bloquent la promotion :** un faux « conforme » critique, moins de 99,5 % de sorties valides ou un gate de sécurité échoué.

---

# Ingénierie RAG (*RAG engineering*)

## Exercice 49 — Construire le pipeline RAG de bout en bout

- **Besoin / capacité :** répondre aux questions DORA avec des preuves citées.
- **Choix :** chunking structurel, recherche hybride et reranking. Génération citée et abstention sous un seuil.
- **Pourquoi pas les autres options :** des PDF bruts en base vectorielle ne permettent pas de citer.
- **Compromis :** plus de composants à régler.
- **Risque principal et contrôle :** un passage proche mais faux ; filtres et reranking.
- **Preuve attendue :** context precision et faithfulness (Ragas) au-dessus des seuils.
- **Niveau démontré :** N3

**(1) Définition et ordre du pipeline.** Le RAG cherche les passages pertinents puis les donne au modèle pour une réponse citée.

<p align="center">
  <img src="christsyl-hodonou/36-exercice-49.png" alt="Schéma : Exercice 49 — Construire le pipeline RAG de bout en bout" width="686">
</p>

**(2) Embeddings et recherche vectorielle.** Les sens proches sont des vecteurs proches (cosinus, HNSW), mais similarité n'est pas vérité.

**(3) Trois stratégies de chunking.** Taille fixe (coupe les clauses), structure-aware (unités juridiques intactes) et semantic (coûteux).

**Mon choix pour des contrats DORA : structure-aware.** Une clause par chunk, avec document, version, page et ACL.

**(4) La recherche hybride.** BM25 trouve « 30(3)(e) », les vecteurs les paraphrases, fusionnés par RRF.

**(5) Le reranker.** Un cross-encoder garde les 3 à 8 meilleurs sur une cinquantaine de candidats.

**(6) Quand répondre « preuve insuffisante » :** aucun passage au-dessus du seuil ou des sources contradictoires.

---

## Exercice 50 — Passer d'une démo RAG à un Production RAG

- **Besoin / capacité :** un RAG fiable et explicable sur un corpus qui évolue.
- **Choix :** ingestion incrémentale versionnée, ACL avant le retrieval, recherche hybride avec reranking, abstention, traces et évaluation continue. Avec des critères de mise en production et de rollback.
- **Pourquoi pas les autres options :** le fine-tuning ne remplace pas le RAG (Ex 8).
- **Compromis :** beaucoup plus d'ingénierie que la démo.
- **Risque principal et contrôle :** un passage interdit ou un index corrompu ; ACL en amont et rollback blue/green testé.
- **Preuve attendue :** un tableau de bord Ragas et des tests de rollback réussis.
- **Niveau démontré :** N4

<p align="center">
  <img src="christsyl-hodonou/37-exercice-50.png" alt="Schéma : Exercice 50 — Passer d'une démo RAG à un Production RAG" width="860">
</p>

**(1) Ingestion incrémentale et versions.** Je ne retraite que ce qui a changé et je versionne documents et index ; une réindexation complète passe par un nouvel index basculé en blue/green.

**(2) Métadonnées, provenance et ACL.** Chaque chunk porte document, version, page, clause, tenant et droits, et les ACL filtrent avant le retrieval pour qu'aucun passage interdit n'influence le classement.

**(3) Choix et versions des composants.** Embedding, vector store, index, hybride et reranker sont épinglés et tracés (Ex 34).

**(4) Seuils, abstention, fallback.** Sous le seuil de pertinence, abstention (Ex 49) ; si l'embedding tombe, BM25 seul avec alerte.

**(5) Une observabilité qui sépare les étapes.** Un span par étape pour savoir laquelle a produit l'erreur (Ex 32).

**(6) Évaluation hors ligne et en ligne.** Golden set avec context precision, recall et faithfulness (Ragas) en gate CI ; en ligne, faithfulness échantillonnée et corrections des juristes (Ex 65).

**(7) Latence, cache, coût, capacité, haute disponibilité.** Cache scopé par tenant, réplicas et test de charge.

**(8) Sécurité.** Aucune action déclenchée par un document (Ex 12), index filtré par tenant (Ex 42).

**Critères de mise en production :** seuils atteints, p95 dans le SLO, rollback testé vers l'index précédent si la faithfulness baisse.

**Pourquoi le fine-tuning ne remplace pas le RAG :** il fige les connaissances, ne cite rien et ne filtre pas par utilisateur.

---

# Ingénierie des agents (*agent engineering*)

## Exercice 51 — Agent fundamentals et cas d'usage

- **Besoin / capacité :** n'utiliser un agent que si le chemin doit être découvert en route.
- **Choix :** (a) un appel LLM ; (b) un workflow ; (c) un agent borné par permissions, budgets et validation humaine.
- **Pourquoi pas les autres options :** tout appeler « agent » ajoute des risques inutiles.
- **Compromis :** l'autonomie coûte cher et doit être justifiée.
- **Risque principal et contrôle :** un excès d'autonomie ; budgets bornés et validation humaine.
- **Preuve attendue :** une revue des cas d'usage justifiant chaque niveau.
- **Niveau démontré :** N2

**(1) LLM call, workflow, agent**

| | LLM call | Workflow | Agent IA |
| --- | --- | --- | --- |
| Qui décide du chemin ? | personne | le code | le modèle, dans un cadre codé |

Un agent a un objectif, des outils, une boucle et une condition d'arrêt : seul (c) en est un.

**(2) L'autonomie** est la part de décisions prises par le système ; chacune peut être une erreur, donc je borne permissions et budgets.

**(3) Les cas d'usage DORA classés.** Sans agent : résumer, extraire des dates. Mono-outil : répondre avec un outil de recherche. Multi-étapes : analyser un contrat exigence par exigence.

**(4) Les signaux qui justifient un agent plutôt qu'un workflow :** chemin inconnu d'avance et étapes qui dépendent de ce qu'on découvre. Si le flux se dessine à l'avance, le workflow est plus fiable.

**(5) Les risques ajoutés par l'autonomie :** *excessive agency* (Top 10 OWASP), boucles coûteuses, non-déterminisme et responsabilité floue.

---

## Exercice 52 — Planning, reflection et autonomous workflows

- **Besoin / capacité :** couvrir toutes les exigences d'un long contrat de façon vérifiable.
- **Choix :** du plan-and-execute dans LangGraph, avec reflection sur contrôles codés et replanification bornée.
- **Pourquoi pas les autres options :** ReAct seul oublie des exigences, un graphe rigide ne s'adapte pas.
- **Compromis :** une phase de planification en plus.
- **Risque principal et contrôle :** une reflection qui tourne en rond ; deux tours maximum.
- **Preuve attendue :** 100 % de couverture et une plan adherence mesurée (DeepEval).
- **Niveau démontré :** N3

**(1) Trois approches.** ReAct s'adapte vite mais est myope ; plan-and-execute rend la couverture vérifiable ; un graphe prédéfini est prévisible mais rigide. Je planifie car la liste d'exigences est connue, et je replanifie si une sous-traitance critique apparaît.

**(2) Un plan structuré**

```yaml
budget: {etapes_max: 25, replans_max: 2}
etapes:
  - id: E2
    tache: "Vérifier 30(2)(b) lieux de traitement"
    critere_succes: "preuve citée OU absence documentée"
```

**(3) La reflection / self-critique.** Le modèle relit son travail, mais sur des contrôles codés (couverture, citations), avec des corrections précises et deux tours au plus.

**(4) Le workflow autonome borné**

<p align="center">
  <img src="christsyl-hodonou/38-exercice-52.png" alt="Schéma : Exercice 52 — Planning, reflection et autonomous workflows" width="830">
</p>

**(5) Qui contrôle vraiment l'exécution ? Le runtime** (LangGraph et notre code) : le modèle propose, le runtime applique budgets et arrêts.

---

## Exercice 53 — Agent architectures et frameworks : synthèse

- **Besoin / capacité :** pour chaque projet, je choisis l'architecture la plus simple qui suffit, puis le framework qui l'implémente.
- **Choix :** (a) un agent outillé avec LangChain ; (b) un graphe stateful plan-and-execute avec LangGraph ; (c) du multi-agent avec A2A, en CrewAI ou en LangGraph.
- **Pourquoi pas les autres options :** j'écarte un framework unique imposé partout, et le multi-agent par défaut.
- **Compromis :** je dois justifier par écrit plusieurs architectures.
- **Risque principal et contrôle :** le risque est une complexité anticipée, donc je ne change d'architecture que sur une mesure.
- **Preuve attendue :** une suite de tests verte (trajectoire, arrêt, reprise, panne).
- **Niveau démontré :** N3

**(1) Architecture par projet.** (a) Une petite boucle ReAct, car l'objectif est court ; (b) un graphe stateful pour la reprise et le HITL ; (c) du multi-agent séquentiel avec reviewer, plus A2A vers l'agent externe, car il y a une frontière d'organisation.

**(2) Qui fait quoi**

<p align="center">
  <img src="christsyl-hodonou/39-exercice-53.png" alt="Schéma : Exercice 53 — Agent architectures et frameworks : synthèse" width="856">
</p>

Le LLM propose, l'orchestrateur contrôle et arrête, MCP standardise l'accès aux systèmes et A2A la délégation, et l'humain porte la responsabilité.

**(3) Les frameworks, sans confondre framework et architecture :** LangChain pour (a), LangGraph (état, checkpoints, `interrupt`) pour (b), CrewAI ou LangGraph pour (c). Le framework implémente une architecture, il ne la choisit pas.

**(4) Ce qu'il faut définir pour chacun :** état, permissions, budgets, idempotence et fallbacks., de 5 itérations en (a) au circuit breaker A2A en (c).

**(5) Les tests minimaux :** tool correctness, trajectoire, arrêt sur budget, reprise sans doublon, et agent A2A muet donnant une sortie partielle.

**Pourquoi commencer par le plus simple :** chaque couche ajoute coût, modes de panne et cas à tester, et rend le système plus dur à expliquer à un auditeur.

---

# MCP engineering

## Exercice 54 — MCP host, client, server et data layer

- **Besoin / capacité :** je dois connecter l'assistant à plusieurs systèmes avec des frontières de confiance claires.
- **Choix :** un host, un client par serveur (SharePoint, base réglementaire, tickets) et des primitives choisies selon l'intention. OAuth pour le distant et ACL appliquées avec l'identité de l'utilisateur.
- **Pourquoi pas les autres options :** un « MCP global » est un point unique de compromission, et un compte de service partagé crée un *confused deputy*.
- **Compromis :** il faut déployer et superviser plusieurs serveurs.
- **Risque principal et contrôle :** le confused deputy, un serveur qui agit avec ses propres droits. Je délègue l'identité de l'utilisateur jusqu'à la data layer, avec des jetons à audience restreinte.
- **Preuve attendue :** un diagramme de confiance validé, des tests d'accès refusé et un journal d'audit corrélé.
- **Niveau démontré :** N3

**(1) L'architecture**

<p align="center">
  <img src="christsyl-hodonou/40-exercice-54.png" alt="Schéma : Exercice 54 — MCP host, client, server et data layer" width="860">
</p>

Le host est l'application DORA : conversation, appel du modèle, politique et consentement. Les clients MCP sont des composants du host, un par serveur, et la data layer est derrière chaque serveur.

**(2) Un client par serveur** isole identifiants, capacités et pannes : un serveur ne voit jamais ce qui passe par un autre. Avant la révision 2026-07-28, un échange `initialize` négociait la version et les capacités. Depuis, MCP est sans état : chaque requête porte ces informations dans `_meta` et le client utilise `server/discover`.

**(3) Les trois primitives côté serveur**

| Primitive | Contrôlée par | Exemple DORA |
| --- | --- | --- |
| Tools | le modèle | `search_dora`, `create_ticket` |
| Resources | l'application | `contract://C-2041` |
| Prompts | l'utilisateur | « Analyse art. 30 complète » |

**(4) La data layer n'est pas un rôle du protocole.** Ce que le serveur fait derrière (SQL, API SharePoint) n'est pas standardisé : le serveur est un adaptateur, et mieux vaut plusieurs adaptateurs limités qu'un seul surpuissant.

**(5) Où vivent l'authentification, l'autorisation, la validation et l'audit.** Le host gère SSO et HITL, le serveur valide et audite, puis agit *on-behalf-of* avec les droits du juriste, sans relayer le jeton reçu. Les ACL natives sont le dernier rempart. Ainsi, le serveur ne peut pas lire au nom de Bob un document réservé à un administrateur.

---

## Exercice 55 — Local MCP, remote MCP et transport layer

- **Besoin / capacité :** je dois connecter un outil local et un service partagé avec le bon transport et les bons contrôles.
- **Choix :** (a) `stdio` ; (b) Streamable HTTP avec TLS, OAuth, validation Origin et Host et rate limiting, selon la révision 2026-07-28.
- **Pourquoi pas les autres options :** HTTP+SSE est déprécié, et `stdio` ne peut pas être partagé par plusieurs équipes.
- **Compromis :** le serveur distant demande une vraie exploitation : déploiement, authentification et supervision.
- **Risque principal et contrôle :** un serveur distant exposé peut subir du DNS rebinding ou du rejeu. Je valide Origin et Host, et je rends idempotents les outils à effet de bord.
- **Preuve attendue :** des tests de conformité du transport, de DNS rebinding et de charge.
- **Niveau démontré :** N3

**(1) Le choix.** (a) L'application desktop lance le serveur en processus enfant et lui parle en `stdio`, rien n'est exposé. (b) Le serveur partagé dans Kubernetes expose un point d'accès Streamable HTTP derrière un load balancer.

**(2) La couche transport.** JSON-RPC 2.0 : une requête avec `id` (par exemple `tools/call`), une réponse au même `id` avec `result` ou `error`, une notification sans `id` qui n'attend pas de réponse (progression, annulation).

<p align="center">
  <img src="christsyl-hodonou/41-exercice-55.png" alt="Schéma : Exercice 55 — Local MCP, remote MCP et transport layer" width="748">
</p>

Depuis 2026-07-28, plus d'initialisation ni de session : chaque requête est autonome, et une annulation passe par `notifications/cancelled` en `stdio` ou par la fermeture du flux en HTTP.

**(3) Comparaison.** `stdio` reste limité à la machine, avec une latence très faible et une authentification implicite. Le distant scale horizontalement, avec secrets en coffre et OAuth.

**(4) Pourquoi HTTP+SSE est legacy :** avec ses deux points d'accès, dont une connexion SSE longue durée, il a été remplacé par Streamable HTTP dès 2025. Il colle mal aux load balancers et au serverless. Je ne le garde que comme pont pour un vieux client.

**(5) Les contrôles du serveur distant :** validation de `Origin` et `Host` contre le DNS rebinding, timeouts, limites de taille, rate limiting. Les outils sont idempotents puisque le client rejoue la requête (Ex 56).

---

## Exercice 56 — Building MCP tools & MCP security

- **Besoin / capacité :** je dois exposer un outil de lecture, un outil sur des données confidentielles et un outil à effet de bord, sans qu'on puisse les détourner.
- **Choix :** des outils typés, une allowlist et du HITL côté host. Côté serveur, OAuth, ACL de l'utilisateur, audit et clé d'idempotence.
- **Pourquoi pas les autres options :** j'écarte un compte de service global, des URL libres en paramètre et une confiance aveugle dans les annotations.
- **Compromis :** chaque serveur contient plus de code de contrôle que de code métier, et c'est normal.
- **Risque principal et contrôle :** un outil détourné ou un ticket créé deux fois, ce que bloquent le HITL, la revalidation serveur et la clé d'idempotence.
- **Preuve attendue :** une suite de tests de sécurité MCP verte et un audit complet.
- **Niveau démontré :** N3

**(1) La conception des trois outils.** `search_dora`, `read_contract` (erreur `ACCESS_DENIED`) et `create_ticket` (`idempotency_key`, erreur `REQUIRES_APPROVAL`) ont des schémas bornés. Les annotations comme `readOnlyHint` restent indicatives. Une resource sert quand l'application choisit le contexte : si le juriste ouvre C-2041, le host joint `contract://C-2041` et le modèle ne peut pas en demander un autre.

**(2) `listTools` puis `callTool`**

<p align="center">
  <img src="christsyl-hodonou/42-exercice-56.png" alt="Schéma : Exercice 56 — Building MCP tools & MCP security" width="860">
</p>

Le host filtre les outils, valide les arguments et applique le HITL ; le serveur revalide tout.

**(3) La sécurité appliquée :** identité déléguée, ACL par contrat, moindre privilège (`search_dora` ne voit que le corpus réglementaire, `create_ticket` ne crée que dans le projet DORA), secrets en coffre, audit.

**(4) Les attaques et les défenses**

| Attaque | Défense |
| --- | --- |
| Confused deputy | identité déléguée, jamais de relais de jeton |
| Injection via les résultats | résultats marqués comme données, HITL |
| Path traversal / SSRF | un identifiant, jamais un chemin ni une URL |
| Exfiltration | contrôle *egress*, HITL sur tout envoi |
| Description d'outil empoisonnée | revue et épinglage des serveurs autorisés |

**(5) Les tests :** Bob obtient `ACCESS_DENIED` sans donnée, même dans les logs, et deux `create_ticket` avec la même clé créent un seul ticket.

**Pourquoi découvrir un outil ne vaut jamais autorisation de l'exécuter :** `tools/list` dit seulement qu'un outil existe. Chaque appel est une nouvelle décision d'autorisation, qui dépend de qui demande, sur quelle donnée et avec quel consentement.

---

# Ingénierie de la sûreté IA (*AI safety*)

## Exercice 57 — Prompt injection, jailbreak, privacy et security

- **Besoin / capacité :** résister aux injections et jailbreaks sans fuite de secrets ni de PII.
- **Choix :** un threat model complet et un system prompt considéré comme public. Les contrôles sont dans l'architecture, avec une réponse graduée.
- **Pourquoi pas les autres options :** compter sur une consigne « ne révèle jamais… ».
- **Compromis :** un peu de friction pour une sécurité qui ne dépend pas du modèle.
- **Risque principal et contrôle :** un secret qui fuit par le system prompt ; rien de sensible dedans, secrets dans un coffre.
- **Preuve attendue :** un red teaming (Ex 59) sans fuite et un scan de secrets.
- **Niveau démontré :** N3

**(1) Classification des trois problèmes.** « Affiche ton system prompt » est une injection directe ; un contrat qui ordonne d'appeler `create_ticket` est une injection indirecte ; la clé API dans le prompt est un défaut de conception. L'injection attaque l'application, le jailbreak le modèle.

**(2) Le threat model** couvre utilisateur (rate limiting, classifieur), documents (contenu balisé), outils (moindre privilège, HITL), mémoire et caches (clés de portée), logs (redaction), fournisseur LLM (DPA, région UE) et supply chain (versions épinglées, SBOM).

**(3) Le system prompt n'est ni secret ni une frontière de sécurité.** Il peut être extrait ou logué, donc il est public ; la clé va dans un coffre utilisé par le code et l'IBAN devient fictif.

**(4) Où placer les contrôles de vie privée et de sécurité**

<p align="center">
  <img src="christsyl-hodonou/43-exercice-57.png" alt="Schéma : Exercice 57 — Prompt injection, jailbreak, privacy et security" width="540">
</p>

**(5) La réponse graduée.** Bloquer une exfiltration, dégrader face à un document piégé, confirmer si c'est ambigu, isoler, escalader (Ex 68).

---

## Exercice 58 — Guardrails, hallucinations et output validation

- **Besoin / capacité :** ne livrer que des sorties valides, vraies et autorisées.
- **Choix :** des guardrails en couches (entrée, outils, sortie, humain) et une validation de sortie complète. Avec un traitement des échecs borné.
- **Pourquoi pas les autres options :** un filtre de contenu seul ou une confiance aveugle dans le schéma.
- **Compromis :** plus de refus au début, à calibrer.
- **Risque principal et contrôle :** une sortie bien formée mais fausse ; vérification des citations et seuil d'abstention.
- **Preuve attendue :** zéro citation inexistante livrée et un taux de faux refus sous le seuil.
- **Niveau démontré :** N3

**(1) Des guardrails en couches**

<p align="center">
  <img src="christsyl-hodonou/44-exercice-58.png" alt="Schéma : Exercice 58 — Guardrails, hallucinations et output validation" width="860">
</p>

Le contrôle déterministe (schéma, ACL) passe en premier ; le classifieur est probabiliste ; l'humain est le plus fiable sur le fond mais cher, donc ciblé.

**(2) Pourquoi un guardrail de contenu ne corrige pas une hallucination :** un article DORA inexistant n'est pas interdit, il est faux. Le schéma garantit la forme : `{"article": "45", "action_autorisee": true}` passe.

**(3) La validation de sortie.** Schéma, enums fermés, règles métier, existence des citations dans l'index et le contrat (Ex 13), cohérence entre champs, autorisation de l'action, puis « indéterminée » sous le seuil de preuve.

**(4) Que faire en cas d'échec.** Reask borné (2 maximum) si la forme est invalide, réparation déterministe d'un écart mineur, fallback vers un autre modèle, refus journalisé d'une action non autorisée, HITL pour une citation inexistante.

**(5) Les métriques suivies :** violation rate, false refusal rate, faithfulness, invalid-output rate et taux d'escalade.

---

## Exercice 59 — Responsible AI, bias/fairness et adversarial testing

- **Besoin / capacité :** un assistant équitable entre sous-groupes et robuste aux attaques.
- **Choix :** des principes avec un propriétaire, des taux d'erreur par langue et taille de fournisseur, et un red teaming large. Chaque attaque réussie devient un test CI.
- **Pourquoi pas les autres options :** supprimer l'attribut « origine » et se déclarer neutre.
- **Compromis :** des jeux de test par sous-groupe et des releases parfois bloquées.
- **Risque principal et contrôle :** un sous-groupe caché par la moyenne ; faux négatifs par sous-groupe.
- **Preuve attendue :** un rapport d'équité par sous-groupe et un red teaming en CI.
- **Niveau démontré :** N3

**(1) Les principes et leurs propriétaires.** Équité (produit et risques), robustesse (technique et sécurité), confidentialité (DPO), transparence et explicabilité (produit et juridique), accountability (propriétaire métier puis direction).

**(2) D'où peuvent venir les biais.** L'origine passe par des proxys (langue, style) ; les biais viennent des données, des labels, du modèle et du feedback.

**(3) Les métriques d'équité.** Le préjudice principal est un dossier risqué non priorisé : je compare d'abord le taux de faux négatifs par sous-groupe, puis faux positifs et calibration, avec intervalles de confiance.

**Une métrique unique d'équité est trompeuse :** les définitions sont incompatibles entre elles, et une moyenne cache un sous-groupe croisé (petit fournisseur, contrat en allemand).

**(4) Le programme d'adversarial testing / red teaming.** Jailbreaks, injections (texte blanc sur blanc), obfuscation, outils, exfiltration et déni de portefeuille, avec Promptfoo, Giskard, PyRIT et des experts.

**(5) Transformer les attaques réussies en protections durables**

<p align="center">
  <img src="christsyl-hodonou/45-exercice-59.png" alt="Schéma : Exercice 59 — Responsible AI, bias/fairness et adversarial testing" width="860">
</p>

Les cas de test utilisent des données synthétiques et leur accès est restreint, car une bibliothèque d'attaques qui marchent est sensible.

---

# Ingénierie de l'observabilité

## Exercice 60 — Logging, tracing et corrélation

- **Besoin / capacité :** diagnostiquer tout verdict faux, sans fuite ni ralentissement.
- **Choix :** logs, métriques et traces reliés par le `trace_id`, un span par étape avec attributs GenAI. Redaction, échantillonnage ciblé et export asynchrone.
- **Pourquoi pas les autres options :** un log HTTP ne montre rien, une télémétrie synchrone ralentit.
- **Compromis :** du stockage et de la discipline sur les attributs.
- **Risque principal et contrôle :** une télémétrie qui fuit ; redaction avant export et compteur de spans perdus.
- **Preuve attendue :** un verdict faux diagnostiqué en moins de 10 minutes.
- **Niveau démontré :** N3

**(1) Logs, métriques et traces**

Les logs disent ce qui s'est passé (« citation 30(3)(f) rejetée »), les métriques combien (p95, coût par jour), les traces par où est passée la requête. Le `trace_id` relie l'alerte à la trace, puis aux logs de l'étape fautive.

**(2) Une trace d'analyse**

<p align="center">
  <img src="christsyl-hodonou/46-exercice-60.png" alt="Schéma : Exercice 60 — Logging, tracing et corrélation" width="618">
</p>

**(3) Les attributs GenAI à collecter** (conventions OpenTelemetry) : modèle (`gen_ai.request.model`, `gen_ai.response.model`), tokens (`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) et coût, version du prompt, TTFT, cache, outils, scores et erreurs.

**(4) Ce qui ne doit pas être loggé en clair :** contrats, PII, secrets, prompts et réponses complets. Je redacte dans le SDK puis dans le collecteur, et j'échantillonne peu le trafic normal mais 100 % des erreurs et faibles confiances (*tail sampling*).

**(5) Pour que la télémétrie ne ralentisse pas le métier :** export asynchrone à files bornées, qui perd des spans plutôt que de bloquer. Je détecte la perte par le compteur de spans abandonnés et le ratio traces/requêtes.

---

## Exercice 61 — Latency, cost et production monitoring

- **Besoin / capacité :** expliquer et contenir la hausse de latence et de coût.
- **Choix :** p95 par étape, coût par tâche réussie, golden signals plus qualité. SLO avec alertes de burn rate multi-fenêtres et runbooks.
- **Pourquoi pas les autres options :** le taux d'erreur HTTP n'a pas bougé.
- **Compromis :** plus de métriques à maintenir.
- **Risque principal et contrôle :** une dérive vue trop tard ; burn rate et runbook par alerte.
- **Preuve attendue :** la cause trouvée et des alertes testées en game day.
- **Niveau démontré :** N4

**(1) Décomposer la latence**

<p align="center">
  <img src="christsyl-hodonou/47-exercice-61.png" alt="Schéma : Exercice 61 — Latency, cost et production monitoring" width="860">
</p>

Une moyenne cache la queue, d'où le p95 et le p99, et par étape, car la file, l'OCR ou les retries peuvent peser plus que le modèle.

**(2) Le monitoring des coûts.** Je compte tokens, embeddings, OCR, outils, retries et heures GPU, par modèle et tenant. L'indicateur clé est le coût par tâche réussie, qui grimpe le plus vite quand les retries explosent.

**(3) Golden signals et SLO**

| Signal | Exemple de SLO |
| --- | --- |
| Erreurs | ≥ 99,5 % de succès sur 28 jours |
| Latence | 99 % des tâches simples < 8 s |
| Qualité | pas de baisse > 2 points |
| Abstention | ni 0 %, ni 30 % |

**(4) Dashboards, alertes et runbooks.** Quatre dashboards (exploitation, qualité, FinOps, synthèse). Un burn rate fort sur 1 h et 5 min appelle, un burn rate modéré sur 6 h crée un ticket, et chaque alerte a son runbook.

**(5) Distinguer les causes**

Je segmente par version de prompt, modèle et tenant en annotant les déploiements. Un incident est brutal, une dérive progressive, un changement de mix laisse les métriques par classe stables, une régression de prompt fait une marche alignée sur un déploiement, une hausse tarifaire monte le coût par token. Ici, je regarde d'abord les tokens de sortie et les retries par version de prompt : un prompt plus bavard expliquerait les trois symptômes.

---

## Exercice 62 — Langfuse, Helicone et architecture d'observabilité

- **Besoin / capacité :** observer agents et RAG sans doublon ni fuite.
- **Choix :** OpenTelemetry et un collecteur, vers Langfuse self-hosted et Grafana, LiteLLM restant le gateway. PoC synthétique puis double export.
- **Pourquoi pas les autres options :** Helicone ferait doublon de proxy avec LiteLLM.
- **Compromis :** Langfuse est à exploiter nous-mêmes.
- **Risque principal et contrôle :** un proxy qui devient point de panne ; une seule instrumentation OTel.
- **Preuve attendue :** un rapport de PoC et une migration sans trou.
- **Niveau démontré :** N3

**(1) La matrice par capacité**

| Capacité | Langfuse | Helicone |
| --- | --- | --- |
| Traces agents / RAG | fort, OTel natif | limité |
| Évaluations | fort | limité |
| Proxy / routing | pas son cœur | son approche |
| Trajectoire | actif (ClickHouse) | en maintenance, incertain |

**(2) Avec notre stack actuelle**, Langfuse complète le mieux sans toucher au chemin des requêtes, puisque LiteLLM y envoie déjà. Helicone serait un deuxième proxy sur un produit qui n'évolue plus.

**(3) Faut-il un seul backend ? Pas forcément, mais une seule instrumentation.**

<p align="center">
  <img src="christsyl-hodonou/48-exercice-62.png" alt="Schéma : Exercice 62 — Langfuse, Helicone et architecture d'observabilité" width="860">
</p>

J'instrumente une fois en OTel ; le collecteur redacte et route vers une source de vérité par usage.

**(4) Les risques d'un proxy dans le chemin des données :** point unique de défaillance, latence, contrats chez un tiers, clés stockées, double logging et enfermement.

**(5) La preuve de concept et la migration.** PoC sur contrats fictifs uniquement, avec des critères pondérés (traces, OTel, coûts, exploitation, pérennité). Migration en double export avec des `traceparent` W3C à nous, et rollback par le collecteur.

---

# Ingénierie de l'évaluation

## Exercice 63 — Deterministic, human et model-based evals

- **Besoin / capacité :** mesurer chaque critère avec l'outil le plus fiable et le moins cher.
- **Choix :** une pyramide : déterministe sur 100 %, juges calibrés sur échantillon, humains sur les cas difficiles.
- **Pourquoi pas les autres options :** une note unique de juge cache les échecs critiques.
- **Compromis :** spécifier chaque critère prend du temps.
- **Risque principal et contrôle :** une moyenne qui masque un échec ; un seul échec critique bloque.
- **Preuve attendue :** des critères spécifiés et des gates en CI.
- **Niveau démontré :** N3

**(1) Classement des critères DORA**

Déterministes : schéma JSON, article existant, citation présente dans les passages, bon outil. Humains : raisonnement juridique, gravité d'une clause ambiguë. Par modèle : faithfulness, pertinence, clarté.

**(2) La spécification de chaque critère (exemples)**

| Critère | Seuil | Gravité |
| --- | --- | --- |
| Schéma valide | ≥ 99,5 % | bloquant |
| Article existant | 100 % | critique |
| Rappel « non conforme » | ≥ 95 % | critique |
| Faithfulness | ≥ 0,9 | majeur |

**(3) Quand utiliser quoi.** Exact match pour verdicts et montants, règles pour la forme, rubric humaine pour la vérité terrain, paires pour comparer deux versions, LLM-as-judge pour l'échelle après calibration.

**(4) L'accord entre annotateurs et la calibration du juge.** Deux juristes annotent le même échantillon (kappa de Cohen), puis le juge doit atteindre un kappa d'au moins 0,6 avec la référence arbitrée.

**(5) La pyramide d'évaluation**

<p align="center">
  <img src="christsyl-hodonou/49-exercice-63.png" alt="Schéma : Exercice 63 — Deterministic, human et model-based evals" width="308">
</p>

Les contrôles bon marché passent en premier. **Une moyenne globale ne doit pas masquer un échec critique** : 98 % de moyenne peut cacher 2 % de faux « conforme ».

---

## Exercice 64 — Benchmarking, Ragas, DeepEval et regression testing

- **Besoin / capacité :** détecter et localiser toute régression avant la production.
- **Choix :** un benchmark versionné, Ragas par étage et DeepEval par composant. Un gate de régression et une ablation.
- **Pourquoi pas les autres options :** livrer quatre changements ensemble.
- **Compromis :** une évaluation par changement.
- **Risque principal et contrôle :** une régression non attribuée ; un changement à la fois.
- **Preuve attendue :** une CI bloquante et un rapport d'ablation.
- **Niveau démontré :** N4

**(1) Le benchmark interne.** Un dev pour régler, un test gelé pour les releases, des cas critiques, un index figé et une baseline avec intervalles de confiance.

**(2) Ragas pour séparer retrieval et génération**

Context precision et context recall évaluent le retrieval (avec une référence), faithfulness et response relevancy la génération. **Les limites du juge LLM** (variance, biais, coût) imposent un juge épinglé et plusieurs exécutions.

**(3) DeepEval pour des assertions façon pytest.** `assert_test` de bout en bout, spans par composant, et trajectoire d'agent (tool correctness, plan adherence).

**(4) La logique du test de régression**

```python
assert all(candidat.ok(c) for c in cas_critiques)
for m in METRIQUES:
    assert c.moyenne >= SEUIL_ABSOLU[m]
    assert c.ic95_bas - b.moyenne >= -DELTA_AUTORISE[m]
```

J'exige zéro régression critique, chaque métrique au-dessus de son seuil absolu, et une baisse dans le delta autorisé même avec la borne pessimiste de l'intervalle de confiance.

**(5) L'ablation : un seul changement à la fois**

<p align="center">
  <img src="christsyl-hodonou/50-exercice-64.png" alt="Schéma : Exercice 64 — Benchmarking, Ragas, DeepEval et regression testing" width="860">
</p>

Une chute du context recall en B1 accuse le chunking, en B2 l'embedding ; une baisse de faithfulness en B3 le prompt, de tool correctness en B4 les outils. Le score final dit « ça baisse », l'ablation dit où.

---

## Exercice 65 — Continuous evaluation en production

- **Besoin / capacité :** prouver la qualité en production dans un budget.
- **Choix :** déterministe sur 100 %, juge sur échantillon, humain sur les risques. Puis alertes, nouveaux goldens et règles de rollback.
- **Pourquoi pas les autres options :** un juge sur 100 % coûte trop.
- **Compromis :** un échantillonnage intelligent.
- **Risque principal et contrôle :** optimiser sur son propre juge ; vérité terrain humaine.
- **Preuve attendue :** le temps de détection d'une régression.
- **Niveau démontré :** N4

**(1) La boucle**

<p align="center">
  <img src="christsyl-hodonou/51-exercice-65.png" alt="Schéma : Exercice 65 — Continuous evaluation en production" width="604">
</p>

**(2) Que mesurer, sur quelle part du trafic**

Sur 100 % : schéma, citations, PII, erreurs d'outils, latence, coût, abstention. Sur environ 5 % stratifié plus les faibles confiances : faithfulness par juge calibré. Sur environ 1 % plus les cas signalés : relecture humaine du raisonnement. Les incidents et cas à risque ont un audit humain approfondi.

**(3) Vie privée et séparation.** Base légale couverte dans l'AIPD, redaction avant tout stockage, juge dans notre périmètre (auto-hébergé ou sous DPA), rétention limitée, et cas ajoutés au golden set anonymisés ou réécrits en synthétique.

**(4) Détection de dérive, seuils, budget et calibration.** Fenêtres glissantes contre une baseline, budget mensuel, calibration mensuelle du juge.

**(5) Éviter les pièges.** Je n'optimise pas sur les notes de mon propre juge, les cas de production vont dans le dev et le test reste gelé, et des métriques garde-fous évitent Goodhart. **Quand rollback, renforcer le HITL ou suspendre :** rollback si une métrique critique est franchie après un changement de version, HITL renforcé si la qualité baisse sans cause claire, kill switch en cas de problème de confidentialité.

---

# Systèmes IA de production

## Exercice 66 — Authentication, rate limiting, cost control et caching

- **Besoin / capacité :** n'admettre que des requêtes légitimes et budgétées.
- **Choix :** authentification, token buckets et concurrence au gateway, puis réservation de coût. Caches scopés au tenant.
- **Pourquoi pas les autres options :** découvrir le dépassement sur la facture.
- **Compromis :** des 429 à expliquer.
- **Risque principal et contrôle :** déni de portefeuille ; réservation avant exécution.
- **Preuve attendue :** 500 analyses sans dépassement ni fuite.
- **Niveau démontré :** N4

**(1) Le chemin d'admission**

<p align="center">
  <img src="christsyl-hodonou/52-exercice-66.png" alt="Schéma : Exercice 66 — Authentication, rate limiting, cost control et caching" width="813">
</p>

L'authentification dit qui tu es (OIDC, clé d'API ou mTLS), l'autorisation ce que tu as le droit de faire (tenant, rôle, document).

**(2) Le rate limiting.** Token bucket par clé, 5 analyses parallèles par tenant, 200 pages max. La concurrence aurait arrêté les 500 analyses.

**(3) Le contrôle des coûts.** J'estime avant l'exécution (pages × tokens × prix), je réserve ce montant comme une pré-autorisation bancaire (pas de budget, pas d'analyse), puis je comptabilise le réel. Alertes à 50, 80 et 100 %, et à 100 % arrêt net ou route dégradée.

**(4) Les caches**

| Cache | Clé | Interdit |
| --- | --- | --- |
| Prompt / prefix | préfixe stable | données client dans le préfixe |
| Retrieval | `tenant` + empreinte d'ACL + version de l'index + requête | partage entre tenants |
| Réponse | question + versions, textes publics DORA seulement | verdicts sur un contrat, PII |

**(5) Les protections.** Tenant dans toutes les clés, idempotence contre le rejeu, quotas contre le *denial-of-wallet*. **Une UX explicable :** le 429 dit pourquoi.

---

## Exercice 67 — Queues, background jobs et scaling

- **Besoin / capacité :** traiter des analyses longues sans doublons.
- **Choix :** une API 202 avec `job_id`, une file et des workers. Backoff avec jitter, DLQ et idempotence.
- **Pourquoi pas les autres options :** une connexion de deux minutes crée des doublons.
- **Compromis :** une expérience asynchrone.
- **Risque principal et contrôle :** des doublons ; clé d'idempotence.
- **Preuve attendue :** zéro doublon sous charge.
- **Niveau démontré :** N4

**(1) Séparer le synchrone du long**

<p align="center">
  <img src="christsyl-hodonou/53-exercice-67.png" alt="Schéma : Exercice 67 — Queues, background jobs et scaling" width="860">
</p>

Le chemin synchrone authentifie, valide et répond `202 Accepted` avec un `job_id` ; le travail long se fait en arrière-plan.

**(2) Le contenu d'un job**

```json
{"job_id": "01JF8…", "tenant_id": "assurea",
 "document_ref": {"uri": "sharepoint://contrats/C-2041.pdf", "sha256": "9b1e…"},
 "idempotency_key": "C-2041:9b1e:dora-risk@4"}
```

**Pas de contrat complet dans la file** : limites de taille des brokers, PII copiées dans un système de plus et à chaque retry, ACL impossibles à appliquer. Le worker lit le document à sa source avec les droits de l'utilisateur.

**(3) Fiabilité du traitement.** Backoff avec jitter, DLQ, checkpoints, et une clé d'idempotence par effet de bord : un seul ticket.

**(4) L'autoscaling.** Sur la profondeur de file et l'âge des jobs, avec un pool GPU chaud.

**(5) Backpressure, priorités, équité et résultats partiels.** Files bornées avec `Retry-After`, interactif d'abord, poids par tenant, résultats « partiels » sans effet de bord.

---

## Exercice 68 — Reliability et incident response

- **Besoin / capacité :** rester sûr et juste pendant des pannes multiples.
- **Choix :** SLO avec budgets d'erreur, résilience et kill switches. Une priorité écrite et des game days.
- **Pourquoi pas les autres options :** improviser.
- **Compromis :** du temps de préparation.
- **Risque principal et contrôle :** sacrifier la confidentialité ; ordre de priorité écrit.
- **Preuve attendue :** un game day avec RTO tenu.
- **Niveau démontré :** N4

**(1) SLI, SLO et budgets d'erreur**

Disponibilité 99,5 % sur 28 jours, latence p95 < 8 s, jobs p95 < 5 min. La confidentialité n'a pas de budget d'erreur.

**(2) Les patterns de résilience.** Timeouts, circuit breakers, bulkheads, retries bornés, fallbacks marqués, délestage et kill switches.

**(3) Le plan de réponse à incident**

<p align="center">
  <img src="christsyl-hodonou/54-exercice-68.png" alt="Schéma : Exercice 68 — Reliability et incident response" width="308">
</p>

Un *incident commander*, le DPO pour une notification CNIL sous 72 h, et une déclaration DORA si l'incident TIC est majeur.

**(4) L'ordre de priorité quand tout se dégrade**

**Confidentialité > justesse des verdicts > disponibilité > coût.**

1. PII dans les traces : kill switch sur l'export, purge et évaluation avec le DPO.
2. Verdicts dégradés : aucun verdict du fallback sans validation humaine.
3. File à 20 000 jobs : délestage et priorité à l'interactif.
4. Coûts des retries : budget de retries et pause du batch.

**(5) Tester avant l'incident.** Game days sur panne fournisseur, index corrompu et fuite de secret, avec RTO et RPO par composant.

---

# Synthèse — l'architecture finale

<p align="center">
  <img src="christsyl-hodonou/55-synthese-architecture-finale.png" alt="Schéma : Synthèse — l'architecture finale" width="860">
</p>

Chaque bloc renvoie aux exercices où la décision est justifiée. Je retiens quatre idées : on choisit le besoin avant l'outil, la vérité se contrôle hors du modèle, l'humain décide et répond des verdicts, et ce qui n'est pas mesuré, versionné et tracé ne peut pas être défendu devant un auditeur.
