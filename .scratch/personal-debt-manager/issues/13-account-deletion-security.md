# 13: Suppression de compte + durcissement sécurité/vie privée

**What to build:** L'utilisateur peut supprimer définitivement son compte après confirmation par passkey et export de ses données, et l'application applique les protections de sécurité et de vie privée attendues.

**Blocked by:** 03, 12

**Status:** ready-for-agent

- [ ] La suppression de compte exige une confirmation par passkey et un export préalable, ou une confirmation explicite de perte de données.
- [ ] La suppression efface en cascade dettes, écritures, récurrences, réglages, rappels, digests, passkeys, sessions et codes de récupération.
- [ ] Après suppression, aucune donnée n'est accessible et l'utilisateur est déconnecté.
- [ ] Les en-têtes CSP, HSTS, X-Frame-Options, Referrer-Policy et Permissions-Policy sont présents.
- [ ] Le rate limiting protège l'authentification et l'envoi de magic links.
- [ ] Les logs serveur n'exposent ni montant ni email ; aucune analytics ni Sentry n'est chargée.
- [ ] Une mention de vie privée minimale décrit les données collectées, leur finalité, l'hébergement UE et la suppression.
- [ ] Des tests d'intégration couvrent la cascade et les guards ; un test E2E couvre la suppression avec confirmation.
