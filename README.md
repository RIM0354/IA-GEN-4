# IA-GEN-4 : Architecture Transformer

TP d'IA générative sur l'architecture Transformer, réalisé en PyTorch.

Notebook : [`architecture_transformer.ipynb`](architecture_transformer.ipynb)

## Contenu

| Partie | Sujet |
|--------|-------|
| 1 | RNN : prédire la valeur suivante d'une sinusoïde |
| 2 | LSTM : même tâche avec une mémoire à portes |
| 3 | Transformer : mini-encodeur avec attention et positions apprises |
| 4 | GPT-2 (génération autorégressive) et BERT (token masqué) préentraînés |
| Exercice 1 | `EnergyTransformer` : prédire la consommation électrique horaire d'un foyer (dataset UCI) et comparer à la persistance et à la référence journalière |
| Exercice 2 | Mini-GPT par caractères : bloc pre-norm, attention causale, génération à trois températures |
| Exercice 3 | Mini-BERT par mots : masquage 80/10/10, masque de padding, perte sur les positions sélectionnées |

Chaque cellule de code est précédée d'un commentaire explicatif (`💬 Commentaire`), et les questions de réflexion ont leurs réponses dans le notebook.

## Exécution

```bash
pip install torch numpy pandas matplotlib
```

- **Exercice 1** : télécharger [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) et placer le zip (ou `household_power_consumption.txt`) à côté du notebook. Le notebook extrait le fichier automatiquement.
- **Exercice 2** : le notebook crée lui-même `corpus.txt`.
- **Partie 4 (GPT-2 / BERT)** : il faut aussi `transformers` et un accès à Hugging Face.
