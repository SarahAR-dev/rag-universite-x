# Assistant documentaire RAG : Université X

Mini-projet : un assistant qui répond aux questions des étudiants **uniquement à partir d'un corpus de documents officiels**, cite ses sources (document, section, extrait) et **refuse de répondre** quand l'information n'est pas dans le corpus.

## Architecture

| Étape | Outil |
|---|---|
| Chargement des documents | Python (`pathlib`, `pandas`) |
| Découpage en passages | LangChain `MarkdownHeaderTextSplitter` (une section `##` = un passage) |
| Métadonnées | `metadata.csv` rattaché à chaque passage (id, titre, type, date, version, URL, fichier, section) |
| Embeddings | Gemini `gemini-embedding-001` |
| Base vectorielle | Chroma |
| Récupération | top-5 + seuil de similarité (0,45) |
| Génération | Gemini `gemini-3.5-flash-lite`, sortie JSON (réponse + numéros des passages utilisés) |
| Interface | Gradio |

**Fonctionnement :** question → embedding → Chroma renvoie les passages les plus proches → si aucun ne dépasse le seuil, refus direct (sans appeler le LLM) → sinon le LLM répond à partir des passages et indique ceux qu'il a utilisés → affichage de la réponse, des sources et des extraits.

**Deux protections contre les hallucinations :**
1. Le **seuil de similarité** écarte les questions sans rapport avec le corpus.
2. Le **prompt** impose de répondre « information non disponible dans les documents fournis » si les passages ne contiennent pas la réponse.

## Lancer le projet sur Google Colab (méthode testée)

1. **Clé API Gemini** (gratuite) : https://aistudio.google.com → *Get API key*.
2. Ouvrir `RAG_Universite_X.ipynb` dans Colab.
3. Panneau 🔑 **Secrets** : ajouter un secret nommé `GOOGLE_API_KEY` (valeur = votre clé) et activer l'accès au notebook.
4. Panneau 📁 **Fichiers** : téléverser `corpus (1).zip` (ou le zip du dossier `corpus_X`). Adapter le nom dans la cellule `!unzip` si besoin.
5. Menu **Exécution → Tout exécuter**.
6. La dernière cellule lance Gradio et affiche un lien `https://...gradio.live` (valable environ une semaine) : l'ouvrir pour utiliser l'assistant.

> Colab efface les fichiers et les variables à chaque déconnexion : il faut alors re-téléverser le zip et relancer « Tout exécuter ».

## Lancer en local (indicatif, non testé)

```bash
pip install langchain langchain-community langchain-google-genai langchain-chroma \
            langchain-text-splitters chromadb pandas gradio
export GOOGLE_API_KEY="votre_cle"      # Windows : set GOOGLE_API_KEY=votre_cle
jupyter notebook RAG_Universite_X.ipynb
```

Adapter les cellules propres à Colab : remplacer `from google.colab import userdata` par la variable d'environnement, et supprimer les lignes `!unzip` si le dossier `corpus_X` est déjà présent.

## Structure du dépôt

```
.
├── README.md
├── RAG_Universite_X.ipynb        # notebook complet (pipeline + évaluation + interface)
├── corpus_X/
│   ├── documents/                # 10 documents .md
│   ├── metadata.csv
│   └── questions_test.csv
├── comparaison_llm_vs_rag.csv    # résultats des 15 questions (LLM seul vs RAG)
└── rapport.pdf
```

**Ne jamais mettre la clé API dans le dépôt.**

## Résultats : LLM seul vs RAG

Test sur les 15 questions de `questions_test.csv`, évalué à la main (critère : la réponse contient l'information attendue).

| | LLM seul | RAG |
|---|---|---|
| Conforme au corpus | 1 / 15 | 14 / 15 |
| Partiel | 2 | 1 (Q01) |
| Faux ou sans réponse utile | 12 | 0 |
| Sources citées | 0 / 15 | oui, sauf refus |
| Refus du hors sujet (Q14) | non | oui |

Le LLM seul ne connaît pas l'université X : il répond le plus souvent « cela dépend de l'établissement », et se trompe sur Q04 (bourse avec moyenne 11) et Q07 (durée de stage). Le RAG répond depuis le corpus, croise deux documents quand c'est nécessaire (Q08 : bibliothèque + notes de service) et refuse correctement le hors sujet.

## Limites connues

- **Échantillon réduit** : 15 questions, évaluation manuelle ; les chiffres sont indicatifs.
- **Q01** : le RAG commence par « Oui » (inscription possible avec dérogation) alors que la réponse attendue commence par « Non, sauf dérogation ». Le contenu est correct, la formulation diffère.
- **Seuil de 0,45** choisi empiriquement à partir de quelques questions ; il pourrait mal classer des questions inhabituelles.
- **Variabilité du LLM** : deux exécutions peuvent donner des formulations différentes (le prompt a dû être corrigé pour les questions de date et les questions « combien »).
- **Cas Wi-Fi (Q05)** : la question cite « X-Campus » alors que le corpus dit « Université-X ». Une règle du prompt tolère ce type de différence de nom ; elle pourrait rendre le système plus permissif.
- **Corpus** : les fichiers `.md` sont encodés en UTF-16 et `questions_test.csv` en UTF-8 avec des séparateurs mélangés (`;` et `,`) ; le code en tient compte.
- **Noms de modèles Gemini** : ils changent vite (`gemini-2.5-flash` n'était plus disponible) ; en cas d'erreur 404, utiliser le modèle recommandé dans le message d'erreur.
