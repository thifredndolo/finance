# 14: PWA + thème + accessibilité + formats français

**What to build:** L'application s'installe comme une PWA, fonctionne en shell hors ligne, propose les thèmes clair/sombre/système, respecte l'accessibilité AA et utilise les formats français.

**Blocked by:** 09, 10, 12, 13

**Status:** ready-for-agent

- [ ] L'application est installable avec un manifest, des icônes et un service worker ; le prompt d'installation apparaît après le premier paiement.
- [ ] Le shell et les dernières données consultées sont disponibles hors ligne ; un bandeau signale le mode hors ligne.
- [ ] Les écritures sont bloquées hors ligne avec un message explicite.
- [ ] Le thème clair, sombre ou système fonctionne et le choix est mémorisé.
- [ ] Un audit AA couvre les écrans principaux : contraste, cibles de 44 px, libellés, focus clavier et lecteur d'écran.
- [ ] Tous les montants sont en EUR fr-FR et les dates au format jj/mm/aaaa.
- [ ] Les textes sont en français et le ton reste sobre, sans gamification.
- [ ] Des tests Playwright couvrent l'installation ou le shell hors ligne, le thème et la navigation clavier ; une vérification manuelle au lecteur d'écran est documentée.
