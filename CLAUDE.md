# StockZone — notes pour Claude

App de gestion de stock (français) : un seul fichier `index.html` (~11 000 lignes, JS vanilla, sans framework ni build), PWA hébergée sur GitHub Pages (`https://lindns118.github.io/stockzone/`, publiée depuis `main`). L'utilisateur s'en sert surtout sur téléphone Android (Brave) et ouvre les exports dans Excel.

## Règles de l'utilisateur (importantes)
- **Ne jamais modifier l'inventaire / le stock sans le dire.** Avant toute action incertaine sur un produit, une quantité ou un prix : **demander d'abord**.
- Répondre en français, simplement, sans jargon technique.
- Chaque changement : PR sur `main`, puis demander « Je merge ? » (squash-merge après accord).

## Déploiement / Git
- Branche de travail : `claude/fix-git-detection-oSEUf`. Avant chaque tâche : `git fetch origin main && git checkout -B claude/fix-git-detection-oSEUf origin/main`, puis push `--force-with-lease`.
- GitHub : pas d'outils MCP GitHub ; utiliser `gh api` REST (`gh pr` ne marche pas) :
  - créer : `gh api repos/Lindns118/stockzone/pulls -X POST -f title=… -f head=claude/fix-git-detection-oSEUf -f base=main -F body=@fichier.md`
  - merger : `gh api repos/Lindns118/stockzone/pulls/N/merge -X PUT -f merge_method=squash -f sha=<HEAD> -f commit_title=…`
- **Incrémenter `CACHE` dans `sw.js`** (`stockzone-vNN`) à chaque changement, sinon le téléphone garde l'ancienne version. Mise à jour visible 1–3 min après le merge (fermer/rouvrir l'onglet).
- Pied de PR : `🤖 Generated with [Claude Code](https://claude.com/claude-code)` + lien de session.

## Données (`S`, sauvegardé en localStorage + Google Drive)
- `S.zones[k].products[]` : `{id,name,category,qty,unit,seuil,sized,sizes{S:..},suppliers[{prix,devise,…}],prixHist[{date,prix,devise}],history[]}` (zones : entrepot, office, vetements, + zones perso).
- `history[]` types : `inventaire`/`inventaire_base` (`qty`, `sizes`), `livraison` (`qty`, `sizes`, `prix` = **unitaire**, `devise`, `fournisseur`, `cmdId`, `noStock`, `stockMode:'absorb'`, `absorbedFrom[{id,qty}]`), `don` (`qty`, `size`, `person`, `horsStock`), `pret/emprunt/retour_*`, `vente` (qty négative).
- `S.attributions[]` (distributions de vêtements) : `{id,person,packId,packName,date,items[{productId,name,qty,size}],refused[],pending[],preInventory,signature}`.
- `S.livraisonsEnCours[]` (commandes) : `{id,zone,pid,name,unit,qty,sizes,prix,devise,fournisseur,dateCommande,datePrevue,status:'encours'|'recu',dateRecu,qtyRecu}`.
- Autres : `S.persons`, `S.vetPacks`, `S.prets`, `S.fournisseurs`.
- Dates : `today()` = `YYYY-MM-DD` ; `stampDate()` ajoute l'heure si c'est aujourd'hui (ordre inventaire/livraison du même jour).

## Règles de calcul (à respecter partout)
- **Stock** (`recalcQty`) = dernier inventaire + livraisons postérieures (sauf `noStock`) + prêts/ventes − part des dons prise sur le stock (`qty − horsStock`), jamais < 0.
- **Livraison** (`applyLivraison`) : datée **avant le dernier inventaire** → ne change pas le stock. Modes : ajouter / `absorb` (reprend les dons « hors stock » faits après sa date) / `noStock` (ne compte pas en stock ni en conso).
- **Don** (`applyDon`) : retire du stock (de la taille si article à tailles) sans descendre sous 0 ; le surplus est `horsStock` et compte quand même comme distribué.
- **Consommation** entre deux inventaires = début + livraisons (hors `noStock`) + prêts/ventes − fin + `horsStockIn()`. Annuel : réparti par jour (`calcMonthlyUse`, `calcSizeMonthly`). Les ventes ne comptent pas en consommation.
- **Prix** : prix actuel = `getProductPrice` (suppliers) ; historique `prixHist` (`trackPriceChange` remplace la ligne du même jour) ; `priceAtDate()` = prix en vigueur ; référence d'évolution = **prix de la 1re livraison avec prix**. Saisie dans les formulaires = **prix total** (unitaire = total ÷ quantité).
- `stockAtDate(p,date)` : stock estimé à une date.

