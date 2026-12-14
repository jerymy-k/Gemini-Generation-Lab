# Gemini Generation Lab

Lab : comprendre comment un LLM sélectionne le prochain token (logits → Softmax → sélection) et l'effet de **Temperature**, **Top-K** et **Top-P**, via l'API officielle Google Gemini.

## Contenu
| Fichier | Rôle |
|---|---|
| `gemini_generation_lab.ipynb` | Notebook du lab (4 parties) |
| `requirements.txt` | Dépendances |
| `.env.example` | Modèle du fichier de configuration de la clé API |
| `.gitignore` | Exclut `.env` (clé API) et les résultats générés |

## Installation
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
copy .env.example .env          # puis mettre votre clé dans .env
jupyter notebook gemini_generation_lab.ipynb
```

## Parties
1. **Mécanisme de génération** : Softmax, temperature, greedy / sampling / Top-K / Top-P simulés avec NumPy.
2. **API Gemini** : SDK `google-genai`, clé chargée depuis `.env`.
3. **Paramètres** : variations de Temperature, Top-K, Top-P sur un même prompt.
4. **Comparaison** : modes strict, équilibré et créatif + mesures de diversité (réponses uniques, Distinct-2).
