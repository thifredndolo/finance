# 01: Walking skeleton + déploiement + harnais de test

**What to build:** Une application TanStack Start déployée sur Vercel qui affiche un shell mobile-first, vérifie sa connexion à Postgres Neon via une server function, et dispose du socle de tests (Vitest sur une vraie base de test, Playwright smoke) pour que toutes les tranches suivantes partent d'une base verte.

**Blocked by:** Aucun (peut démarrer immédiatement)

**Status:** ready-for-agent

- [ ] L'application TanStack Start démarre en local et affiche un shell mobile-first avec Tailwind CSS et shadcn/ui.
- [ ] Une server function de santé vérifie la connexion Postgres Neon et renvoie un statut lisible.
- [ ] Le déploiement Vercel en région `fra1` sert l'application et le health check avec les variables d'environnement documentées.
- [ ] Drizzle ORM et Drizzle Kit sont configurés ; une migration initiale s'applique sur la base de développement et sur la branche Postgres de test.
- [ ] Le dépôt Git local est initialisé, Biome est configuré, et les scripts lint, format, typecheck et test fonctionnent.
- [ ] Vitest exécute un test d'intégration qui passe par une server function et une vraie base Postgres de test.
- [ ] Playwright exécute un smoke test sur l'application locale ou déployée.
- [ ] Un runbook minimal documente les commandes, variables d'environnement, migrations, tests et déploiement.