## Fonctions / écrans principaux
- Zones + barre du bas : Entrepôt, Vêtements (mode `vet-mode` avec onglets), Office, Stats, Prêts, **🚚 Livraisons**, **⏳ En cours**, Alertes, Dons, Réglages.
- Fenêtre « Modifier la livraison » (`openEditLiv`) : 🗑 Supprimer / ⏳ Remettre en cours (`livDeleteOrPending`) : retire l'effet stock, rend les dons repris, retire le prix daté ; « en cours » réouvre la commande `cmdId` ou en crée une.
- Onglets Vêtements : Zone, Packs, Distribution (cases « À distribuer » / « Non voulu »), Personnes, Dispo, Chaussures, Dons (🔍 Vérifier les dons), 🚚 Livraisons, 📌 À distribuer, 📏 Sans taille, ⏳ En cours.
- Fiche produit (Historique) : 💶 Évolution des prix (modifier/supprimer/ajouter un prix daté).
- Fiche produit (Params) : 🔁 Changer d'unité (`convertProductUnit`) : quantités ×facteur, prix ÷facteur partout (historique, prixHist, suppliers, commandes, prêts, distributions) ; montants € inchangés. Liste « ligne par ligne » : chaque ligne d'historique peut recevoir une autre valeur (`_cuOv`), le montant € de la ligne reste identique et son prix unitaire est recalculé (prixHist / fournisseur suivent).
- Stats → Vue globale : valeur du stock, **📑 Rapport annuel Excel**. **📄 Modèle Excel vide** (`exportTemplateXLSX`) : feuilles Produits / Inventaires / Livraisons / Sorties à remplir (cases jaunes, `inputTxt`/`inputDate`) + Récap annuel en formules ; feuilles protégées (`protect:true`, sans mot de passe). Fonctions récentes en `_xlfn.` (MAXIFS).

## Exports Excel (générateur maison `buildXlsx`, sans librairie)
- Styles : `title, sub, head, int, dec, dec1, date, total, totalInt, totalDec, warn, txt, input (jaune), inputInt, pct, totalPct`. Supporte formules (`{f:…}`, sans valeur en cache → recalcul à l'ouverture), listes déroulantes (`validations`), colonnes/lignes/feuilles masquées, graphiques en lignes (`charts`), `filter:{row,cols,lastRow}`.
- Totaux sous les tableaux en `SUBTOTAL(109/103/101)` (suivent le filtre) ; le filtre s'arrête à la dernière ligne de données.
- Rapport annuel : Résumé, une feuille par zone, Évolution des prix, Vêtements par taille, Livraisons (toutes + par zone), **Données** (modifiable, cases jaunes) + Listes (masquée), **Analyse** (produit / année / mois 01-12, tableau horizontal, 3 graphiques). **Comparaison** (2 produits : utilisé, écart, coût, commandes, stock, prix, évolution % ; 4 graphiques à 2 courbes, noms de séries lus dans les cellules `nameRef`).
- Export Stats (`exportConsoXLSX`) : Résumé, par mois, livraisons, entre inventaires, par taille. CSV gardés pour Dispo / Stock tailles.

## Tests (dans le dossier scratchpad de la session, à recréer si effacé)
- Chromium : `/opt/pw-browsers/chromium` via Playwright (`NODE_PATH=$(npm root -g)`), page `file:///home/user/stockzone/index.html`.
- `sweep.cjs` : passe dans toutes les zones/onglets/fenêtres/exports et signale les erreurs JS.
- `coherence.cjs` : 26 contrôles (stock = recalcul, tailles = total, conso Stats = export = rapport annuel, livraisons, dons).
- LibreOffice (`soffice --headless --convert-to pdf|csv`) pour vérifier les fichiers Excel ; `pdftoppm` pour les aperçus.
- Ne pas `await` une action qui ouvre `confirm2` (attend un clic) ; fermer la signature avec `closeSignatureModal()`.
