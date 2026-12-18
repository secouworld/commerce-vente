# Tutoriel : tester un catalogue de vente avec Saleor

Ce guide met en place un environnement **local de démonstration** avec Saleor
Platform, puis décrit comment créer et contrôler une fiche produit. Il ne
configure ni encaissement, ni boutique publique, ni traitement de commandes
réelles.

**Coût :** Saleor et Saleor Platform sont publiés sous BSD-3-Clause. Les
commandes ci-dessous utilisent la version locale, sans compte Saleor Cloud ni
prestataire de paiement. Le moteur de conteneurs, l’ordinateur et l’accès
Internet ont leurs propres conditions et coûts éventuels; les vérifier selon
l’usage prévu.

**Vérification des liens et licences :** 2026-12-18.

## 1. Prérequis

- Git et Docker avec Docker Compose, installés depuis leurs sites officiels.
- Une connexion Internet et suffisamment d’espace disque pour récupérer les
  images et construire le projet.
- Sur Windows ou macOS, suivre les réglages de partage de fichiers et de
  mémoire indiqués dans le [README officiel de Saleor Platform](https://github.com/saleor/saleor-platform#how-to-run-it).

Le projet amont précise que Saleor Platform est un environnement de
développement local et **ne doit pas être déployé en production**.

## 2. Démarrer l’environnement local

Dans un terminal, exécuter les commandes du guide officiel :

```bash
git clone https://github.com/saleor/saleor-platform.git
cd saleor-platform
docker compose build
docker compose run --rm api python3 manage.py migrate
docker compose run --rm api python3 manage.py populatedb
docker compose run --rm api python3 manage.py createsuperuser
docker compose up
```

La commande `createsuperuser` demande un nom et un mot de passe. Choisir un mot
de passe unique et ne pas réutiliser un secret de production. Les services
locaux principaux sont le tableau de bord sur `http://localhost:9000` et
l’API GraphQL sur `http://localhost:8000/graphql/`.

Si une étape échoue, arrêter et consulter le
[guide officiel « Running locally »](https://docs.saleor.io/quickstart/running-locally)
et le [README de Saleor Platform](https://github.com/saleor/saleor-platform).
Ne pas supprimer les volumes Docker pour résoudre un problème sans sauvegarder
d’abord les données locales.

## 3. Préparer une fiche avant de la saisir

1. Copier le [modèle de fiche produit](docs/fiche-produit.md).
2. Utiliser un nom et une description fictifs pour l’exercice.
3. Noter le SKU, les variantes, le prix et la devise attendus; les variantes
   portent le prix et le stock dans Saleor.
4. N’ajouter ni identité, adresse, courriel ou historique d’un vrai client,
   ni données de paiement. Ce tutoriel ne nécessite aucune de ces données.

## 4. Créer un produit de démonstration

1. Ouvrir le tableau de bord sur `http://localhost:9000` et se connecter avec
   le compte administrateur local créé à l’étape 2.
2. Dans **Products**, choisir l’action d’ajout de produit. Les intitulés
   exacts peuvent varier selon la version du tableau de bord.
3. Saisir un nom de démonstration, une description non trompeuse et les
   informations préparées dans le modèle.
4. Ajouter une variante avec un SKU de test. Renseigner un prix de
   démonstration et, si l’exercice porte sur le stock, activer le suivi et
   associer un stock fictif à l’entrepôt d’exemple.
5. Publier ou rendre le produit disponible uniquement sur le canal de
   démonstration local. Les produits et variantes doivent être disponibles sur
   un canal pour être visibles par l’API publique.
6. Enregistrer et vérifier le résumé du produit et de sa variante dans le
   tableau de bord.

La [documentation produit](https://docs.saleor.io/developer/products/overview)
explique les variantes, les prix et le stock. La
[documentation des canaux](https://docs.saleor.io/developer/channels/overview)
décrit leur rôle dans la disponibilité, les prix et les entrepôts.

## 5. Contrôler le catalogue sans encaisser

1. Dans le tableau de bord, ouvrir l’explorateur GraphQL ou visiter
   `http://localhost:8000/graphql/`.
2. Vérifier d’abord que l’API répond :

   ```graphql
   query ShopName {
     shop {
       name
     }
   }
   ```

3. Pour lister des produits du canal de démonstration, exécuter cette requête
   dans l’explorateur :

   ```graphql
   query ProductsByPrice($channel: String!) {
     products(
       first: 10
       channel: $channel
       where: { minimalPrice: { range: { gte: 10, lte: 100 } } }
     ) {
       edges {
         node {
           id
           name
           category { id name }
           variants { id name }
         }
       }
     }
   }
   ```

   Variables :

   ```json
   { "channel": "default-channel" }
   ```

   Remplacer cette valeur par le slug d’un canal configuré dans l’instance
   locale si nécessaire.
4. Contrôler le nom, la catégorie et les variantes renvoyés. Une variante est nécessaire
   pour créer un checkout; ce tutoriel s’arrête à la lecture du catalogue.

La requête est adaptée de la
[visite guidée officielle de l’API](https://docs.saleor.io/quickstart/api).

Ne pas brancher de prestataire de paiement et ne pas placer de commande réelle.
Le [guide officiel des paiements](https://docs.saleor.io/developer/payments/overview)
répertorie des intégrations externes; elles ne font pas partie de cette
démonstration gratuite.

## 6. Arrêter et reprendre

- Dans le terminal où `docker compose up` tourne, utiliser `Ctrl+C` pour
  arrêter les services.
- Depuis le dossier `saleor-platform`, relancer `docker compose up` pour
  reprendre l’environnement et ses données locales.
- Garder ce jeu de données fictif sur la machine. Ne pas exposer les ports ou
  le compte administrateur sur Internet.

## Sources vérifiées

- [Saleor Platform : dépôt et instructions locales](https://github.com/saleor/saleor-platform) — dépôt public et licence BSD-3-Clause, vérifiés le 2026-12-18.
- [README brut de Saleor Platform](https://raw.githubusercontent.com/saleor/saleor-platform/main/README.md) — commandes locales et avertissement contre l’usage en production, vérifiés le 2026-12-18.
- [Saleor : dépôt principal](https://github.com/saleor/saleor) — licence BSD-3-Clause, vérifiée le 2026-12-18.
- [Documentation Saleor : exécution locale](https://docs.saleor.io/quickstart/running-locally) — vérifiée le 2026-12-18.
- [Documentation Saleor : produits](https://docs.saleor.io/developer/products/overview) — vérifiée le 2026-12-18.
- [Documentation Saleor : canaux](https://docs.saleor.io/developer/channels/overview) — vérifiée le 2026-12-18.
- [Documentation Saleor : visite guidée API](https://docs.saleor.io/quickstart/api) et [paiements](https://docs.saleor.io/developer/payments/overview) — vérifiées le 2026-12-18.
- [Documentation Docker Compose](https://docs.docker.com/compose/) — vérifiée le 2026-12-18.
