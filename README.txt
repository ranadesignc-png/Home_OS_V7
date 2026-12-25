HOME OS V8.2 - iPhone 16

Mise a jour depuis V7 :
- Dettes : validation des montants, solde restant, statut soldee/en cours et historique date/ montant / note des reglements.
- Stock : mouvements traces pour les achats de tickets, ajouts manuels, ajustements et changements d'emplacement ; historique des mouvements et prix d'achat par ligne.
- Anti-doublon sur ajout manuel (meme produit, emplacement et unite) ; les lignes de ticket fusionnent seulement si produit, emplacement et unite correspondent exactement apres normalisation du nom.
- Synchronisation de la liste de courses : les suggestions de stock qui ne sont plus sous le seuil sont retirees (les articles coches et les ajouts manuels sont conserves).
- Famille : photos individuelles, ajout/remplacement/suppression ; photos redimensionnees et stockees localement sur cet iPhone.

Installation : remplace les fichiers de la version precedente par tous les fichiers de cette archive a la racine de ton hebergement GitHub Pages. Avant la mise a jour, exporte une sauvegarde JSON depuis Reglages. Conserve la meme adresse du site et le meme navigateur pour retrouver les donnees locales.

Les donnees restent dans le navigateur de l'iPhone (localStorage + IndexedDB). Les photos de famille et tickets sont integrees a la sauvegarde JSON ; garde une copie securisee. Ne partage pas cette sauvegarde publiquement.

OCR ticket : Tesseract.js et les donnees francaises sont telecharges au premier usage ; l'analyse est faite dans le navigateur. Verifie toujours les articles, quantites, prix et total avant envoi au stock.
