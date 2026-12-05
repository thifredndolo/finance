# 06: Intérêts + projection de sortie de dette

**What to build:** L'utilisateur voit, pour chaque dette, les intérêts projetés, le tableau de remboursement depuis le solde actuel et la date de sortie de dette, avec une alerte quand la dette ne s'amortit pas.

**Blocked by:** 05

**Status:** ready-for-agent

- [ ] Le taux mensuel effectif est calculé depuis l'APR annuel effectif et les intérêts sont arrondis au centime le plus proche (half-up).
- [ ] La projection d'un prêt amortissable respecte le paiement mensuel fixe et ajuste le dernier paiement.
- [ ] Le minimum revolving vaut le maximum entre le plancher et le pourcentage du solde, et les intérêts s'accumulent au mois.
- [ ] Le BNPL à 0 % et la dette informelle ne génèrent pas d'intérêts ; un APR BNPL renseigné est pris en compte.
- [ ] Une alerte affiche le montant extra nécessaire quand le minimum ne couvre pas les intérêts.
- [ ] La fiche dette affiche le tableau de projection et la date de sortie depuis le solde actuel.
- [ ] Le jour d'échéance est ramené au dernier jour du mois si nécessaire ; les calculs utilisent le fuseau Europe/Paris.
- [ ] Des tests table-driven couvrent les arrondis, le dernier paiement, le changement d'heure et une dette déjà à zéro.
- [ ] Les résultats sont déterministes avec une horloge fixe injectée.
