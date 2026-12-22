# Vendria — règles communes
## Règles appliquées
- Avant toute tâche, ouvre le dépôt officiel par son chemin absolu, vérifie la racine, la branche et le commit, puis lis ses instructions.
- App : ~/Developer/vendria_immobilier · serveur : ~/Developer/vendria_server · site : ~/Developer/venorys-confidentialite.
- Pour lire main depuis une autre branche, utilise `git show main:<chemin>` dans le dépôt officiel.
- Une vérification reste en lecture seule. Traite un seul sujet, limite les changements au périmètre validé et signale les contradictions avant modification.
- Travaille sur une branche dédiée depuis la base validée. Ne mélange pas les travaux en cours.
- Si un worktree est nécessaire, crée-le pour cette tâche sous ~/.codex/worktrees/<tâche>/<dépôt> et retire-le à la fusion ou à l’abandon du lot.
- Git conserve les anciennes versions. Ne crée aucune copie d’archive dans le projet.
- Les documents restent dans OneDrive › Vendria et le suivi dans Rappels › Vendria.
- Vérifie les différences et la non-régression. Pour l’app, lance l’analyse Flutter et la suite complète avant le commit sur la branche.
- Pour l’app, après le commit, installe sur l’iPhone si demandé, attends la validation de l’utilisateur, puis fusionne et pousse seulement sur autorisation.
- Ne désinstalle jamais l’app et n’efface jamais les données sans accord explicite, même pour tester. Installe par-dessus la version existante.
- Ne lis, n’affiche, n’extrais et ne copie aucun secret, identifiant réel, jeton ou mot de passe, même dans un fichier temporaire ou un journal.
- Seule la compilation lit la configuration privée de l’app. Ne la modifie pas et ne la publie pas.
- Toute fusion, tout push, déploiement, changement de production ou envoi à Apple nécessite l’autorisation correspondante. Aucun push serveur si les tests échouent.
- Après fusion validée et push vérifié, retire les branches fusionnées sauf consigne de conservation ou dépendance Render. Ne force pas le push.
- Les formulations communes de l’app et du site évoluent ensemble dans le périmètre autorisé. Signale tout décalage entre versions sans publier prématurément.
- Ne présente pas une fonction prévue comme disponible. Une règle en attente ne vaut pas autorisation de la réaliser.

## Site — règles appliquées
- Distingue le site publié sur main de la préparation de la 1.5. Un push sur main peut publier le site.
- Garde la présentation validée, la photographie d’accueil, le bouton App Store et les ressources officielles.
- L’icône carrée bleu nuit aux coins arrondis précède VENDRIA, en bleu nuit sur fond clair et en blanc sur fond foncé.
- Le logo actuel reste officiel. N’utilise ni les anciens essais ni le logo VENDRIA IMMOBILIER.
- Vendria est votre coach. Vendria vouvoie, conseille au bon moment et laisse le client choisir. L’IA reste un moyen technique.
- Les actions personnelles sont au « je ». Les intitulés, le parcours, les offres et le coach restent cohérents avec la version de l’app concernée.
- Conserve « Je décris mon bien », « Je prépare mon annonce », « Je prépare mon dossier » et « Je publie mon annonce ».
- Les formules se nomment Mon Projet Découverte et Mon Projet Complet. Utilise « Sans achat » et « Vendria vous accompagne à chaque étape ».
- Mon Projet Complet coûte 19,99 € par projet en paiement unique sans abonnement. Garde une espace insécable avant €.
- La conservation initiale de Complet est d’un an après achat vérifié, sans raccourcir les échéances déjà enregistrées.
- La création initiale fixe le départ des 30 jours de Découverte puis des 7 jours supplémentaires. Distingue compte et appareil.
- Scaleway Transactional Email envoie les codes de connexion. Garde les informations des prestataires cohérentes entre les pages.
- Respecte le bleu nuit, l’ivoire, le champagne, Cormorant Garamond et Jost. Conserve les noms accessibles et les en-têtes du comparatif.
- Vérifie les pages concernées sur ordinateur et mobile, les liens, le clavier, les textes agrandis et l’accessibilité. Distingue simulation et écoute VoiceOver réelle.
- Ne change aucun texte juridique hors demande. Avant publication, vérifie les dates et la cohérence avec la version distribuée.
## Décidé, pas encore réalisé sur le site publié
- Le sous-titre de Suivi devient « Je suis mon projet ». Vendria parle en son nom. Réserve « obligatoire » aux obligations réglementaires vérifiées sur source officielle.
- À la sortie de la 1.5, vérifie le parcours réel de suppression du compte et des projets puis publie les consignes SUPPRIMER correspondantes.
- Distingue retrait réversible d’un projet Complet et suppression définitive. Ne présente pas le retrait d’une pièce du classeur comme restaurable.
- La prolongation à 9,99 € par année supplémentaire reste au futur tant que la fonction est indisponible.
- Précise la suspension de la suppression automatique et des rappels pendant la vérification d’achat et le délai local après le dernier avertissement.
- Vérifie les plafonds de photos des six types de biens, le repère local, l’estimation et la copie avec avertissement en cas de DPE incomplet.
- Le projet de logo commun attend après la 1.5.
