# 10: Digest de rappels + planification + snooze

**What to build:** L'utilisateur reçoit un seul digest email quotidien pour les échéances courtes et les retards, peut mettre une dette en snooze, et voit les échecs d'envoi dans l'application.

**Blocked by:** 07, 08

**Status:** ready-for-agent

- [ ] Le digest part une fois par jour à 08:00 Europe/Paris via le schedule Vercel ; un second déclenchement le même jour n'envoie rien.
- [ ] Les jalons J-7, J-3, J-1, J et les rappels de retard tous les 3 jours sont sélectionnés correctement.
- [ ] Le digest regroupe les dettes avec libellé, montant, échéance, badge et lien vers l'application, sans détail bancaire.
- [ ] Un paiement partiel maintient le rappel du reliquat ; un solde à zéro arrête les rappels.
- [ ] Le snooze de 24 heures exclut la dette des digests jusqu'à expiration.
- [ ] Un échec Brevo est journalisé et réessayé au prochain run ; une bannière in-app apparaît après deux échecs consécutifs.
- [ ] L'historique des rappels envoyés est consultable dans les réglages.
- [ ] Les rappels peuvent être désactivés et l'email de digest modifié.
- [ ] Des tests d'intégration avec fake `EmailSender`, horloge fixe et base réelle couvrent l'idempotence, le changement de date d'échéance et les jalons.
