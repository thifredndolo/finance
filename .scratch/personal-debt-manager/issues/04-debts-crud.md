# 04: CRUD dettes + liste/détail

**What to build:** L'utilisateur peut ajouter, consulter, modifier, rechercher et archiver des dettes des cinq familles (amortissable, revolving, BNPL, informel, autre), avec des montants en centimes, un APR en points de base et une échéance.

**Blocked by:** 03

**Status:** ready-for-agent

- [ ] Créer une dette de chaque type avec les champs requis validés : nom, type, solde, APR, mode de minimum, échéance.
- [ ] Les montants sont stockés en centimes et l'APR en points de base ; la saisie accepte les euros avec virgule ou point.
- [ ] La liste affiche solde, APR, minimum, prochaine échéance et statut, avec recherche, filtres (actives/archivées, type) et tri (échéance, APR, solde).
- [ ] La fiche détail affiche toutes les données, le principal initial et le pourcentage remboursé.
- [ ] Modifier une dette met à jour la liste et le détail sans casser l'historique.
- [ ] Archiver retire la dette des dettes actives sans perdre ses données ; elle reste consultable dans les archives.
- [ ] Les dettes sont rattachées à l'utilisateur connecté ; aucune donnée d'un autre utilisateur n'est accessible.
- [ ] Des tests d'intégration couvrent le CRUD, la validation et l'isolation par utilisateur ; un test E2E couvre ajout, édition et archivage.
- [ ] Les messages d'erreur sont en français, explicites et accessibles.
