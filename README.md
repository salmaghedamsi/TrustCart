# TrustCart

Détection de fausses reviews et assistant produit fiable (RAG).

## Données
Dataset Amazon reviews (21 000 reviews, Kaggle : lievgarcia/amazon-reviews).
À placer dans `data/raw/amazon_reviews.txt`.
Labels : `__label1__` = fake, `__label2__` = genuine.

## Résultats (Module 1)
| Modèle | Entrées | Accuracy test |
|---|---|---|
| A : Naive Bayes | texte seul | 64,9 % |
| B : Logistic Regression | texte + achat vérifié | 80,3 % |

Le modèle détecte des motifs suspects, il ne prouve pas qu'un avis est faux.

## Installation
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt