# Prospection cabinet

Outil interne d’une maison de santé, avec des automatisations IA intégrées. L’IA prépare, l’humain valide : aucune décision médicale n’est prise par l’IA.
Un seul fichier autonome : ouvrez `index.html` dans un navigateur, aucune installation.

- Profils : Gérant, Médecin, Secrétaire / assistant (sélecteur en haut du menu). Le menu et le tableau de bord s’adaptent au profil.
- Modules : tableau de bord, agenda (jour et semaine), patients, secrétariat IA, demandes patients, comptes rendus, documents, rappels et absences, tâches, modèles de réponses. Activité et pilotage, Automatisations, Équipe et paramètres sont réservés au gérant.
- Les éléments générés par l’IA portent un badge « IA ».
- Données enregistrées dans le stockage local du navigateur ; import et export CSV des patients dans Équipe et paramètres. Toutes les données d’exemple sont fictives.
- Raccourcis dans le secrétariat IA : `1` à `5` pour traiter l’appel sélectionné, `Ctrl + Entrée` pour enregistrer et passer au suivant.

## Prospection

Menu « Prospection » : le fichier des cabinets à démarcher pour l’offre « Secrétariat IA pour cabinet » (page de l’offre : `offre.html`).

- 30 cabinets autour de Nice déjà saisis, relevés dans des annuaires publics (PagesJaunes, Doctolib, annuaires de maisons de santé). Coordonnées à vérifier avant l’appel ; « à trouver » quand le numéro manque.
- Fiche par cabinet : coordonnées, logiciel d’agenda, décideur, appels manqués, RDV non honorés, perte estimée, objection, notes, historique.
- Boutons rapides après un appel (pas de réponse, à rappeler, audit calé, pas intéressé) qui mettent à jour le statut et la date de relance.
- Objectif de la semaine (3 cabinets contactés), relances en retard, export CSV.
- Stockage local séparé des données du cabinet (clé `prospection-cabinets-v2`).
