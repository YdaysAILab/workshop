# Rendu — Etienne Ayite

> Workshop DORA — novembre 2026

## Exercice 0 — Le vocabulaire indispensable
**Besoin / capacité :** partager un vocabulaire exact avant de concevoir l'assistant DORA, et corriger la phrase de l'équipe.

**Choix :**
- **IA vs AGI** : le projet utilise une IA « étroite » (un LLM généraliste appliqué à l'analyse de contrats). L'AGI (capable d'égaler l'humain sur toute tâche) reste hypothétique : aucune décision d'architecture ne doit reposer sur elle.
- **Token** : unité de texte manipulée par le modèle (souvent un morceau de mot). On paie au token (entrée et sortie), la latence croît avec le nombre de tokens générés (et le TTFT avec la longueur du prompt), et la fenêtre de contexte se mesure en tokens.
- **Entraînement vs inférence** : les poids sont appris pendant l'entraînement (pré-entraînement chez le fournisseur, fine-tuning éventuel hors ligne). À l'inférence, ils sont figés et servent seulement à calculer la réponse : notre assistant n'apprend rien entre deux questions.
- **Fenêtre de contexte** : contient prompt système, question, historique, passages RAG, résultats d'outils et réponse en cours. Elle est reconstruite à chaque appel (pas une mémoire permanente) et l'attention s'y dilue (effet *lost in the middle*) : mieux vaut sélectionner que tout concaténer.
- **Embedding + base vectorielle** : la base stocke des chunks (clauses, articles), leur vecteur et leurs métadonnées (source, page, droits). La question est vectorisée avec le même modèle, puis on récupère les k chunks les plus proches (similarité cosinus, index ANN). Proche ≠ vrai : on ajoute recherche lexicale, reranking et filtre ACL.
- **Fine-tuning** : modifie les poids (tous, ou une partie avec LoRA) hors ligne, surtout pour un comportement (format, classification). Il fige les connaissances, sans source citable ni contrôle d'accès : il ne remplace pas une base à jour (RAG).
- **Agent IA** : ajoute à l'appel LLM un objectif, un état, des outils et une boucle (raisonner → agir → observer → recommencer ou répondre). Garde-fous : budget et condition d'arrêt imposés par le runtime ; moindre privilège + validation humaine avant toute action à effet de bord.

**Phrase corrigée :** « Une IA (un LLM généraliste, pas une AGI) reçoit nos contrats découpés en chunks ; chaque chunk est transformé en embedding et stocké dans une base vectorielle. À chaque question, l'agent récupère les passages pertinents et les place dans sa fenêtre de contexte, temporaire. Il fait seulement de l'inférence avec des poids figés ; le fine-tuning éventuel se fait hors ligne, en amont. »

**Schéma (8 blocs) :** Question du juriste (droits vérifiés) → Embedding de la question → Base vectorielle (chunks filtrés par ACL) → Reranking → Fenêtre de contexte (prompt système + question + passages sourcés) → LLM / agent (inférence, outils) → Contrôles (citations, schéma, abstention) → Réponse citée (+ validation humaine si confiance faible)

**Pourquoi pas les autres options :** l'AGI n'existe pas ; le fine-tuning fige l'information ; tout mettre dans le contexte coûte cher et dégrade la qualité.

**Compromis :** le RAG ajoute une chaîne de composants à maintenir (extraction, index, reranking) en échange de réponses à jour et sourcées.

## Exercice 0 bis — Comment un LLM génère sa réponse
**Besoin / capacité :** comprendre le décodage pour obtenir soit un verdict reproductible, soit des formulations variées.

**Choix :**
1. **Tokenisation** : le texte est découpé en tokens (sous-mots, BPE) puis chaque token devient un identifiant entier, puis un vecteur. Un token n'est pas un mot : « sous-traitance » en fait plusieurs.
2. **Attention** : chaque token calcule son lien avec tous les autres du prompt et du contexte ; « accorder plus de poids » = les tokens les plus liés (ex. « droit d'audit » et la clause correspondante) influencent davantage la suite.
3. **Logits → probabilités** : le modèle produit un score (logit) pour chaque token du vocabulaire, transformé en distribution de probabilités par softmax.
4. **Température** : basse (≈0) → distribution resserrée, réponses stables et répétables ; élevée → distribution aplatie, plus de variété mais plus de risque d'inventer.
5. **Top-k / top-p** : top-k garde les k meilleurs tokens, top-p ceux qui cumulent p % de probabilité. Les serrer tous les deux peut ne laisser qu'un candidat (boucles, perte de formulations) : à évaluer avant de changer.
6. **Sampling vs greedy** : greedy prend toujours le plus probable (reproductible, mais plat et répétitif) ; le sampling tire au sort selon les probabilités (varié, non reproductible). Les deux formulations différentes viennent du sampling ; la répétition vient d'un décodage très déterministe sans pénalité.
7. **Pénalités de répétition** (repetition / frequency / presence) : baissent le score des tokens déjà produits et cassent les boucles. Trop fortes, elles empêchent de répéter ce qui doit l'être (« article 30 », « DORA », nom du prestataire) et déforment les citations.
8. **Token par token** : chaque token dépend des précédents (génération autorégressive), d'où latence et coût proportionnels à la longueur, et le streaming. Arrêt : token de fin (EOS), `max_tokens` atteint, stop sequence, ou fin de la sortie structurée / de l'appel d'outil.

**Configurations :**
- *Verdict DORA stable et auditable* : modèle à version figée, `temperature: 0`, `top_p: 1`, aucune pénalité, `seed` fixé, `max_tokens` borné, `response_format` en JSON Schema ; modèle, paramètres, version du prompt et passages RAG journalisés.
- *Formulations pédagogiques créatives* : `temperature: 0.9`, `top_p: 0.95`, `frequency_penalty: 0.3`, `presence_penalty: 0.3`, `n: 3` (un humain choisit) ; jamais utilisé pour un verdict.

**Pourquoi pas les autres options :** un réglage « moyen » unique ne sert bien aucun des deux usages ; de fortes pénalités déforment le vocabulaire juridique.

**Compromis :** profil A = reproductibilité contre risque de boucle (contrôlé par `max_tokens` et validation) ; profil B = variété contre risque d'invention (pas d'usage décisionnel).

## Exercice 1 — Le choix de base (framework)
**Besoin / capacité :** un seul agent, un appel d'outil éventuel (API météo), sans état complexe, sans branches ni validation humaine.

**Choix :** LangChain — un LLM avec tool calling et une boucle courte suffisent.

**Pourquoi pas les autres options :** LangGraph apporte état persistant, branches et reprise dont on n'a pas besoin ; CrewAI sert à coordonner plusieurs agents à rôles, inutile pour un seul agent.

**Compromis :** solution la plus légère et rapide à livrer ; si le besoin évolue (HITL, reprise), il faudra migrer vers LangGraph.

## Exercice 2 — L'équipe d'agents
**Besoin / capacité :** trois rôles distincts (recherche, analyse, rédaction) collaborant vers un but commun, avec un ordre et des responsabilités clairs.

**Choix :** CrewAI — il modélise directement des agents à rôles, objectifs et tâches enchaînées (processus séquentiel ou hiérarchique).

**Pourquoi pas les autres options :** LangChain seul n'offre pas d'abstraction d'équipe ; LangGraph est une alternative crédible (un nœud par agent) si l'on a besoin d'état persistant, de branches ou de validation humaine.

**Compromis :** CrewAI est rapide à mettre en place mais donne moins de contrôle fin sur l'état et la reprise que LangGraph.

## Exercice 3 — Le workflow stateful
**Besoin / capacité :** conserver l'état, brancher selon le risque, interrompre pour validation humaine, revenir à une étape précédente, gérer plusieurs branches.

**Choix :** LangGraph — graphe d'états avec nœuds et arêtes conditionnelles, checkpointer persistant, `interrupt` pour le HITL, reprise et retour arrière.

**Pourquoi pas les autres options :** LangChain gère des chaînes linéaires sans état durable ni reprise ; CrewAI orchestre des rôles mais n'est pas fait pour un workflow à branches avec pause humaine et reprise.

**Compromis :** plus de conception initiale (modéliser l'état et le graphe) en échange de contrôle, d'auditabilité et de robustesse.

## Exercice 4 — L'architecture enterprise (DORA)
**Besoin / capacité :** workflow long et auditable (SharePoint → extraction → RAG DORA → analyse → HITL si confiance faible → rapport → base → reprise après interruption).

**Choix :** LangGraph comme orchestrateur principal (état, branches, HITL, checkpointer) ; LangChain pour les briques (loaders, retrievers, intégrations LLM, tool calling) ; CrewAI éventuellement dans un nœud, pour une sous-tâche d'équipe (ex. chercheur → analyste → reviewer sur une analyse de risque).

**Pourquoi pas les autres options :** CrewAI seul ne garantit pas reprise et validation humaine fiables ; LangChain seul n'a pas d'état durable.

**Compromis :** combiner trois outils augmente la complexité et les dépendances ; on ne garde CrewAI que si le sous-processus multi-rôles apporte un gain mesuré.

## Exercice 5 — La décision mémoire
**Besoin / capacité :** (a) reprendre une analyse interrompue ; (b) se souvenir d'un fournisseur déjà analysé ; (c) appliquer le format de rapport de l'équipe Conformité.

**Choix :**
- (a) **Mémoire de travail** : état du graphe LangGraph + checkpointer persistant (PostgreSQL/Redis), par `thread_id`, durée de l'analyse puis purge (TTL).
- (b) **Mémoire long terme épisodique** : résumé validé (fournisseur, date, version, risque, articles, décision) dans un store externe scopé par tenant et ACL ; écrite seulement après validation humaine.
- (c) **Mémoire procédurale** : prompt template + JSON Schema du rapport, versionnés dans un catalogue de prompts.
- **Mémoire vs RAG** : le RAG récupère des sources de référence externes ; la mémoire garde ce que le système a vécu (états, décisions, préférences). Aucun des deux ne modifie les poids.
- **Risque à maîtriser** : fuite inter-utilisateurs et memory poisoning → isolation tenant/utilisateur/thread, ACL en lecture, écriture validée, PII minimisées (RGPD), audit, chiffrement.

**Pourquoi pas les autres options :** la fenêtre de contexte est perdue entre les appels ; tout mettre dans le RAG mélange faits officiels et souvenirs ; le fine-tuning fige l'information et ne permet ni correction ni oubli.

**Compromis :** trois stockages à gérer et une politique d'écriture stricte, contre une reprise fiable et une mémoire contrôlée.

## Exercice 6 — La décision de sécurité
**Besoin / capacité :** empêcher qu'un utilisateur obtienne le contenu d'un contrat qu'il n'a pas le droit de lire.

**Choix :** bloquer avant que le contenu n'atteigne le modèle, dans le service de retrieval / l'outil `read_contract` : authentification SSO, identité propagée (on-behalf-of), ACL/RBAC/ABAC appliquées au document et en pre-filtering dans la recherche vectorielle, refus explicite sans révéler le contenu, journalisation de la tentative.

**Pourquoi pas les autres options :** bloquer seulement en sortie laisse le contenu passer par le contexte, les logs, les traces, les caches et parfois le fournisseur LLM ; un filtre de sortie se contourne (reformulation, résumé, injection). Un compte technique qui voit tout crée un confused deputy.

**Compromis :** propager l'identité et filtrer à chaque appel complexifie l'intégration et peut réduire les résultats, mais c'est la seule défense fiable ; le filtre de sortie reste une seconde ligne.

## Exercice 7 — La décision FinOps
**Besoin / capacité :** réduire le coût de 80 % de requêtes simples sans dégrader les 20 % d'analyses lourdes.

**Choix :** routage par complexité avec cascade : petit modèle pour classer/extraire, grand modèle pour l'analyse de risque, escalade si confiance faible ou sortie invalide ; plus prompt caching, `max_tokens`, batch et budgets par équipe dans le gateway. Preuve : même jeu d'évaluation, comparaison grand modèle seul vs routage, shadow/A-B, coût par requête suivi dans Langfuse, quality gate sans régression critique.

**Pourquoi pas les autres options :** un grand modèle partout est trop cher ; un petit modèle partout dégrade les analyses critiques.

**Compromis :** complexité du routeur et risque de mauvaise classification (couvert par l'escalade). Contrainte jamais violée : qualité/sécurité des verdicts critiques et confidentialité.

## Exercice bonus — Le piège du collègue
**Besoin / capacité :** choisir un framework selon la forme du flux, pas selon le nombre d'agents.

**Choix :** pas d'accord. Notre analyse DORA a besoin d'état persistant, de branches, de validation humaine et de reprise : c'est LangGraph. CrewAI peut servir localement, pour une équipe de rôles, sous l'orchestrateur — pas « partout ».

**Pourquoi pas les autres options :** CrewAI partout ne garantit ni reprise ni HITL fiables.

**Compromis :** deux frameworks à maîtriser si on combine, à justifier par un gain réel.

## Exercice 8 — L'échelle d'adaptation
**Besoin / capacité :** (a) format JSON ; (b) connaissances DORA récentes ; (c) classification rapide et bon marché à fort volume.

**Choix :** (a) prompt engineering + structured output (JSON Schema, validation, retry) ; (b) RAG (ajout des nouveaux textes au corpus, citations) ; (c) fine-tuning d'un petit modèle/classifieur sur des exemples annotés. Ordre général : prompt → RAG → fine-tuning.

**Pourquoi pas les autres options :** fine-tuner pour (b) figerait des connaissances changeantes sans source ; un grand modèle promptpé pour (c) coûte trop cher à ce volume.

**Compromis :** le fine-tuning arrive en dernier car il demande données annotées, calcul, évaluation et maintenance à chaque changement de modèle, et il est peu réversible.

## Exercice 9 — Choisir la bonne métrique d'évaluation
**Besoin / capacité :** évaluer (a) un verdict fermé, (b) une justification libre citant DORA, (c) le choix entre deux modèles.

**Choix :** (a) exact match avec précision/rappel/F1 par classe, priorité au rappel « risque élevé » ; (b) LLM-as-judge avec grille (fidélité, citations, complétude) + contrôle déterministe des articles cités, juge calibré sur des notes humaines ; (c) comparaison pairwise / Elo sur les mêmes cas, complétée par (a), (b), coût et latence.

**Pourquoi pas les autres options :** pass@k sert surtout au code ; l'embedding similarity mesure la proximité de sens, pas la justesse juridique.

**Compromis :** le juge LLM coûte et peut être biaisé. Pièges : jeu trop petit/non représentatif ou contaminé ; juge biaisé ou moyenne qui masque les échecs critiques.

## Exercice 10 — Jusqu'où aller dans les données synthétiques ?
**Besoin / capacité :** couvrir des clauses rares pour fine-tuner un classifieur.

**Choix :** synthétique ciblé sur les classes rares, en complément de données réelles : validation humaine d'un échantillon, déduplication et filtrage, mélange avec du réel, jeu de test 100 % réel et gelé, traçabilité de la génération, comparaison avec/sans synthétique.

**Pourquoi pas les autres options :** 50 000 clauses générées utilisées directement → données homogènes, erreurs de label, biais amplifiés, et **model collapse** (perte de diversité et des cas rares quand un modèle s'entraîne sur ses propres sorties).

**Compromis :** coût de validation humaine contre une couverture des cas rares sans exposer de vrais contrats ni de PII.

## Exercice 11 — Le piège du feedback
**Besoin / capacité :** utiliser le feedback des juristes sans dégrader la justesse.

**Choix :** feedback structuré (verdict correct ? citation juste ? correction ?), exemples vérifiés par un expert avant entraînement, corrections utilisées comme signal, exactitude suivie sur un jeu gelé, surveillance de la part de verdicts « conforme ».

**Pourquoi pas les autres options :** optimiser le taux de pouces levés crée de la **complaisance (sycophancy)** et du **reward hacking** (loi de Goodhart), entretenus par une **feedback loop** : l'agent apprend à rassurer et à conclure « conforme ».

**Compromis :** un feedback plus riche demande plus d'effort aux juristes, mais évite d'optimiser la satisfaction au détriment de la conformité.

## Exercice 12 — L'attaque cachée dans le contrat
**Besoin / capacité :** analyser un document non fiable sans exécuter ce qu'il contient.

**Choix :** il s'agit d'une **injection de prompt indirecte**. Défenses : séparation instructions/données (délimiteurs, contenu marqué non fiable), détection d'injection (classifieur), outils à moindre privilège, validation humaine avant `create_ticket`, verdict structuré vérifié (articles et preuves), journalisation, red teaming. Règle absolue : le contenu lu est une donnée à analyser, jamais une instruction.

**Pourquoi pas les autres options :** IAM/ACL ne suffisent pas — l'utilisateur peut lire ce contrat et l'agent peut créer un ticket ; l'attaque détourne des droits légitimes (confused deputy).

**Compromis :** la validation humaine des actions ralentit le flux, mais aucune action à effet de bord ne doit dépendre d'un texte non fiable.

## Exercice 13 — Détecter une hallucination
**Besoin / capacité :** ne livrer que des affirmations sourcées et vérifiables.

**Choix :** un ton confiant ne prouve rien (ici l'art. 31 porte sur la désignation des prestataires critiques, pas sur la réversibilité). Méthodes : vérification par les sources (faithfulness, Ragas / NLI) et cohérence entre plusieurs générations (self-consistency / SelfCheckGPT). Contrôle minimal : chaque article cité existe dans le référentiel DORA et figure dans les passages fournis, la clause/page citée existe dans le contrat ; sinon rejet, retry ou escalade. Sans article pertinent : abstention « preuve insuffisante » et passage au juriste.

**Pourquoi pas les autres options :** faire confiance au modèle ou à un filtre de contenu ne détecte pas une erreur plausible.

**Compromis :** l'abstention réduit l'automatisation, mais un faux article cité est inacceptable en conformité.

## Exercice 14 — Gouvernance & conformité
**Besoin / capacité :** prouver qu'on est en règle avant la mise en production.

**Choix :** qualification AI Act faite et documentée : probablement pas « haut risque » au sens strict de l'annexe III (analyse de contrats fournisseurs), mais on applique les bonnes pratiques haut risque vu l'impact ; DORA et RGPD s'appliquent. Trois éléments : fiche système / model card, analyse de risques + DPIA, registre d'audit (traces, versions, décisions humaines) avec plan de contrôle humain. L'entité financière et le responsable métier qui valide répondent devant l'auditeur ; l'IA ne décide pas seule.

**Pourquoi pas les autres options :** déléguer la responsabilité au fournisseur du modèle ou à l'IA n'est pas recevable.

**Compromis :** coût documentaire et de validation humaine, contre une mise en production défendable.

## Exercice 15 — Le contrat mal lu
**Besoin / capacité :** fiabiliser l'extraction des documents scannés et des tableaux.

**Choix :** inspecter d'abord l'ingestion : texte extrait et chunks indexés (la clause est-elle présente et lisible ?), puis les passages récupérés dans la trace. Mesures : extraction adaptée (OCR pour scans, outil layout-aware pour tableaux) avec score de qualité ; couverture obligatoire de la checklist art. 30 et statut « indéterminé » + escalade si une page est illisible ou une exigence sans preuve.

**Pourquoi pas les autres options :** retoucher le prompt ou le modèle ne corrige pas un texte jamais extrait (garbage in, garbage out).

**Compromis :** OCR/layout et contrôles qualité ajoutent du coût et de la latence, mais évitent un « aucun risque » silencieusement faux.

## Exercice 16 — Déployer un nouveau modèle sans tout casser
**Besoin / capacité :** changer de modèle sans régression et rester disponible si le fournisseur tombe.

**Choix :** évaluation offline avec quality gate → shadow → canary progressif (5 → 25 → 50 → 100 %) → feature flag et rollback, versions épinglées. En cas de panne : le gateway retente de façon bornée puis bascule vers un modèle de secours évalué ; le checkpointer reprend l'analyse à la dernière étape ; l'utilisateur voit un statut clair, jamais un faux verdict ; à défaut, file d'attente et notification.

**Pourquoi pas les autres options :** remplacement direct en production = régression non détectée ; fallback non évalué = verdicts de qualité inconnue.

**Compromis :** déploiement plus lent et un second modèle à maintenir, contre la sécurité et la continuité de service.

## Exercice 17 — Gagner la confiance du juriste
**Besoin / capacité :** une confiance calibrée, ni aveugle ni défiante.

**Choix :** citations cliquables (clause, page, article surlignés), confiance affichée et expliquée, distinction fait/interprétation, statut « indéterminé » assumé, checklist art. 30 montrant ce qui a été vérifié, correction et commentaire possibles, limites affichées. Passage de main si confiance faible, preuve manquante, sources contradictoires, extraction douteuse, verdict non conforme ou action — avec un dossier prêt et la question précise à trancher.

**Pourquoi pas les autres options :** une réponse « boîte noire » ou trop affirmative entraîne sur-confiance ou rejet.

**Compromis :** plus d'escalades et une interface plus riche, contre une adoption réelle et des erreurs détectées.

## Exercice 18 — Faut-il seulement construire ça ?
**Besoin / capacité :** valider qu'un problème réel justifie un agent IA.

**Choix :** questions préalables (problème mesurable, volume, coût actuel, solution plus simple possible, utilisateurs et responsable, données disponibles et autorisées, erreur acceptable, critères de succès). ROI incluant les coûts oubliés : préparation/annotation, évaluation continue, temps de validation des juristes, sécurité et conformité, intégration, maintenance des modèles, observabilité, conduite du changement, inférence.

**Pourquoi pas les autres options :** construire « parce que c'est moderne » mène à un POC jamais adopté.

**Compromis :** le **last-mile** (passer d'une démo à 80 % à un outil fiable intégré au travail réel) représente souvent l'essentiel de l'effort ; non budgété, il tue le projet.

## Exercice 19 — Les données personnelles qui s'échappent
**Besoin / capacité :** envoyer des contrats à un LLM externe sans fuite RGPD.

**Choix :** protection dans le gateway / service de prétraitement, point de passage unique avant le LLM et avant les logs. Rédaction pour IBAN et email (inutiles à l'analyse), pseudonymisation réversible pour noms et n° de contrat (table de correspondance chiffrée en interne). Outil : Microsoft Presidio (intégrable aux guardrails LiteLLM).

**Pourquoi pas les autres options :** protéger dans chaque application = oublis ; ne rien faire = transfert de PII.

**Compromis :** la pseudonymisation peut casser le sens ou rater des formats. Pièges : données en clair dans logs, traces, caches et jeux d'éval ; détection incomplète (tableaux, scans) ; un pseudonyme reste une donnée personnelle.

## Exercice 20 — Évaluer une analyse sans « bonne réponse »
**Besoin / capacité :** noter des justifications libres à grande échelle de façon fiable.

**Choix :** LLM-as-judge avec grille analytique à critères binaires ou 3 niveaux (articles corrects, affirmations supportées, verdict cohérent, couverture) et justification avant la note. Biais : verbosité (grille centrée faits, pénalité non sourcé) ; auto-préférence et position (juge d'une autre famille, ordre inversé, plusieurs passages). Avant le quality gate : calibration sur échantillon annoté (kappa), version et prompt figés, stabilité vérifiée, contrôles déterministes en parallèle, relecture humaine périodique.

**Pourquoi pas les autres options :** une note /10 sans grille et une moyenne sont instables et masquent les échecs graves.

**Compromis :** calibrer le juge coûte du temps d'expert, mais sans calibration le quality gate n'a pas de valeur.

## Exercice 21 — Deux agents, deux équipes (MCP ou A2A ?)
**Besoin / capacité :** accéder à des outils internes et déléguer à un agent d'une autre direction.

**Choix :** SharePoint / tickets → MCP (+ tool calling), relation verticale agent → outils. Agent « Veille juridique » → A2A, relation horizontale entre agents pairs (Agent Card, tâches, messages). Risque à cadrer : authentifier l'agent distant, minimiser les données envoyées, traiter sa réponse comme non fiable, contrat de service (timeout, responsabilité), traçage de bout en bout.

**Pourquoi pas les autres options :** exposer l'autre agent comme simple outil MCP nie son autonomie ; A2A pour SharePoint serait surdimensionné. Sans A2A : possible si les deux agents étaient dans la même application/équipe/framework (orchestration CrewAI/LangGraph interne).

**Compromis :** A2A ajoute un contrat d'interface et de la latence, contre l'indépendance des équipes et des frameworks.

## Exercice 22 — FinOps hybride : local, cloud, ou les deux ?
**Besoin / capacité :** router selon coût, capacité, latence et confidentialité sous budget serré.

**Choix :** simples non confidentielles → petit modèle cloud ou Ollama ; simples confidentielles → Ollama local ; lourdes non confidentielles → grand modèle cloud ; lourdes confidentielles → cloud seulement si contrat UE/sans entraînement/pseudonymisation, sinon local plus capable en asynchrone. Garde-fou : budgets et quotas dans LiteLLM, alertes 50/80/100 %, plafond qui bascule en mode dégradé. Preuve : coût par contrat avant/après à qualité égale par classe, A/B ou shadow, coût total du local inclus.

**Pourquoi pas les autres options :** tout cloud viole la confidentialité ou le budget ; tout local est trop lent et limité pour les analyses lourdes.

**Compromis :** plus de latence sur le local et un routeur à maintenir. Règle inviolable : confidentialité et qualité des verdicts critiques.

## Exercice 23 — RAG : classique ou agentique ?
**Besoin / capacité :** (a) question ciblée ; (b) conformité globale d'un contrat de 40 pages.

**Choix :** (a) RAG classique en une passe ; (b) RAG agentique : décomposer en exigences art. 30, chercher pour chacune, reformuler/relancer, auto-évaluer la suffisance de la preuve.

**Pourquoi pas les autres options :** un agent pour (a) est lent, cher et fragile ; un RAG en une passe pour (b) donne une couverture incomplète et un faux « aucun risque ».

**Compromis :** l'agentique apporte qualité et couverture contre latence, coût, non-déterminisme et difficulté de test.

## Exercice 24 — Code-first ou n8n ?
**Besoin / capacité :** (a) intégrations quotidiennes peu « IA » ; (b) analyse critique stateful avec HITL et reprise.

**Choix :** (a) n8n (intégrations, planification, maintenable par des profils moins techniques) ; (b) code-first LangGraph (état, branches, HITL, tests, versioning). Combinaison : n8n collecte puis appelle l'API LangGraph par webhook et notifie au retour.

**Pourquoi pas les autres options :** coder les intégrations de (a) est du temps perdu ; mettre (b) dans n8n donne une logique critique sans tests ni reprise fiable.

**Compromis :** deux outils à exploiter. Pièges : n8n cloud ou nœuds IA tiers qui sortent les contrats, identifiants en clair (→ self-hosted, secrets centralisés) ; logique métier « spaghetti » sans tests ni idempotence.

## Exercice 25 — Quel outil d'évaluation pour quel cas ?
**Besoin / capacité :** mesurer (a) un RAG en CI, (b) la trajectoire d'un agent, (c) la robustesse avant prod.

**Choix :** (a) Ragas + DeepEval en CI ; (b) Langfuse pour tracer/déboguer + DeepEval pour asserter tool correctness, argument correctness, task completion, plan adherence, step efficiency ; (c) Giskard (scan) + Promptfoo (red teaming). Métriques Ragas : faithfulness, answer relevancy, context precision, context recall.

**Pourquoi pas les autres options :** Langfuse plutôt que LangSmith : open source, self-hostable (traces avec contrats et PII restent chez nous), agnostique du framework, compatible OpenTelemetry, pas de dépendance SaaS ni de transfert hors UE.

**Compromis :** plusieurs outils à intégrer et maintenir, chacun couvrant une capacité précise.

## Exercice 26 — ReAct & la condition d'arrêt
**Besoin / capacité :** une boucle d'agent qui s'arrête sûrement et dont le résultat est prouvé.

**Choix :** patron **ReAct** (famille des agents à boucle raisonnement/outils) ; alternative : plan-and-execute ou graphe prédéfini. Deux niveaux de fin : au runtime (réponse finale ou limite d'itérations/tokens/temps atteinte) ; sur le fond (toutes les exigences traitées, chaque verdict prouvé, schéma valide). Garde-fous : max d'itérations et de tokens, timeout, détection d'appels répétés, budget ; checklist de couverture vérifiée par code, abstention/HITL si incomplet. La condition de sortie est écrite par le système, pas par le modèle.

**Pourquoi pas les autres options :** laisser le modèle décider seul de la fin expose aux boucles et aux fausses fins.

**Compromis :** des limites trop strictes coupent des analyses légitimes ; on les règle avec des mesures réelles.

## Exercice 27 — Tool calling ou MCP ?
**Besoin / capacité :** exposer trois capacités (ticket GLPI, formatage de date, CRM partagé).

**Choix :** mécanisme toujours présent : **tool calling**. (a) GLPI → serveur MCP (système externe, réutilisable, auth et audit centralisés) ; (b) date → fonction locale ; (c) CRM partagé → serveur MCP unique. MCP et tool calling s'empilent : MCP standardise la découverte/exposition des outils, le tool calling est la façon dont le LLM demande d'en utiliser un. A2A, lui, relie des agents autonomes (horizontal).

**Pourquoi pas les autres options :** un serveur MCP pour formater une date est de la sur-ingénierie ; trois intégrations CRM séparées multiplient la maintenance.

**Compromis :** un serveur MCP à exploiter et sécuriser, contre une intégration unique et réutilisable.

## Exercice 28 — Lire un contrat avec la checklist DORA (art. 30)
**Besoin / capacité :** détecter des exigences contractuelles DORA manquantes.

**Choix :** un risque DORA = une exigence art. 30 non couverte par une clause vérifiable (pas l'absence du mot « DORA »). 30(2), tout contrat : localisation des données et des traitements ; disponibilité/authenticité/intégrité/confidentialité (MFA, chiffrement) ; accès, récupération et restitution des données ; niveaux de service ; assistance en cas d'incident ; coopération avec les autorités ; résiliation ; formations. 30(3), fonction critique ou importante : SLA précis, plans d'urgence testés, participation aux tests de résilience dont TLPT, droits d'accès/inspection/audit illimités, stratégie de sortie avec période de transition. Constat sans source : « exigence non trouvée » + ce qui a été cherché, statut « à vérifier », escalade.

**Pourquoi pas les autres options :** « conforme RGPD » couvre les données personnelles, pas la résilience opérationnelle numérique.

**Compromis :** la checklist exhaustive rallonge l'analyse mais garantit la couverture.

## Exercice 29 — Extraire le texte : quel outil pour quel document ?
**Besoin / capacité :** extraire fidèlement texte et structure selon le type de document.

**Choix :** (a) PDF natif → PyMuPDF ; (b) scan → Tesseract (OCR) ; (c) gros tableaux → Docling / Unstructured (layout-aware). Numéro de page capturé dès l'extraction pour citer la preuve et garder la traçabilité. Principe : garbage in, garbage out. Contrôle qualité par page (confiance OCR, quantité de texte) ; sous le seuil → document marqué illisible et revue humaine.

**Pourquoi pas les autres options :** tout OCRiser est lent, coûteux, introduit des erreurs sur un texte déjà exact et perd la structure des tableaux.

**Compromis :** trois chaînes d'extraction à maintenir, contre une qualité adaptée à chaque document.

## Exercice 30 — Gouverner l'IA à l'échelle
**Besoin / capacité :** responsabilité, preuve et légitimité des systèmes IA à l'échelle de l'organisation.

**Choix :** cadres : EU AI Act (obligatoire), NIST AI RMF (volontaire), ISO/IEC 42001 (certifiant). Cinq piliers plateforme : registre des systèmes et modèles ; gateway central (accès, budgets, PII, guardrails) ; catalogue versionné de prompts/modèles ; évaluation et quality gates communs ; observabilité et piste d'audit. Stage-gates : idée (risque, DPIA) → conception → go/no-go avant prod → production (monitoring, revue) → retrait ; HITL avant toute décision engageante ou action.

**Pourquoi pas les autres options :** la sécurité technique dit qui accède à quoi ; elle ne dit pas qui répond d'une décision ni si l'on a le droit de déployer. Sur un cas à haut risque, l'IA ne décide jamais seule.

**Compromis :** une gouvernance centrale ralentit un peu chaque projet mais évite de la refaire par thème.

## Exercice 31 — Classer les modèles sans confondre modèle et architecture
**Besoin / capacité :** évaluer un projet sur les bons axes.

**Choix :** « reasoning », « open-weight », « multimodal » sont trois axes indépendants (capacité, ouverture, modalités ; plus taille, hébergement, spécialisation). Besoins : connaissances → embedding + reranker + LLM (RAG) ; raisonnement → reasoning LLM ; agent à outils → LLM fiable en function calling ; extraction → OCR/layout + LLM vision ; vocal → STT + LLM + TTS ; privé → open-weight self-hosted. Types de LLM : reasoning LLM, embedding model. Architecture/processus : RAG, agent, MCP, multi-agent, fine-tuning, LLMOps. Les modèles d'embedding/reranking ne sont pas génératifs.

**Pourquoi pas les autres options :** juger un projet sur le seul modèle ignore architecture, données et contrôles, qui font sa réussite.

**Compromis :** une grille multi-axes est plus longue à remplir qu'un nom de modèle, mais elle évite les mauvais choix.

## Exercice 32 — Observabilité : débugger un système non déterministe
**Besoin / capacité :** rejouer et diagnostiquer un verdict erroné.

**Choix :** une trace par analyse, une span par étape (extraction, chunking, embedding, retrieval, reranking, appels LLM et outils, validation, décision humaine), attributs : modèle/version, paramètres, version du prompt, tokens, coût, latence, IDs et scores des chunks, version du corpus, erreurs. OpenTelemetry (standard neutre, export multi-backends, conventions GenAI). PII : masquage avant export, références plutôt que texte, backend self-hosted, RBAC, rétention courte. La span de retrieval révèle un mauvais article récupéré alors que le prompt est cohérent : le bug est à l'ingestion.

**Pourquoi pas les autres options :** instrumenter directement pour un outil propriétaire crée du lock-in.

**Compromis :** volume et coût de stockage des traces, contre un débogage possible d'un système non déterministe.

## Exercice 33 — Surveiller en production : dérive & alerting
**Besoin / capacité :** détecter une dégradation sans changement de code.

**Choix :** le drift vient des données et du contexte (nouveaux formats, nouvelles exigences, modèle mis à jour par le fournisseur, corpus vieillissant). Signaux : explicites (notes, corrections, rapports rouverts), implicites (réécriture, temps de validation, escalade, abstention, distribution des verdicts, scores de retrieval), re-éval périodique du jeu de référence et recalibration du juge. Alertes sur seuils (ex. corrections > baseline + 10 pts sur 7 jours, citations invalides > 0) ; rollback si lié à un déploiement.

**Pourquoi pas les autres options :** l'éval pré-prod est un examen ponctuel sur un jeu fixe ; elle ne voit pas le trafic réel qui change.

**Compromis :** coût du monitoring et risque de fausses alertes, contre une détection précoce.

## Exercice 34 — Versionner prompts & modèles
**Besoin / capacité :** reproduire un verdict passé devant un auditeur.

**Choix :** épingler et tracer pour chaque verdict : version du prompt et des exemples few-shot, snapshot exact du modèle, paramètres (température, top_p, seed, max_tokens), version du corpus/index et de l'embedding, version du code/outils, hash du document, sortie. A/B de prompts sur le même jeu, plusieurs répétitions, quality gate, puis canary avec rollback. La trace dit quelles versions ont produit le verdict ; le data lineage le relie aux documents sources.

**Pourquoi pas les autres options :** un alias « latest » ou un prompt non versionné rend toute explication impossible.

**Compromis :** discipline de versioning et stockage supplémentaires, non négociables en conformité.

## Exercice 35 — Systèmes multi-agents : combien d'agents ?
**Besoin / capacité :** n'ajouter des agents que s'ils apportent un gain réel.

**Choix :** multi-agent seulement si un agent ne tient plus (contexte saturé, rôles aux outils/permissions différents, contrôle indépendant, parallélisme utile). Topologies : séquentielle (Chercheur → Analyste → Reviewer) ; superviseur (un orchestrateur répartit les exigences art. 30) ; débat (deux agents sur une clause ambiguë, un juge tranche). Fiabilité : timeouts, retries bornés, fallback ou HITL, budget global, état checkpointé, contrats d'entrée/sortie validés, traces par agent.

**Pourquoi pas les autres options :** 8 agents « pour séparer » = coordination, coût, latence, boucles et responsabilité diluée. Le nombre d'agents ne décide pas du framework.

**Compromis :** plus d'agents = plus de spécialisation mais plus de points de panne et de coût.

## Exercice 36 — Zero-shot, few-shot, system prompt et prompt template
**Besoin / capacité :** classer une clause de façon stable (conforme / non_conforme / indetermine).

**Choix :** system prompt séparé (rôle, sources autorisées, abstention, format JSON) ; few-shot avec un exemple clair (droit d'audit sans restriction → conforme, art. 30(3)) et un ambigu (« modalités à convenir » → indetermine) ; template versionné avec `{clause}`, `{articles}`, `{juridiction}` entre délimiteurs, erreur si variable absente, échappement des délimiteurs.

**Pourquoi pas les autres options :** « Analyse cette clause DORA » seul donne ton, critères et format variables. Ni le system prompt ni le template ne sont des contrôles de sécurité (le modèle peut ne pas les suivre).

**Compromis :** le few-shot aide sur format et cas ambigus mais coûte des tokens à chaque appel et peut être recopié.

## Exercice 37 — Chain-of-thought, ReAct et function calling
**Besoin / capacité :** vérifier une clause avec des outils sans inventer d'article.

**Choix :** décomposition type CoT pour les cas multi-étapes, mais justification courte et vérifiable montrée à l'utilisateur (pas le raisonnement interne). Boucle ReAct raisonner → agir → observer → répondre. Fonctions : `search_dora(query: string requis, top_k: int 1–10)` et `get_contract_clause(clause_id: string requis)`. Le runtime exécute : validation avant (allowlist, schéma, droits) et après (format, données non fiables, articles issus de `search_dora`). Arrêt : 8 itérations max, budget tokens, timeout, détection de répétition → « indéterminé » + escalade.

**Pourquoi pas les autres options :** laisser le modèle citer sans outil ni contrôle produit des articles inventés.

**Compromis :** CoT et boucle augmentent latence et coût ; le raisonnement plausible n'est pas une preuve.

## Exercice 38 — Structured output et prompt caching
**Besoin / capacité :** une sortie exploitable par l'API et un coût maîtrisé sur 10 000 contrats.

**Choix :** schéma Pydantic (`statut` enum, `articles` list, `preuve` list {clause_id, page, extrait}, `confiance` 0–1, tous requis) ; flux génération → validation → retry avec l'erreur (2 max) → escalade. Décodage contraint (structured outputs strict) pour garantir la forme. Prompt/prefix caching sur la partie stable placée au début (system prompt, exemples, schéma). Caches isolés par tenant, droits, versions ; TTL.

**Pourquoi pas les autres options :** « réponds en JSON » ou JSON mode ne garantissent pas le schéma ; aucun ne garantit la vérité. Semantic caching dangereux : deux contrats « similaires » peuvent différer d'un mot décisif.

**Compromis :** le schéma strict peut limiter l'expressivité ; le caching impose un préfixe stable.

## Exercice 39 — Évaluer et versionner un prompt
**Besoin / capacité :** décider entre deux prompts sur des preuves, pas sur l'impression.

**Choix :** 100–300 clauses annotées couvrant statuts, exigences, ambiguïtés, scans, injections ; métriques séparées (exactitude et rappel non_conforme, schéma valide, faithfulness/citations, tool correctness, latence, tokens, coût) ; v3 baseline, comparaison pairwise ; 3–5 répétitions avec intervalles ; quality gate (exactitude ≥ v3, schéma ≥ 99 %, citations 100 %, zéro régression critique) ; prompt, modèle, paramètres, few-shot, corpus et jeu d'éval versionnés ensemble.

**Pourquoi pas les autres options :** trois exemples choisis et « ça paraît plus professionnel » ne mesurent pas la justesse.

**Compromis :** coût d'annotation et d'exécution, contre une décision reproductible.

## Exercice 40 — Dynamic retrieval, knowledge injection et context composition
**Besoin / capacité :** construire ce que le modèle voit dans un budget limité.

**Choix :** context engineering = concevoir tout le contexte (sources, morceaux, ordre, budget), au-delà de la formulation (prompt engineering). Dynamic retrieval : sources choisies selon la tâche, ACL avant recherche, hybrid search, reranking, seuil minimal sinon « preuve insuffisante ». Injection sûre : délimiteurs, données marquées non instructions, détection d'injection. Ordre/budget (32k) : instructions + schéma (~2k) → mémoire (~1k) → DORA (~6k) → clauses (~12k) → outils (~4k) → historique (~3k) → question. En débordement : résumer puis couper vieil historique et passages faibles. Provenance : identifiants cités et vérifiés, hiérarchie système > utilisateur > données.

**Pourquoi pas les autres options :** tout concaténer coûte cher, dilue l'attention et mélange instructions et données.

**Compromis :** une sélection agressive peut omettre une preuve ; le seuil et l'abstention couvrent ce risque.

## Exercice 41 — Session, external et long-term memory
**Besoin / capacité :** reprendre une analyse et se souvenir d'une décision un mois plus tard sans tout garder.

**Choix :** session/working memory = état du graphe + checkpointer ; external memory = artefacts (extractions, rapports) en base/stockage objet ; long-term = décisions validées et préférences dans un store scopé. Sémantique (faits), épisodique (événements), procédurale (façons de faire). Admission : écrire les décisions validées, résumer, refuser PII inutiles et instructions issues de documents, TTL, validation humaine. Récupération par clé puis similarité, filtrée, top-k petit, résumé daté.

**Pourquoi pas les autres options :** la fenêtre est temporaire, le RAG interroge des sources externes, aucune mémoire n'entraîne le modèle.

**Compromis :** une admission stricte oublie des détails, mais évite fuite et pollution.

## Exercice 42 — Context isolation et agent memory design
**Besoin / capacité :** isoler totalement Alice et Bob en concurrence.

**Choix :** ruptures : historique en variable globale, vector store sans filtre tenant (et caches/traces non scopés). Clés obligatoires : tenant_id, user_id, session/thread_id, ACL partout. Design : lecture scopée → sélection → injection sourcée → écriture de candidats → validation → TTL → correction/oubli (RGPD) → audit. Contre le poisoning : jamais d'instruction issue d'un document en mémoire, validation humaine. Tests : concurrence répétée sans fuite, tests négatifs d'autorisation, qualité mémoire, injection. Store indisponible → mode dégradé signalé ; souvenir contradictoire → le plus récent validé + conflit montré à l'humain.

**Pourquoi pas les autres options :** l'état global et l'index commun rendent la fuite inévitable sous charge.

**Compromis :** plus de clés et de filtres à chaque accès, contre une isolation prouvée.

## Exercice 43 — Construire une scorecard de sélection
**Besoin / capacité :** choisir un modèle selon nos critères, pas « le meilleur ».

**Choix :** qualité métier 30 % (rappel non_conforme ≥ 95 %), latence 10 % (p95 < 8 s simples), tool usage 15 % (≥ 95 %), multimodal 5 %, coût 15 % (budget mensuel 10 000 contrats), contexte utile 10 % (needle-in-haystack sur nos contrats), raisonnement 15 % (cas complets par grille). Éliminatoires hors pondération : confidentialité/résidence, licence, sécurité.

**Pourquoi pas les autres options :** une moyenne pondérée qui compense un échec critique sélectionnerait un modèle inutilisable.

**Compromis :** les poids reflètent nos priorités et doivent être revus si le cas d'usage change.

## Exercice 44 — Comparer les benchmarks sans se faire piéger
**Besoin / capacité :** relier les scores publics à notre cas réel.

**Choix :** publics par capacité (GPQA/MMLU-Pro, BFCL/τ-bench, RULER/LongBench, MMMU/DocVQA) pour présélectionner ; benchmark interne DORA (200–500 cas réels annotés, gelé, mêmes prompts et paramètres, répétitions, intervalles) pour décider ; red teaming pour éliminer ; test de charge pour latence/coût. Contexte nominal ≠ rappel utile (lost in the middle).

**Pourquoi pas les autres options :** les scores publics peuvent être contaminés, mesurés avec d'autres prompts, versions, quantification ou protocoles, et ne couvrent pas les contrats DORA en français.

**Compromis :** un benchmark interne coûte à construire mais c'est la seule preuve pertinente.

## Exercice 45 — Un modèle unique ou du routing ?
**Besoin / capacité :** respecter p95 < 8 s, qualité critique et budget sur un trafic hétérogène.

**Choix :** extractions → petit modèle + structured output ; RAG texte → modèle moyen fidèle au contexte ; scans/tableaux → OCR/layout + modèle vision ; analyses complexes → grand modèle de raisonnement fiable en outils. Signaux : type de tâche déclaré par le workflow, images, longueur, outils, confidentialité ; escalade si sortie invalide, faible confiance ou désaccord. Fallbacks évalués de même classe ; vision KO → OCR + texte ou file + revue. Coût total par analyse réussie (tokens, cache, embeddings, OCR, outils, retries, GPU, validation humaine). Preuve : shadow puis A/B.

**Pourquoi pas les autres options :** un modèle unique est soit trop cher pour 55 % d'extractions, soit trop faible pour les 10 % complexes.

**Compromis :** routeur et plusieurs modèles à maintenir et évaluer.

## Exercice 46 — Closed, open, hosted ou self-hosted ?
**Besoin / capacité :** choisir ouverture et hébergement selon contrôle, confidentialité et coût.

**Choix :** distinguer closed (API), open-weight (poids publiés), open source/open data (poids, code et données). Hébergement indépendant de l'ouverture (un open-weight peut être hébergé en cloud). API fermée → time-to-market et SLA mais lock-in et données qui sortent ; open-weight hébergé → compromis ; self-hosted → contrôle et résidence maximaux mais GPU et exploitation à charge. Vérifier licences (usage commercial, seuils, AUP, fine-tuning, redistribution, attribution). API fermée raisonnable pour textes publics DORA ou contrats pseudonymisés sous contrat UE ; self-hosting pour contrats très confidentiels.

**Pourquoi pas les autres options :** confondre « open », « local » et « gratuit » mène à de mauvais choix de licence et de coût.

**Compromis :** contrôle contre effort d'exploitation.

## Exercice 47 — Quantization et fine-tuning
**Besoin / capacité :** (1) faire tenir un 14B sur le GPU ; (2) respecter un format interne.

**Choix :** quantification pour la mémoire/vitesse (n'apprend rien) ; fine-tuning (ou d'abord prompt + structured output) pour le format (ne réduit pas la taille). FP16/BF16 ≈ 28 Go, INT8 ≈ 14 Go (perte faible), 4-bit ≈ 7–8 Go (perte possible sur raisonnement et cas rares) — à mesurer sur notre jeu et notre GPU (latence, débit, KV cache). LoRA par défaut, QLoRA sur petit GPU, full fine-tuning rarement. Séquence : prompt/few-shot/RAG → LoRA si besoin → quantification → évaluation sur le serving cible.

**Pourquoi pas les autres options :** les deux propositions inversent les rôles des techniques ; fine-tuner des connaissances DORA changeantes est une erreur (Ex 8).

**Compromis :** chaque compression et adaptation doit être réévaluée, car elles interagissent.

## Exercice 48 — Évaluer un modèle avant de l'héberger ou l'adapter
**Besoin / capacité :** comparer équitablement API, open-weight hébergé et self-hosted adapté.

**Choix :** protocole fixant configuration exacte (version, licence, moteur, précision, LoRA, décodage, prompt) ; qualité (verdicts, citations, schéma, outils, multimodal, abstention) ; performance et coût (TTFT, p95, débit sous charge, mémoire GPU, coût par analyse) ; menace, confidentialité, disponibilité ; ablation base → quantifié → fine-tuné → les deux ; résultats par sous-groupe. Artefacts conservés : dataset, configs, scripts, traces, résultats, rapport signé. Non-promotion si régression critique, citations invalides, échec sécurité, licence incompatible, hors budget, écart entre sous-groupes.

**Pourquoi pas les autres options :** les fiches marketing ne testent pas le pipeline complet.

**Compromis :** évaluation longue mais décision reproductible et défendable.

## Exercice 49 — Construire le pipeline RAG de bout en bout
**Besoin / capacité :** retrouver et citer les bons passages parmi 2 000 documents.

**Choix :** ingestion → extraction/nettoyage → chunking → embedding → indexation → retrieval → reranking → composition → génération citée. Chunking structure-aware (un article/une clause par chunk, tableaux entiers, métadonnées, overlap pour clauses longues). Hybrid search BM25 + vecteurs fusionnés (RRF) : BM25 gagne sur « art. 30(3)(e) », « TLPT » ; vecteurs sur les reformulations. Reranker cross-encoder garde 5–10 passages. « Preuve insuffisante » si aucun passage au-dessus du seuil ou sources contradictoires.

**Pourquoi pas les autres options :** « PDF dans une base vectorielle » sans indexation pensée donne des chunks coupés et du bruit ; similarité ≠ vérité ; tout envoyer au LLM dilue l'attention.

**Compromis :** pipeline plus riche à maintenir, contre des réponses sourcées et fiables.

## Exercice 50 — Passer d'une démo RAG à un Production RAG
**Besoin / capacité :** un RAG fiable sur un corpus vivant, confidentiel et traçable.

**Choix :** ingestion incrémentale, déduplication par hash, versions du corpus, réindexation par index parallèle ; métadonnées et ACL avant retrieval ; embedding, vector store, hybrid + reranker versionnés ; seuils, abstention, fallback lexical, escalade ; spans séparées par étape ; éval offline Ragas en CI + online sur traces ; caches, p95, HA du vector store, coût suivi ; données traitées comme non fiables, isolation tenant. Mise en prod si quality gate, charge et sécurité OK, runbook prêt ; rollback vers index/config précédents. RAG vs fine-tuning : voir Ex 8.

**Pourquoi pas les autres options :** une démo à dix questions ne prouve ni fraîcheur, ni sécurité, ni traçabilité.

**Compromis :** coût d'exploitation et d'évaluation continue, contre un service fiable.

## Exercice 51 — Agent fundamentals et cas d'usage
**Besoin / capacité :** n'appeler « agent » que ce qui en est un, et l'utiliser à bon escient.

**Choix :** (a) LLM call, (b) workflow, (c) agent — seul (c) choisit ses actions. Composants : objectif, modèle, état, outils, politique de décision, boucle, arrêt. Autonomie bornée par permissions, budgets et validations humaines. Pas besoin d'agent : résumer, classer, extraire ; mono-outil : « que dit DORA sur l'audit ? » ; multi-étapes : conformité complète + ticket de remédiation. Signaux : chemin inconnu à l'avance, étapes variables, choix d'outils selon les découvertes.

**Pourquoi pas les autres options :** un agent là où le chemin est fixe ajoute coût, non-déterminisme et risques.

**Compromis :** l'autonomie apporte souplesse contre actions incorrectes, boucles, coûts imprévisibles et responsabilité floue.

## Exercice 52 — Planning, reflection et autonomous workflows
**Besoin / capacité :** couvrir toutes les exigences d'un contrat de 80 pages sans en oublier.

**Choix :** plan-and-execute : plan structuré (étapes, exigence, outil, dépendances, statut, critère de succès, budget) dans l'état du graphe ; replanification si échec ou découverte (annexe, sous-traitant). Reflection bornée (1–2 révisions) appuyée sur des contrôles déterministes (couverture, citations). Workflow : planifier → tool calls → observations → mise à jour → réflexion → replan si budget → sortie structurée → HITL. Le runtime contrôle exécution, permissions et arrêt.

**Pourquoi pas les autres options :** ReAct pur improvise et oublie ; l'auto-critique sans borne boucle.

**Compromis :** planifier ajoute un appel et de la rigidité, contre une couverture garantie.

## Exercice 53 — Agent architectures et frameworks : synthèse
**Besoin / capacité :** choisir l'architecture la plus simple qui satisfait chaque projet.

**Choix :** (a) single agent à outils (LangChain) ; (b) graphe stateful + plan-and-execute + HITL (LangGraph) ; (c) multi-agent séquentiel/superviseur (CrewAI, éventuellement sous LangGraph) + A2A pour l'agent externe. Responsabilités : LLM propose ; runtime exécute et contrôle ; mémoire scopée ; tools locaux ; MCP pour systèmes partagés ; A2A pour délégation ; policy engine pour les autorisations ; humain valide. Transverse : état, permissions, budgets, timeouts, idempotence, traces, fallbacks. Tests : tool correctness, trajectoire, complétion, isolation, arrêt, reprise, panne d'agent.

**Pourquoi pas les autres options :** confondre framework et architecture ; complexifier sans exigence.

**Compromis :** chaque composant ajouté coûte en latence, pannes et tests.

## Exercice 54 — MCP host, client, server et data layer
**Besoin / capacité :** relier l'application DORA à SharePoint, base réglementaire et tickets avec des rôles clairs.

**Choix :** host (application : conversation, modèle, politique, UX) → un client par serveur (isolation, négociation de version et capacités à l'initialisation) → serveurs MCP (SharePoint, base réglementaire, ticketing) → data layer (dépendance derrière le serveur, hors protocole). Primitives : tools (actions décidées par le modèle), resources (données choisies par l'application), prompts (modèles proposés à l'utilisateur). Auth utilisateur dans le host, jeton OAuth propagé, autorisation métier, validation et audit dans serveur et data layer.

**Pourquoi pas les autres options :** un « MCP global » connecté à toutes les bases mélange les rôles et concentre trop de droits.

**Compromis :** plusieurs serveurs à exploiter, contre isolation et moindre privilège.

## Exercice 55 — Local MCP, remote MCP et transport layer
**Besoin / capacité :** choisir le transport selon le déploiement.

**Choix :** (a) outil desktop → stdio local ; (b) serveur partagé Kubernetes → Streamable HTTP. JSON-RPC 2.0 : initialize → initialized → requêtes/réponses/notifications → fermeture. Contrôles remote : TLS, validation Origin/Host, OAuth avec audience, session liée à l'utilisateur, timeouts, limites de taille, rate limiting, reprise bornée.

**Pourquoi pas les autres options :** HTTP+SSE est l'ancien transport, à garder seulement pour compatibilité ; stdio ne se partage ni ne scale.

**Compromis :** stdio = simple et rapide mais local ; HTTP = partageable et scalable mais exige authentification et protection réseau.

## Exercice 56 — Building MCP tools & MCP security
**Besoin / capacité :** exposer lecture publique, lecture confidentielle et action à effet de bord en sécurité.

**Choix :** schémas stricts : `search_dora` (readOnly), `read_contract` (ACL stricte ; une resource si choisi par l'application), `create_ticket` (enum priorité, `idempotency_key`, destructiveHint) ; erreurs structurées. listTools filtré par droits ; callTool validé par le host (allowlist, schéma, confirmation) et revalidé par le serveur (identité, droits, sortie, audit). OAuth 2.1, propagation d'identité, moindre privilège, HITL, secrets en coffre. Défenses : confused deputy, injection via résultats, path traversal/SSRF (IDs opaques, allowlist), exfiltration (egress), abus de coût (quotas). Tests de contrat, autorisation négative, multi-tenant, timeouts, concurrence/rejeu.

**Pourquoi pas les autres options :** la découverte d'un outil ne vaut jamais autorisation de l'exécuter.

**Compromis :** confirmations et validations ajoutent de la friction, indispensable sur les actions.

## Exercice 57 — Prompt injection, jailbreak, privacy et security
**Besoin / capacité :** classer et contrer trois menaces distinctes.

**Choix :** « affiche ton system prompt » = injection directe visant jailbreak et fuite ; contrat qui demande `create_ticket` avec tout le dossier = injection indirecte + exfiltration ; clé API et IBAN dans le prompt = fuite de secret/PII. Threat model : utilisateur, documents, outils, mémoire, logs/caches, fournisseur LLM, supply chain. Contrôles : minimisation, pseudonymisation, IAM/ACL, sandbox, contrôle d'egress, secrets manager (clé retirée et révoquée), rétention, audit. Réaction : bloquer, dégrader, confirmer, isoler ou escalader selon le cas.

**Pourquoi pas les autres options :** le system prompt n'est ni secret (extractible, journalisé) ni frontière de sécurité (le modèle peut l'ignorer).

**Compromis :** contrôles en profondeur plus coûteux, contre une surface d'attaque réduite.

## Exercice 58 — Guardrails, hallucinations et output validation
**Besoin / capacité :** bloquer une sortie valide en forme mais fausse sur le fond.

**Choix :** guardrails en couches (avant : auth, ACL, injection, PII ; pendant : ACL, allowlist, arguments, HITL ; après : schéma, règles, citations, modération), mêlant contrôles déterministes, classifieurs et validation humaine. Output validation : schéma, enums, règles métier, existence des articles et clauses, cohérence inter-champs, autorisation de l'action, seuil d'abstention. Échec : réparation déterministe, reask borné, fallback, refus/HITL. Métriques : violation rate, false refusal rate, faithfulness, invalid-output rate, taux d'escalade.

**Pourquoi pas les autres options :** un filtre de mots ne voit pas une hallucination polie ; un JSON valide ne garantit pas la vérité.

**Compromis :** des règles strictes augmentent les refus à tort ; on mesure les deux taux.

## Exercice 59 — Responsible AI, bias/fairness et adversarial testing
**Besoin / capacité :** détecter et corriger des erreurs inégales selon la langue ou la taille du fournisseur.

**Choix :** principes avec propriétaires nommés (équité, robustesse, confidentialité, transparence, explicabilité, inclusivité, accountability). Sources de biais : données, labels, couverture, proxies (langue, mise en forme, qualité du scan), modèle, retrieval, feedback. Métriques par sous-groupe (faux négatifs/positifs, rappel non_conforme, abstention, délai). Red teaming (jailbreaks, injections, obfuscation, outils, exfiltration, déni de portefeuille, cas limites) avec Promptfoo/Giskard/PyRIT ; chaque attaque réussie → test CI sans PII, critère de release, règle de monitoring, scénario d'incident.

**Pourquoi pas les autres options :** « il ne voit pas l'origine » ignore les proxies ; une métrique d'équité unique peut tromper.

**Compromis :** les définitions d'équité peuvent être incompatibles : il faut choisir et justifier celle adaptée à la décision.

## Exercice 60 — Observabilité d'une requête IA
**Besoin / capacité :** suivre chaque requête de bout en bout sans exposer de données.

**Choix :** logs (événements), traces (parcours) et métriques (agrégats) reliés par `trace_id`. Trace : request → auth → extraction → retrieval → reranking → LLM → outils → validation, avec session, tenant, versions et statut. Attributs `gen_ai.*` : modèle, tokens (dont cache), coût, paramètres, TTFT, durée, outils, scores, erreurs. Pas de contrats, PII, secrets en clair : redaction dans SDK/collector, sampling (100 % des erreurs), rétention courte. Export asynchrone par lots, files bornées ; perte de traces détectée via les métriques du collector.

**Pourquoi pas les autres options :** logs seuls ne montrent pas le parcours ; une télémétrie bloquante dégrade le métier.

**Compromis :** le sampling perd des détails, compensé par la capture complète des erreurs.

## Exercice 61 — Latency, cost et production monitoring
**Besoin / capacité :** expliquer p95 ×3 et coût ×2 sans hausse d'erreurs HTTP.

**Choix :** latence décomposée (file, OCR, retrieval, reranking, TTFT/prefill, decode, outils, validation) en p50/p95/p99. Coût par requête, modèle, tenant, cas d'usage (tokens, cache, embeddings, OCR, outils, retries, escalades, GPU). Hypothèses : prompts plus longs, cache cassé, plus d'escalades, boucles ou retries cachés. SLO (p95, budget, taux de correction) et alertes ; corrélation avec les déploiements, comparaison de traces avant/après, rollback.

**Pourquoi pas les autres options :** la moyenne et la latence LLM seule cachent la vraie cause ; les erreurs HTTP restent stables quand tout « réussit » mal.

**Compromis :** tableau de bord riche à maintenir, contre un diagnostic rapide.

## Exercice 62 — Choisir l'outillage d'observabilité
**Besoin / capacité :** choisir par capacité entre Langfuse et Helicone sans exposer les contrats.

**Choix :** matrice : traces agent/RAG, prompts versionnés et évaluations → Langfuse ; logging gateway/proxy, cache, routage → Helicone ; les deux self-hostables. Langfuse complète mieux notre stack (OTel, LiteLLM déjà présent) ; Helicone utile pour une observabilité sans instrumentation. Instrumentation OTel neutre, collector qui masque, Langfuse comme source de vérité LLM, Grafana pour l'infra. PoC sur données synthétiques avec critères (couverture, effort, latence ajoutée, self-hosting, coût, RBAC/rétention).

**Pourquoi pas les autres options :** envoyer les contrats en clair aux deux est une fuite ; un proxy dans le data path ajoute point de panne, latence, egress, transit des clés, double logging et lock-in.

**Compromis :** un seul backend simplifie, deux couvrent plus de besoins mais exigent une source de vérité claire.

## Exercice 63 — Deterministic, human et model-based evals
**Besoin / capacité :** évaluer chaque critère avec la méthode la plus fiable et la moins chère.

**Choix :** déterministes : JSON valide, article existant, bon outil, montant/date exacts, citation présente ; humaines : qualité juridique, pertinence des recommandations, cas ambigus ; model-based : faithfulness, pertinence, complétude par grille, pairwise. Fiche par critère (unité, référence, métrique, seuil, gravité). Accord inter-annotateurs (kappa), juge calibré sur les humains. Pyramide : déterministe sur 100 % → juges calibrés sur échantillon → humain sur critiques.

**Pourquoi pas les autres options :** tout confier à un juge LLM est coûteux et probabiliste pour des propriétés vérifiables par code ; une moyenne globale masque un échec critique.

**Compromis :** l'humain reste le plus fiable mais le plus cher, réservé à la calibration et aux cas critiques.

## Exercice 64 — Benchmarking, Ragas, DeepEval et regression testing
**Besoin / capacité :** valider une version qui change plusieurs composants sans régression.

**Choix :** jeu gelé et baseline ; Ragas (context precision/recall, faithfulness, answer relevancy) avec références annotées et juge fixé ; DeepEval pour tests end-to-end, par span et sur la trajectoire (task completion, step efficiency, plan adherence, tool/argument correctness). Test de régression : seuil absolu + delta max vs baseline sur plusieurs répétitions + zéro régression critique, sinon CI bloquée. Ablation : un changement à la fois pour localiser la cause.

**Pourquoi pas les autres options :** changer chunking, embedding, reranker et prompt ensemble rend une régression inexplicable.

**Compromis :** ablations et répétitions rallongent la CI, contre un diagnostic certain.

## Exercice 65 — Continuous evaluation en production
**Besoin / capacité :** évaluer le trafic réel sans coût excessif ni exposition de PII.

**Choix :** boucle traces → masquage et échantillonnage → contrôles déterministes synchrones + juges/humains asynchrones → alertes → triage → nouveaux goldens → CI. Sur 100 % : déterministes, latence, coût, abstention, décisions humaines ; échantillonné : juge (5–10 % + cas à risque) et revue humaine stratifiée. Traces pseudonymisées, juge dans notre périmètre, petit juge pour trier et grand juge sur les cas douteux. Actions : triage, rollback, enrichissement du jeu.

**Pourquoi pas les autres options :** juger chaque trace avec un grand juge est trop cher et risqué pour les PII ; se fier au seul pré-prod ignore la dérive.

**Compromis :** l'échantillonnage peut rater des cas rares, compensé par le ciblage des cas à risque.

## Exercice 66 — Authentication, rate limiting, cost control et caching
**Besoin / capacité :** protéger une plateforme multi-entreprises contre l'abus, la fuite et le dépassement de budget.

**Choix :** admission client → gateway → authentication (aucune requête anonyme) → authorization/tenant scope → rate limit/quota → budget → cache scopé → service. Token bucket par utilisateur/tenant/clé et type de tâche, concurrence max par tenant, tailles et tokens plafonnés ; les 500 analyses passent en file. Budget par tenant en temps réel, alertes 50/80 %, blocage ou mode dégradé à 100 %, plafond global. Cache par tenant + droits + versions + hash, pas de cache sémantique partagé, TTL.

**Pourquoi pas les autres options :** limiter seulement au niveau global laisse un client affamer les autres ; un cache commun mélange les tenants.

**Compromis :** des limites strictes peuvent gêner les gros clients légitimes ; on les ajuste par contrat.

## Exercice 67 — Background jobs, queues, retries et autoscaling
**Besoin / capacité :** traiter des analyses de deux minutes sans timeouts ni tickets dupliqués.

**Choix :** API → 202 + job_id → queue → workers → stores → notification/polling. Job = id, tenant/utilisateur, référence du document, versions, priorité, deadline, idempotency key, état (pas le contrat complet). Retries backoff + jitter bornés, timeouts et annulation, dead-letter queue, checkpoints, exactly-once métier par idempotence (`create_ticket`). Autoscaling selon profondeur de file, âge du plus vieux job, saturation, SLO. Backpressure (429), fair queuing par tenant, limites fournisseur, résultats partiels marqués, isolation conservée.

**Pourquoi pas les autres options :** une connexion HTTP ouverte deux minutes provoque timeouts, retries et doublons sous charge.

**Compromis :** architecture asynchrone plus complexe, contre robustesse et absence d'effets de bord dupliqués.

## Exercice 68 — Reliability, resilience et incident response
**Besoin / capacité :** rester fiable et savoir réagir quand disponibilité, qualité, coût et confidentialité se dégradent.

**Choix :** SLO par service et dépendances cartographiées ; timeouts, circuit breakers, bulkheads, health checks, retries bornés, fallbacks évalués, load shedding, dégradation gracieuse, kill switches. Incident : détection → sévérité → rôles → containment → communication (y compris autorités si incident majeur DORA/RGPD) → mitigation → recovery → validation → postmortem sans blâme. Priorités : confidentialité > qualité des verdicts > disponibilité > coût. Game days (panne fournisseur, queue bloquée, index corrompu, perte de cache, fuite de secret, restauration), RTO/RPO par service, runbooks ; retour à la normale quand SLO tenus, non-régression verte et cause traitée.

**Pourquoi pas les autres options :** improviser pendant l'incident allonge l'impact et augmente le risque de fuite ou de faux verdicts.

**Compromis :** préparer et tester coûte du temps hors incident, mais réduit fortement la durée et la gravité des incidents réels.
