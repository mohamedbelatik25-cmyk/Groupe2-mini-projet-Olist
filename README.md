# Délais de livraison et satisfaction client — Olist

Mini-projet d'analyse de données et de visualisation avec Python.

**Groupe 2 : Abbou Ibrahim et Belatik Mohamed**

## Question étudiée

Les commandes livrées après la date estimée reçoivent-elles des avis moins favorables ? Nous examinons aussi les délais selon l'État du client et les notes selon la catégorie de produit.

## Résultats principaux

- 96 470 commandes livrées ont des dates exploitables ; 95 824 ont aussi une note client.
- La durée moyenne de livraison est de 12,56 jours et 8,11 % des commandes livrées dépassent la date estimée.
- La note moyenne est de 4,29/5 pour les commandes livrées à temps, contre 2,57/5 pour celles livrées en retard.
- Les avis de 1 ou 2 étoiles représentent 9,22 % des avis à temps et 54,07 % des avis après un retard.

Ces résultats montrent une **association** entre retard et note faible ; ils ne démontrent pas que le retard est la seule cause de la note.

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `mini_projet_olist.ipynb` | Analyse, code Python, graphiques et résultats enregistrés |
| `requirements.txt` | Bibliothèques nécessaires |
| `data/README.md` | Source et emplacement des CSV |
| `.gitignore` | Exclut les données téléchargées et les fichiers temporaires |

## Reproduire l'analyse

1. Télécharger **Brazilian E-Commerce Public Dataset by Olist** depuis [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Placer les six CSV indiqués dans [`data/README.md`](data/README.md) dans le dossier `data/`, à côté du notebook.
3. Ouvrir ce dossier dans VS Code et sélectionner un environnement Python avec les extensions Python et Jupyter.
4. Installer les dépendances : `python -m pip install -r requirements.txt`.
5. Ouvrir `mini_projet_olist.ipynb` et lancer **Run All**.

Le notebook contient déjà les sorties de la dernière exécution ; les CSV sont nécessaires pour refaire les calculs.

**Source des données :** Olist, [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), Kaggle. Consulter la page source pour les conditions d'utilisation des données.
