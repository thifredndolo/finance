# 09: Simulateur + stratégies de remboursement

**What to build:** L'utilisateur compare trois stratégies de remboursement (échéance la plus proche, avalanche, boule de neige), ajuste son budget extra et voit la date de sortie, les intérêts totaux et l'évolution des soldes.

**Blocked by:** 06, 07

**Status:** ready-for-agent

- [ ] La simulation compare les stratégies échéance la plus proche, avalanche et boule de neige.
- [ ] Chaque stratégie affiche la date de sortie, le total des intérêts et l'ordre de remboursement des dettes.
- [ ] Le budget extra est ajustable sans modifier les données, et les résultats se recalculent immédiatement.
- [ ] Un graphique montre l'évolution des soldes pour les stratégies comparées.
- [ ] Une dette non amortissable affiche un avertissement et le budget extra nécessaire pour commencer à amortir.
- [ ] La stratégie par défaut est modifiable dans les réglages et présélectionnée dans le simulateur.
- [ ] Les résultats sont déterministes avec une horloge fixe ; des tests couvrent les trois stratégies et les cas d'égalité.
- [ ] Un test E2E couvre la comparaison des stratégies et le changement de budget extra.
