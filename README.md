# THE HIVE — Bureau d’études BTP

Site vitrine de THE HIVE, bureau d’études techniques basé à Libreville, au Gabon. Le site présente les prestations, les projets réalisés, l’équipe et une demande de devis par WhatsApp.

**Site en ligne :** https://kiranorules.github.io/THE-HIVE-241/

## Contenu

- `index.html` — site vitrine et interface d’administration protégée par Supabase Auth et les règles RLS.
- `privacy.html` — notice de confidentialité décrivant le formulaire de devis, l’hébergement et la mesure d’audience.
- `assets/brand/` — ressources de marque.
- `assets/projects/` — visuels des projets.
- `supabase-config.js` — paramètres publics de connexion à Supabase et de mesure d’audience.
- `supabase-setup.sql` — schéma, politiques d’accès et configuration du stockage Supabase.
- `robots.txt` et `sitemap.xml` — consignes d’exploration et plan du site pour les moteurs de recherche.

## Aperçu local

Le site est statique. Depuis la racine du dépôt, lancez un serveur HTTP local :

```bash
python3 -m http.server 8000
```

Puis ouvrez http://localhost:8000. Les bibliothèques Supabase et GSAP sont chargées depuis des CDN; une connexion Internet est nécessaire pour ces fonctionnalités.

## Déploiement

Le site est publié avec GitHub Pages à l’adresse indiquée ci-dessus. Pour conserver cette adresse, configurez GitHub Pages sur la branche `main` et à la racine (`/`). Les chemins du sitemap et de `robots.txt` ciblent cette URL.

## Configuration Supabase (facultative)

Le site reste une vitrine statique sans configuration Supabase. L’administration du contenu et des images est désactivée tant que Supabase Auth et ses règles de sécurité ne sont pas configurés; aucun mot de passe local ne permet de contourner cette exigence.

1. Dans le tableau de bord Supabase, exécutez `supabase-setup.sql` une fois dans l’éditeur SQL.
2. Dans `supabase-config.js`, renseignez l’URL du projet et sa clé **publishable/anon**.
3. Créez le compte administrateur dans Supabase Auth, puis ajoutez son UUID à `public.hive_admins` avec l’instruction commentée à la fin de `supabase-setup.sql`.
4. Les politiques RLS du script autorisent les lectures publiques du contenu publié et réservent les écritures aux UUID présents dans `public.hive_admins`. Ne mettez jamais de clé `service_role` dans le site ou dans le dépôt.
5. L’identifiant GA4 reste vide tant que sa configuration et le consentement ne sont pas activés. La notice publiée dans `privacy.html` décrit les données du formulaire et les traitements actuellement configurés; faites-la vérifier par un conseil juridique avant de la considérer comme un avis juridique validé.

## Contact

Le site permet de contacter THE HIVE via WhatsApp au **+241 077 21 94 69**.
