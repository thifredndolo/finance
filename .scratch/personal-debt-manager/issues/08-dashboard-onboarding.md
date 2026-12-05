# 08: Tableau de bord + onboarding initial

**What to build:** L'utilisateur arrive sur un tableau de bord qui synthétise sa dette, ses urgences et sa date de sortie projetée, et un nouvel utilisateur est guidé par un onboarding en trois étapes.

**Blocked by:** 06, 07

**Status:** ready-for-agent

- [ ] Le tableau de bord affiche la dette totale, la prochaine échéance, la date de sortie projetée, le minimum mensuel, le budget extra, la répartition par type et les intérêts projetés.
- [ ] Les dettes à venir et en retard sont triées par urgence avec les badges en retard, critique (≤ 7 jours), courte (≤ 30 jours) et proche (≤ 90 jours).
- [ ] La date de sortie et les intérêts projetés incluent les minimums et le budget extra.
- [ ] L'onboarding propose la passkey si elle manque, la première dette, puis les revenus/charges et le budget extra ; il est passable et son achèvement est mémorisé.
- [ ] Un utilisateur sans données voit des états vides avec un appel à l'action vers l'onboarding.
- [ ] L'écran est utilisable sur mobile, les montants sont en EUR fr-FR et les badges ne reposent pas uniquement sur la couleur.
- [ ] Des tests d'intégration couvrent les agrégats ; un test E2E couvre l'onboarding complet.
- [ ] Tous les libellés sont en français et le ton reste sobre et non culpabilisant.
