# 12: Export CSV/JSON + restauration + sauvegarde Blob

**What to build:** L'utilisateur exporte toutes ses données en CSV et en JSON, restaure un export JSON avec confirmation, et une sauvegarde quotidienne est conservée hors de la base.

**Blocked by:** 11

**Status:** ready-for-agent

- [ ] L'export CSV couvre les dettes, les paiements et les récurrences, avec les mêmes formats que l'import.
- [ ] L'export JSON est complet et versionné (schéma, horodatage, tables) et se télécharge depuis les réglages.
- [ ] La restauration JSON valide la version du schéma et remplace toutes les données dans une transaction, après confirmation explicite.
- [ ] Une version de schéma inconnue est refusée avec un message clair, sans modification des données.
- [ ] Un backup JSON quotidien part à 02:00 Europe/Paris vers Vercel Blob en région `fra1`, avec une rétention de 30 jours.
- [ ] Un drill de restauration est exécuté sur une base de test et documenté dans le runbook.
- [ ] Un échec de backup est visible dans les logs et n'empêche pas l'application de fonctionner.
- [ ] Des tests d'intégration couvrent l'export, la restauration et l'idempotence du backup ; un test E2E couvre un export puis une restauration.
