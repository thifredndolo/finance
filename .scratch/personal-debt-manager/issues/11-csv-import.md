# 11: Import CSV

**What to build:** L'utilisateur importe plusieurs dettes, paiements ou récurrences depuis un fichier CSV, avec aperçu, validation ligne par ligne et import tout ou rien.

**Blocked by:** 05, 07

**Status:** ready-for-agent

- [ ] Trois templates CSV téléchargeables existent : dettes, paiements, revenus/charges.
- [ ] L'import accepte l'UTF-8, les dates ISO, les montants en euros avec point ou virgule, et détecte automatiquement le délimiteur virgule ou point-virgule.
- [ ] Un aperçu affiche les lignes valides et invalides avant confirmation.
- [ ] Une erreur indique le numéro de ligne, le champ et la raison, en français.
- [ ] L'import est transactionnel : aucune ligne valide n'est importée si une ligne est invalide.
- [ ] Les doublons (même libellé, date et montant) sont signalés et importables après confirmation.
- [ ] Les données importées sont rattachées à l'utilisateur connecté ; un paiement doit pointer vers une dette existante et unique.
- [ ] Des tests d'intégration couvrent les trois templates, les cas invalides et le rollback ; un test E2E couvre un import valide et un import invalide.
