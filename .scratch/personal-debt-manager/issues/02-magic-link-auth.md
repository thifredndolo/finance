# 02: Auth mono-utilisateur par magic link + emails transactionnels

**What to build:** Le premier utilisateur peut demander un magic link, se connecter, accéder au shell protégé et se déconnecter. L'inscription est fermée après la création du compte unique, et l'envoi d'emails passe par une abstraction réutilisable pour les rappels.

**Blocked by:** 01

**Status:** ready-for-agent

- [ ] Un magic link valide connecte le premier utilisateur et crée le compte unique.
- [ ] Après le premier compte, l'inscription est fermée : une adresse inconnue ne crée pas de compte et reçoit un message neutre.
- [ ] La session dure 30 jours avec un cookie HttpOnly, Secure et SameSite=Lax ; la déconnexion révoque la session.
- [ ] Les routes applicatives redirigent vers la connexion quand aucune session valide n'existe.
- [ ] Un email de magic link est envoyé via une abstraction `EmailSender` (Brevo en production, fake en test) avec un template React Email sans donnée financière.
- [ ] Une limitation de débit basique protège la demande de magic link.
- [ ] Le shell protégé affiche la navigation basse et l'action de déconnexion.
- [ ] Un test Playwright couvre : demande de lien, lecture de la boîte email de test, connexion, accès au shell, déconnexion.
