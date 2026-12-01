# Budget Pilot

Gestionnaire de budget personnel et d'emménagement, conçu comme une PWA mobile.

## Fonctions
- Vue mensuelle : revenus, charges fixes, dépenses variables, épargne prévue et reste estimé.
- Saisie des opérations datées (revenus, dépenses, épargne).
- Projet emménagement : enveloppe, achats planifiés/achetés et montant restant.
- Export/import JSON pour sauvegarder ou restaurer les données.
- Mode hors ligne via service worker.

## Données et confidentialité
Les données sont stockées dans le `localStorage` du navigateur sur l'appareil. Aucun compte bancaire, API, serveur ou synchronisation cloud n'est utilisé. Exporter régulièrement une sauvegarde JSON est recommandé. La suppression des données du navigateur peut effacer le budget.

## Déploiement
Le dossier `budget-manager/` est autonome. Pour publier avec GitHub Pages, sélectionner la branche de déploiement et le dossier `/budget-manager` dans les paramètres Pages si cette option est disponible, ou copier le contenu du dossier à la racine d'un dépôt dédié.

Ouvrir `index.html` via un serveur HTTPS pour installer l'application sur iPhone (Safari → Partager → Sur l'écran d'accueil).

> Les calculs sont des estimations budgétaires, pas un relevé bancaire. Renseigner les montants réels avant de prendre une décision financière.