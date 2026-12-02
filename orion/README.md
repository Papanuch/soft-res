# Orion – Réseau Avocats (version HTML autonome)

Un seul fichier, `index.html`, à ouvrir dans Edge ou Chrome : aucune installation, aucune connexion requise.

## Version 14 « Constellation »

Refonte visuelle de la version 13 « Lumen » (17.11.26). Toutes les fonctions sont conservées : annuaire, recherche en langage naturel, filtres, fiche avec note personnelle, mandats (tableau, constellation, kanban), assistant, courrier de mandat, conflits d'intérêts, couverture spécialités × cantons, tarifs par canton, carte, noms réels chiffrés (phrase de passe, accès délégués), export / import.

Design retenu : variante **sobre** (neutres chauds, un rouge bordeaux discret, angles nets, Inter). Une variante plus colorée et ludique a aussi été proposée mais n'est pas retenue.

Nouveautés :

- Thème clair sobre par défaut, mode nuit avec la touche `T` ou le bouton lune.
- Bandeau de recherche avec des pastilles de spécialité et une barre « Répartition du réseau » par canton : un clic filtre le réseau.
- Accueil avec quatre tuiles d'action et un « avocat du jour » pour découvrir le réseau.
- Carte : même fond de nuit et même réseau lumineux depuis Lausanne, avec en plus les étiquettes des cantons (nombre d'avocats), le repère du siège, le zoom (+ / −, molette) et le déplacement à la souris, et l'affichage de toutes les villes.
- Sur téléphone, barre d'onglets en bas de l'écran.

Suivi des mandats (02.12.26) :

- Quatre statuts : envoyé, accepté, en cours, clos (tableau, kanban sur quatre colonnes, formulaire, export CSV).
- Date d'acceptation et date de prochaine relance ; un mandat envoyé sans réponse depuis 7 jours, ou dont la relance est due, passe « à relancer ». Rappel à l'ouverture, filtre « À relancer », boutons « Accepté » et « Relancé » sur la fiche.
- Fiche avocat enrichie : historique des mandats, délai de réponse moyen, satisfaction moyenne (notes par dossier), honoraires.
- Tableau de bord : mandats du mois par statut, liste à relancer, manques du réseau (spécialités absentes par canton), tarifs moyens par canton et par spécialité.
- Les mandats existants restent compatibles : un ancien mandat « en cours » garde son statut.

Les données (annuaire anonymisé, noms réels chiffrés, carte, NPA) sont identiques à celles de `soft_res/seed/`.
