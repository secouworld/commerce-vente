# Modèle de fiche produit — démonstration

Copier ce modèle avant de saisir un produit fictif dans une instance Saleor
locale. Il s’agit d’une aide de préparation, pas d’un format d’import CSV.

## Informations du produit

- **Nom de démonstration :**
- **Description véridique :**
- **Catégorie :**
- **Canal local :**
- **Publié dans le canal :** oui / non
- **Image :** créée pour l’exercice ou autorisée; provenance notée

## Variante, prix et stock

| Variante | SKU de test | Prix fictif | Devise | Suivi de stock | Stock fictif |
|---|---|---:|---|---|---:|
| | | | | oui / non | |

Saleor attribue prix et stock aux variantes; vérifier les valeurs sur le canal
de démonstration avant de contrôler la visibilité du produit.

## Contrôle local

- [ ] Aucun nom, courriel, adresse ou paiement de client réel.
- [ ] Le produit et sa variante sont associés au canal local prévu.
- [ ] Le prix et la devise sont fictifs et clairement réservés à l’essai.
- [ ] La requête GraphQL de consultation renvoie le bon nom et la bonne variante.
- [ ] Aucun prestataire de paiement ni service cloud n’est configuré.
- [ ] Les ports locaux et les identifiants ne sont pas exposés sur Internet.
