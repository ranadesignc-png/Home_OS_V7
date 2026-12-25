HOME OS V8.3 — iPhone 16

Nouveautés :
- Charges fixes et contrats : bouton « Valider paiement » avec montant réellement payé, date réelle et note/référence.
- Paiements partiels possibles : le solde restant est affiché et l'échéance ne se renouvelle qu'une fois le montant du cycle entièrement réglé.
- À la fin du paiement complet, la prochaine échéance est calculée depuis la date réelle du dernier règlement : 1 mois, 3 mois, 1 an ou 7 jours selon la fréquence. Les fins de mois sont gérées (ex. 31 janvier → dernier jour de février → 31 mars).
- Chaque paiement crée une dépense liée dans Transactions et un historique dans le contrat. Les dépenses liées ne peuvent pas être modifiées/supprimées séparément, pour éviter les écarts entre l'historique et la comptabilité.
- Alertes : les échéances en retard sont maintenant signalées, pas seulement celles des 7 prochains jours.
- Correction des dates locales (Tunisie) pour éviter les décalages dus à UTC.
- Le solde disponible ne soustrait plus une deuxième fois les charges déjà payées : il tient compte des paiements saisis et du reste à payer des charges exigibles ce mois-ci.
- Synchronisation de stockage améliorée avec horodatage pour limiter le risque qu'un ancien état IndexedDB remplace une sauvegarde locale plus récente.
- Les dettes, stocks, photos de famille et tickets V8.2 sont conservés ; la migration ajoute simplement l'historique des paiements des contrats.

Installation :
1. Depuis HOME OS V8.2, exporte d'abord une sauvegarde JSON dans Réglages.
2. Décompresse cette archive et remplace les fichiers de l'ancien hébergement par les fichiers à la racine de l'archive (index.html, sw.js, manifest.webmanifest et dossier icons).
3. Conserve la même adresse GitHub Pages et le même navigateur Safari sur l'iPhone. Ne supprime pas les données du site.
4. Ouvre le site dans Safari, actualise-le puis relance le raccourci.

Données :
- Même clé localStorage : maisonOS_local_v1.
- Même base IndexedDB : HomeOS_DB / store state / clé main.
- Aucun compte ni cloud ; les données et photos restent dans le navigateur de l'iPhone.
- Exporte régulièrement une sauvegarde JSON et garde-la dans un endroit sûr.

Limite importante : les alertes d'échéance sont calculées lorsque HOME OS est ouvert. Cette PWA locale ne garantit pas l'envoi de notifications push lorsque Safari/l'application est fermé.
