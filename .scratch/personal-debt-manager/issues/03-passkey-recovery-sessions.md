# 03: Passkey + codes de récupération + gestion des sessions

**What to build:** L'utilisateur peut enregistrer une passkey, se connecter avec elle, générer des codes de récupération à usage unique, et gérer ses passkeys et sessions depuis les réglages.

**Blocked by:** 02

**Status:** ready-for-agent

- [ ] Depuis les réglages, l'utilisateur enregistre une passkey sur un appareil compatible et peut se connecter avec elle.
- [ ] Le magic link reste disponible comme secours si la passkey échoue ou si l'appareil est perdu.
- [ ] Dix codes de récupération sont générés, affichés une seule fois, stockés hachés et utilisables une seule fois chacun.
- [ ] L'utilisateur liste et révoque ses passkeys et ses sessions actives.
- [ ] Une session révoquée perd immédiatement l'accès aux routes protégées.
- [ ] Les guards d'authentification sont couverts par des tests d'intégration.
- [ ] Un test Playwright couvre la connexion par passkey via un authenticator virtuel, ou une vérification manuelle documentée si l'environnement ne le permet pas.
- [ ] Le parcours de secours (magic link puis code de récupération) est expliqué dans l'application.
