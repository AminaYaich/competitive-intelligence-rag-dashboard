#  Veille stratégique augmentée par IA

Pipeline complet de **veille concurrentielle et technologique** sur quatre acteurs majeurs
(**Tesla, BYD, Samsung, Apple**), de la collecte des sources jusqu'à un assistant de décision
interactif.

##  Problématique

Comment les lancements de nouveaux produits, les stratégies de baisse des prix, les innovations
technologiques et les partenariats stratégiques de Tesla, BYD, Samsung et Apple influencent-ils
la concurrence et menacent-ils les parts de marché de ces entreprises au cours du trimestre en cours ?

## Fonctionnalités

- **Collecte multi-sources** : flux RSS issus d'un export OPML Feedly + scraping web (Electrek)
- **Nettoyage & filtrage** : dédoublonnage, mots-clés d'inclusion/exclusion bilingues FR/EN
- **Analyse par LLM local** (Ollama, `qwen3:14b`) avec prompt structuré R-C-T-F :
  niveau de pertinence, synthèse factuelle, recommandation décisionnelle
- **Assistant RAG** : embeddings multilingues (`paraphrase-multilingual-MiniLM-L12-v2`) + index FAISS,
  avec garde-fous anti-hallucination (seuil de similarité, température basse, message de repli)
- **Dashboard interactif** (Plotly) : part de voix, heatmap entreprises × leviers stratégiques,
  thèmes dominants, chronologie, cartographie des sources
- **Application Gradio** en 5 onglets : Assistant RAG, Dashboard, Explorateur, Bulletin IA, À propos
- **Exports** : dashboard HTML autonome (GitHub Pages), rapport Markdown, CSV

##  Architecture

```
Feedly OPML (RSS) + Scraping Electrek
        ↓
pandas (nettoyage, dédoublonnage, filtrage)
        ↓
LLM Ollama (analyse R-C-T-F)  →  bulletin_veille_IA.csv
        ↓
Embeddings multilingues → FAISS → RAG
        ↓
Gradio + Plotly (dashboard & assistant)
```

##  Stack technique

Python · pandas · BeautifulSoup · requests · Ollama · sentence-transformers · FAISS ·
Plotly · Gradio · Google Colab (GPU T4)

##  Utilisation

1. Ouvrir le notebook dans Google Colab (runtime GPU T4 recommandé)
2. Importer votre export Feedly (`.opml`)
3. Exécuter les cellules dans l'ordre : collecte → filtrage → LLM → RAG → dashboard → Gradio

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `veille_strategique.ipynb` | Notebook principal |
| `veille_brute.csv` | Données collectées (RSS + scraping) |
| `veille_propre.csv` | Corpus nettoyé et filtré |
| `bulletin_veille_IA.csv` | Analyses générées par le LLM |
| `rapport_veille.md` | Rapport de veille exporté |
| `docs/index.html` | Dashboard publiable sur GitHub Pages |

## 👤 Auteur

Amina Yaich
