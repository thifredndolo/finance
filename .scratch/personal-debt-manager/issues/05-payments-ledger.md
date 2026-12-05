# 05: Paiements, frais, remboursements, ajustements + registre

**What to build:** L'utilisateur enregistre un paiement en moins de 30 secondes, ainsi que des frais, remboursements et ajustements, et voit le solde mis à jour avec un historique immuable des écritures.

**Blocked by:** 04

**Status:** ready-for-agent

- [ ] L'action Payer ouvre un formulaire avec la dette sélectionnée, le minimum prérempli et la date du jour.
- [ ] Un paiement met à jour le solde et crée une écriture immuable avec le solde après écriture.
- [ ] Les frais, remboursements et ajustements sont enregistrables et modifient le solde dans le bon sens.
- [ ] Pour un prêt amortissable, la répartition principal/intérêts est calculée puis corrigeable ; le solde ne passe pas sous zéro.
- [ ] Pour un revolving, le paiement solde d'abord les intérêts puis le principal.
- [ ] Un paiement partiel conserve le reliquat et l'échéance ; un solde à zéro arrête les rappels.
- [ ] L'historique d'une dette affiche type, date, montant, principal, intérêts, frais et solde après.
- [ ] Une écriture ne peut être ni modifiée ni supprimée ; une correction se fait par écriture inverse.
- [ ] Des tests d'intégration couvrent les cas de paiement et un test E2E couvre le paiement rapide.
