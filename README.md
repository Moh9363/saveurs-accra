# Saveurs d'Accra — Site de vente de nourriture

Site statique d'une page, prêt à déployer sur Cloudflare Pages / GitHub Pages.
Paiement **à la livraison uniquement** : espèces ou Mobile Money à la réception. Aucun paiement en ligne.

## Contenu

- `index.html` : tout le site (menu, panier, formulaire de commande, confirmation).
- Menu actuel (à adapter) : Jollof Rice, Waakye, Banku & Tilapia, Fufu, Kenkey, Red Red, Kelewele, Riz Frit, Soupe de Cacahuète.
- Prix en GHS. Livraison : 15 GHS, gratuite dès 120 GHS. Délai annoncé : 45–60 min, Accra.
- Les commandes sont enregistrées dans le navigateur du client (`localStorage`, clé `saveurs_orders`) et un numéro de référence `CMD-XXXXXX` est affiché. Pour recevoir les commandes en production, connectez le formulaire à un service de votre choix (par exemple un numéro WhatsApp, un e-mail, ou une fonction Cloudflare Workers) — ne laissez pas les commandes uniquement en local si vous lancez le site en réel.

## Modifier le site

1. Ouvrez `index.html`.
2. Modifiez le nom du restaurant, les plats, les prix et les zones dans le tableau `MENU` en JavaScript et dans les sections HTML.
3. Remplacez les images par vos propres photos si possible.
4. Redéployez : chaque `git push` vers la branche principale redéploie automatiquement sur Cloudflare Pages si le projet est connecté à ce dépôt.

## Déploiement

- Dépôt GitHub : à créer sous le nom `saveurs-accra` (ou équivalent).
- Hébergement : Cloudflare Pages, projet relié au dépôt, répertoire de sortie : racine (`.`), aucune commande de build.
- Aucune variable d'environnement requise pour cette version statique.

## À compléter avant un lancement réel

- [ ] Numéro de téléphone / WhatsApp du restaurant
- [ ] Adresse exacte et zones de livraison réelles
- [ ] Prix et menu définitifs, photos des plats
- [ ] Moyen de réception des commandes (téléphone, WhatsApp, e-mail ou backend)
