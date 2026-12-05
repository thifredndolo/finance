# 07: Revenus/charges récurrents + budget extra

**What to build:** L'utilisateur enregistre ses revenus et charges récurrents, fixe un budget extra mensuel de remboursement, et voit son reste à vivre calculé à partir des minimums de dettes.

**Blocked by:** 04

**Status:** ready-for-agent

- [ ] Créer, modifier et archiver un revenu ou une charge avec libellé, catégorie fixe, montant, fréquence et prochaine date.
- [ ] Les fréquences mensuelle, hebdomadaire, bimensuelle, trimestrielle et annuelle sont supportées ; les montants sont en centimes.
- [ ] Le budget extra mensuel est enregistré dans les réglages et modifiable.
- [ ] Le reste à vivre est calculé comme revenus récurrents moins charges récurrentes moins minimums des dettes actives.
- [ ] Les récurrences inactives ou archivées sont exclues du calcul.
- [ ] L'écran budget affiche le détail revenus, charges, minimums de dettes et budget extra.
- [ ] Les récurrences sont rattachées à l'utilisateur connecté ; la validation et les erreurs sont accessibles.
- [ ] Des tests d'intégration couvrent le calcul du budget ; un test E2E couvre l'ajout d'une récurrence et la modification du budget extra.
