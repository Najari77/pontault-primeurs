# PONTAULT PRIMEURS – base de démarrage

Cette archive contient une base frontend React/Vite connectable à Supabase. Elle n'est pas encore une application de production : création de clients et encaissement restent désactivés tant que l'authentification, les rôles et les fonctions serveur ne sont pas validés. Cela évite d'exposer les données.

## Configuration
1. Copier `.env.example` vers `.env`.
2. Renseigner `VITE_SUPABASE_URL` et `VITE_SUPABASE_ANON_KEY` depuis Supabase > Project Settings > API.
3. Ne jamais utiliser la clé `service_role` dans le navigateur ou dans GitHub.
4. Sur un ordinateur ou un environnement de développement : `npm install`, puis `npm run dev`, puis `npm run build`.

## À terminer avant publication réelle
- Fonction serveur sécurisée pour créer les comptes clients et les codes d'accès temporaires.
- Contrôle des politiques RLS et attribution du rôle commerçant.
- Caisse via RPC sécurisée avec protection anti-doublon.
- Espace client, QR, historique, récompenses, promotions, campagnes et PWA.
- Consentement et désinscription avant tout SMS commercial.

Utiliser uniquement des données fictives en test. Ne jamais publier de clés secrètes ni de données personnelles.
