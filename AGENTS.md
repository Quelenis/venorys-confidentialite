# AGENTS.md – Vendria

Render · Production
Production : vendria-francfort-preparation, Francfort, api.vendria.fr.
venorys_server, Ohio : relais temporaire des versions 1.4 uniquement.
Avant toute vérification ou intervention, confirmer le nom du service, sa région et son domaine. En cas de doute, s'arrêter.

Rappels · Sécurité
Avant toute modification, lire et garder en mémoire les titres et les notes de la liste concernée.
Vérifier le groupe, la liste, le titre du rappel et le champ ciblé avant chaque écriture.
Après toute erreur, reprendre une image de l'écran et relire les informations d'accessibilité avant de décider de continuer. Ne jamais répéter une action sans vérifier son résultat.
Si l'écran et les informations lues ne correspondent pas ou si un doute subsiste, s'arrêter sans écrire et prévenir l'utilisateur.
Modifier un seul rappel à la fois et relire chaque modification avant de passer à la suivante.
À la fin, rouvrir Rappels et comparer tous les titres et toutes les notes avec la lecture initiale.
Signaler immédiatement toute modification imprévue.

Avant toute tâche Vendria, ouvre le dépôt officiel avec son chemin absolu et lis ce fichier.
- App → ~/Developer/vendria_immobilier
- Serveur → ~/Developer/vendria_server
- Site → ~/Developer/venorys-confidentialite

Vérifie la racine avec `git rev-parse --show-toplevel`, puis la branche et le commit, avant de lire ou de modifier quoi que ce soit.
Pour lire main alors qu'une autre branche est ouverte, utilise `git show main:<chemin>` depuis le dépôt officiel.
N'utilise un worktree (~/.codex/worktrees/<tâche>/<dépôt>) que s'il a été créé pour la tâche en cours, et supprime-le avec `git worktree remove` dès la fusion ou l'abandon du lot.
Une seule branche de travail par dépôt en plus de main. Après validation et tests : fusion dans main, push, puis suppression de la branche en local et sur GitHub, sauf si un service Render en dépend.
Pas de dossier ni de branche d'archive : GitHub conserve l'historique du code.
Les documents sont dans OneDrive › Vendria (00 à 07, 90 Archives). Les checklists sont dans l'app Rappels (groupe Vendria), pas dans OneDrive.

# Vendria — site local

Ce site et l’app reprennent les mêmes phrases du parcours, des offres et du coach. Ne pas changer une formulation commune dans un seul des deux produits.

En interne, Vendria = le parcours ; le coach = la manière dont Vendria accompagne, pas un service distinct.
Côté client, un seul personnage : « Vendria est votre coach ». Jamais « votre coach » comme sujet séparé.

Parcours commun : Je décris mon bien · Je prépare mon annonce · Je prépare mon dossier · Je publie mon annonce · Je consulte mes échanges.
Sous-titre de Mon projet complet : « Tout votre projet, accompagné », en italique.

Le logo officiel est le V or et or rose sur fond bleu nuit, validé le 23/12/2026. Utilise les fichiers "Vendria - nouveau logo" de 03 Identité visuelle/Logos. L'ancien logo, dont "Vendria - icone officielle 1024.png", ne sert plus.

Le logo reprend l’icône carrée bleu nuit de l’application, aux coins arrondis, suivie de VENDRIA en bleu nuit sur fond clair et en blanc sur fond foncé. Utiliser les ressources d’origine de l’application.
Ce lot reste local : aucun push, publication, déploiement ou envoi à Apple. Les mentions CM2C ont été intégrées localement le 11 novembre 2026 après vérification de la convention, de l’attestation et du secteur B01. Cette intégration ne vaut pas validation complète des CGU/CGV ni autorisation de publication.
