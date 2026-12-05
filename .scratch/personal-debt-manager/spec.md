# Spec: Gestionnaire personnel de finances et de dettes

Status: ready-for-agent

## Problem Statement

L'utilisateur gère seul ses finances personnelles et ses dettes. Il n'a pas de vue unique et fiable sur ses soldes, ses taux, ses échéances et ses paiements. Les dettes à échéance courte sont oubliées ou payées en retard, ce qui entraîne des frais, du stress et une impression de ne jamais s'en sortir. Les outils existants sont soit des agrégateurs bancaires trop larges, payants et intrusifs, soit des tableurs sans rappels ni simulation.

Il veut un outil personnel, privé et mono-utilisateur qui centralise ses dettes et ses flux récurrents, le rappelle au bon moment, et lui montre comment sortir de dette au plus vite — sans lui donner de conseil financier.

## Solution

Une PWA mobile-first, en français, construite avec TypeScript et TanStack Start, déployée gratuitement sur Vercel Hobby avec une base Postgres Neon en région UE. Elle permet de :

- suivre cinq familles de dettes (prêt amortissable, revolving/carte, BNPL, informel, autre) ;
- enregistrer les paiements, frais, remboursements et ajustements ;
- modéliser les intérêts au mois et projeter une date de sortie de dette ;
- comparer trois stratégies de remboursement : échéance la plus proche, avalanche, boule de neige ;
- suivre les revenus et charges récurrents ainsi qu'un budget extra de remboursement ;
- recevoir un digest email quotidien pour les échéances courtes et les retards ;
- importer et exporter ses données en CSV/JSON ;
- rester accessible sur téléphone et ordinateur, avec une authentification par passkey.

Le produit est un outil de suivi et de simulation, pas un conseiller financier. Il n'accède pas aux comptes bancaires, ne recommande pas de renégociation ou de regroupement, et ne fait pas de comptabilité complète.

## User Stories

### Authentification et onboarding

1. En tant qu'utilisateur unique, je veux créer mon compte avec une passkey, afin que personne d'autre ne puisse accéder à mes données financières.
2. En tant qu'utilisateur unique, je veux un magic link de secours par email, afin de retrouver l'accès si mon appareil à passkey est perdu.
3. En tant qu'utilisateur unique, je veux des codes de récupération, afin de retrouver l'accès si la passkey et l'email ne suffisent pas.
4. En tant qu'utilisateur unique, je veux que l'inscription se ferme après la création du premier compte, afin qu'aucun autre compte ne puisse être créé.
5. En tant qu'utilisateur unique, je veux une session de 30 jours révocable, afin de rester connecté sans affaiblir la sécurité.
6. En tant qu'utilisateur unique, je veux un onboarding en trois étapes, afin de commencer en moins de trois minutes.
7. En tant qu'utilisateur unique, je veux configurer mon email de digest, afin que les rappels arrivent à la bonne adresse.
8. En tant qu'utilisateur unique, je veux ajouter et supprimer mes passkeys, afin de gérer mes appareils de confiance.
9. En tant qu'utilisateur unique, je veux voir mes sessions actives et les révoquer, afin de couper un accès que je ne reconnais pas.
10. En tant qu'utilisateur unique, je veux recevoir un magic link quand je le demande, afin de me connecter sans passkey.
11. En tant qu'utilisateur unique, je veux exporter mes données avant de supprimer mon compte, afin de ne pas perdre mon historique.
12. En tant qu'utilisateur unique, je veux supprimer mon compte avec confirmation par passkey, afin qu'aucune suppression accidentelle ne soit possible.

### Tableau de bord

13. En tant qu'utilisateur unique, je veux voir le total de ma dette restante, afin de savoir où j'en suis.
14. En tant qu'utilisateur unique, je veux voir ma prochaine échéance, afin de ne pas manquer une date courte.
15. En tant qu'utilisateur unique, je veux voir ma date de sortie de dette projetée, afin de mesurer ma progression.
16. En tant qu'utilisateur unique, je veux voir le total de mes minimums mensuels, afin de construire mon budget.
17. En tant qu'utilisateur unique, je veux voir mon budget extra de remboursement, afin de savoir combien je peux accélérer.
18. En tant qu'utilisateur unique, je veux voir les dettes à venir et en retard triées par urgence, afin d'agir sur la bonne dette en premier.
19. En tant qu'utilisateur unique, je veux des badges d'urgence (en retard, critique ≤ 7 jours, courte ≤ 30 jours, proche ≤ 90 jours), afin de scanner la liste rapidement.
20. En tant qu'utilisateur unique, je veux voir la répartition de ma dette par type, afin de comprendre mon exposition.
21. En tant qu'utilisateur unique, je veux voir les intérêts projetés, afin de réaliser le coût de mes dettes.
22. En tant qu'utilisateur unique, je veux un ton calme et non culpabilisant, afin de ne pas éviter l'application.

### Dettes

23. En tant qu'utilisateur unique, je veux ajouter un prêt amortissable, afin de suivre un prêt personnel, auto ou immobilier.
24. En tant qu'utilisateur unique, je veux ajouter un crédit renouvelable ou une carte, afin de suivre son minimum et son taux.
25. En tant qu'utilisateur unique, je veux ajouter un BNPL, afin de suivre les échéances restantes.
26. En tant qu'utilisateur unique, je veux ajouter une dette informelle, afin de suivre l'argent dû à un proche.
27. En tant qu'utilisateur unique, je veux ajouter une autre dette (impôts, amende, découvert), afin que rien ne soit oublié.
28. En tant qu'utilisateur unique, je veux renseigner solde, APR, minimum, jour d'échéance et dates, afin que la projection soit juste.
29. En tant qu'utilisateur unique, je veux modifier une dette, afin de corriger un taux ou une échéance.
30. En tant qu'utilisateur unique, je veux archiver une dette, afin de la retirer de la liste active sans perdre son historique.
31. En tant qu'utilisateur unique, je veux une fiche détaillée par dette, afin de voir solde, taux, minimum, prochaine échéance, projection et historique.
32. En tant qu'utilisateur unique, je veux voir le tableau de remboursement projeté depuis le solde actuel, afin de savoir quand la dette se termine.
33. En tant qu'utilisateur unique, je veux une alerte si le minimum ne couvre pas les intérêts, afin de savoir que la dette ne s'amortit pas.
34. En tant qu'utilisateur unique, je veux voir le principal initial et le pourcentage remboursé, afin de mesurer le chemin parcouru.
35. En tant qu'utilisateur unique, je veux voir les échéances restantes d'un BNPL, afin de savoir combien il en reste.
36. En tant qu'utilisateur unique, je veux rechercher et filtrer mes dettes (actives, archivées, type, urgence), afin de retrouver une dette rapidement.

### Paiements et écritures

37. En tant qu'utilisateur unique, je veux enregistrer un paiement en moins de 30 secondes, afin que ce ne soit pas une corvée.
38. En tant qu'utilisateur unique, je veux que le montant soit prérempli avec le minimum, afin que le cas courant soit en un geste.
39. En tant qu'utilisateur unique, je veux pouvoir changer le montant et la date, afin d'enregistrer un paiement extra ou tardif.
40. En tant qu'utilisateur unique, je veux que le paiement soit automatiquement réparti entre principal et intérêts pour un prêt amortissable, afin que le solde reste juste.
41. En tant qu'utilisateur unique, je veux pouvoir corriger cette répartition, afin de coller à un relevé réel.
42. En tant qu'utilisateur unique, je veux enregistrer des frais, afin que les pénalités soient incluses dans le solde.
43. En tant qu'utilisateur unique, je veux enregistrer un remboursement comme un paiement négatif, afin de gérer un trop-perçu ou une annulation.
44. En tant qu'utilisateur unique, je veux voir le solde après chaque écriture, afin de pouvoir auditer l'historique.
45. En tant qu'utilisateur unique, je veux que les écritures soient immuables et corrigées par une écriture inverse, afin que l'historique soit fiable.
46. En tant qu'utilisateur unique, je veux qu'un paiement partiel maintienne le rappel pour le reliquat, afin de ne pas oublier la suite.
47. En tant qu'utilisateur unique, je veux que les rappels s'arrêtent quand le solde est à zéro, afin de ne pas être spammé.
48. En tant qu'utilisateur unique, je veux voir l'historique complet des paiements et frais d'une dette, afin de comprendre son évolution.

### Revenus et charges récurrents

49. En tant qu'utilisateur unique, je veux ajouter un revenu récurrent avec fréquence et prochaine date, afin de calculer mon budget disponible.
50. En tant qu'utilisateur unique, je veux ajouter une charge récurrente avec une catégorie fixe, afin de voir ce qu'il me reste.
51. En tant qu'utilisateur unique, je veux modifier et archiver une récurrence, afin que mon budget reste à jour.
52. En tant qu'utilisateur unique, je veux que l'application calcule mon reste à vivre (revenus − charges − minimums de dettes), afin de savoir ce que je peux allouer.
53. En tant qu'utilisateur unique, je veux fixer un budget extra mensuel de remboursement, afin que la simulation reflète ma capacité réelle.
54. En tant qu'utilisateur unique, je veux choisir une fréquence (mensuelle, hebdomadaire, bimensuelle, trimestrielle, annuelle), afin de modéliser mes récurrences correctement.
55. En tant qu'utilisateur unique, je veux voir le détail du budget mensuel (revenus, charges, minimums, extra), afin de vérifier mes calculs.

### Simulation

56. En tant qu'utilisateur unique, je veux comparer les stratégies échéance la plus proche, avalanche et boule de neige, afin de choisir en connaissance de cause.
57. En tant qu'utilisateur unique, je veux voir la date de sortie de dette et le total des intérêts pour chaque stratégie, afin de comprendre le compromis.
58. En tant qu'utilisateur unique, je veux ajuster le budget extra avec un champ ou un curseur, afin de voir l'impact immédiatement.
59. En tant qu'utilisateur unique, je veux un graphique de l'évolution des soldes, afin de visualiser la progression.
60. En tant qu'utilisateur unique, je veux que la stratégie par défaut soit l'échéance la plus proche puis le taux le plus élevé, afin que cela corresponde à ma priorité.
61. En tant qu'utilisateur unique, je veux être averti quand une dette ne se rembourse jamais, afin de pouvoir ajuster.
62. En tant qu'utilisateur unique, je veux changer ma stratégie par défaut dans les réglages, afin de ne pas la resélectionner à chaque fois.
63. En tant qu'utilisateur unique, je veux une comparaison côte à côte des trois stratégies, afin de voir la meilleure option pour moi.
64. En tant qu'utilisateur unique, je veux simuler sans modifier mes données, afin d'explorer sans risque.

### Rappels

65. En tant qu'utilisateur unique, je veux un digest email quotidien à 8 h Europe/Paris, afin de recevoir un seul rappel groupé.
66. En tant qu'utilisateur unique, je veux des rappels à J-7, J-3, J-1 et le jour J, afin de couvrir les échéances courtes.
67. En tant qu'utilisateur unique, je veux des rappels tous les 3 jours après l'échéance, afin de ne pas oublier un retard.
68. En tant qu'utilisateur unique, je veux que le digest regroupe les dettes, afin de pouvoir agir en un seul endroit.
69. En tant qu'utilisateur unique, je veux mettre une dette en snooze 24 h, afin de la silencer quand je m'en occupe.
70. En tant qu'utilisateur unique, je veux un contenu minimal (libellé, montant, échéance, lien), afin d'agir immédiatement.
71. En tant qu'utilisateur unique, je veux qu'aucun détail bancaire n'apparaisse dans les emails, afin de limiter l'exposition.
72. En tant qu'utilisateur unique, je veux activer ou désactiver les rappels, afin de faire une pause si besoin.
73. En tant qu'utilisateur unique, je veux que les échecs d'envoi soient journalisés et réessayés, afin qu'une panne passagère ne perde pas un rappel.
74. En tant qu'utilisateur unique, je veux une bannière d'urgence dans l'app, afin de ne pas dépendre uniquement de l'email.
75. En tant qu'utilisateur unique, je veux que les rappels ne soient jamais envoyés deux fois pour le même jalon, afin d'éviter le bruit.
76. En tant qu'utilisateur unique, je veux voir l'historique des rappels envoyés, afin de vérifier ce qui est parti.

### Import/export et restauration

77. En tant qu'utilisateur unique, je veux un template CSV pour les dettes, afin d'importer plusieurs dettes d'un coup.
78. En tant qu'utilisateur unique, je veux un template CSV pour les paiements, afin d'importer mon historique.
79. En tant qu'utilisateur unique, je veux un template CSV pour les revenus et charges, afin d'importer mes récurrences.
80. En tant qu'utilisateur unique, je veux un aperçu et une validation avant import, afin de ne pas corrompre mes données.
81. En tant qu'utilisateur unique, je veux un import tout ou rien, afin qu'une ligne invalide ne laisse pas un état partiel.
82. En tant qu'utilisateur unique, je veux un avertissement de doublons, afin d'éviter les doubles saisies.
83. En tant qu'utilisateur unique, je veux exporter en JSON et en CSV, afin de posséder mes données.
84. En tant qu'utilisateur unique, je veux restaurer un export JSON avec confirmation, afin de récupérer après une erreur.
85. En tant qu'utilisateur unique, je veux une version de schéma dans l'export, afin que les restaurations restent compatibles.
86. En tant qu'utilisateur unique, je veux des erreurs d'import détaillées ligne par ligne, afin de corriger mon fichier.

### Réglages, PWA et sécurité

87. En tant qu'utilisateur unique, je veux un thème clair, sombre ou système, afin que l'application s'adapte à mon appareil.
88. En tant qu'utilisateur unique, je veux installer l'application comme PWA, afin qu'elle se comporte comme une app native.
89. En tant qu'utilisateur unique, je veux un shell hors ligne et les dernières données en cache, afin de consulter mes dettes sans réseau.
90. En tant qu'utilisateur unique, je veux que les écritures nécessitent le réseau, afin de ne pas créer de conflits de synchronisation.
91. En tant qu'utilisateur unique, je veux une accessibilité AA (contraste, cibles 44 px, libellés), afin que l'application reste utilisable.
92. En tant qu'utilisateur unique, je veux les formats français (EUR, jj/mm/aaaa), afin que les montants et dates me soient familiers.
93. En tant qu'utilisateur unique, je veux aucun analytics ni traceur tiers, afin que mes données restent privées.
94. En tant qu'utilisateur unique, je veux des en-têtes de sécurité et une limitation de débit sur l'auth, afin que l'application soit durcie.
95. En tant qu'utilisateur unique, je veux des logs sans montants ni emails, afin que les données sensibles ne fuient pas.
96. En tant qu'utilisateur unique, je veux que la suppression de compte supprime toutes mes données en cascade, afin de ne rien laisser derrière.
97. En tant qu'utilisateur unique, je veux retrouver mes données sur téléphone et ordinateur via le serveur, afin de rester synchronisé sans configuration.

## Implementation Decisions

### Stack et architecture

- TypeScript strict, TanStack Start (React, routage par fichiers, server functions), Vite + Nitro, déployé sur Vercel Hobby.
- Postgres Neon en région UE (Francfort), accès via Drizzle ORM et migrations Drizzle Kit.
- Better Auth pour les passkeys, magic links et sessions, avec l'adaptateur Drizzle.
- Validation Zod à toutes les frontières serveur ; TanStack Query pour l'état serveur ; TanStack Form pour les formulaires.
- Tailwind CSS + shadcn/ui, icônes lucide, Recharts pour les graphiques, date-fns pour les dates, React Email pour les emails.
- pnpm, Biome (lint/format), Vitest, Playwright.
- Aucun accès direct à la base depuis le client : tout passe par des server functions. Les mutations financières utilisent des transactions Postgres.
- Montants stockés en centimes entiers. APR stocké en points de base (basis points). IDs UUIDv7 générés côté application. Dates d'échéance en `date`, événements en `timestamptz`, affichage et calculs en `Europe/Paris`.
- Le fuseau, la locale (`fr-FR`) et la devise (`EUR`) sont fixés pour la v1.

### Vocabulaire du domaine

- **Dette** : obligation de remboursement suivie par l'application, avec un solde courant, un APR, un minimum et une échéance.
- **Solde courant** : montant restant dû aujourd'hui, source de vérité pour la projection.
- **Écriture** : paiement, frais, remboursement ou ajustement qui modifie le solde. Immuable.
- **Minimum** : montant minimal à payer à l'échéance (fixe ou pourcentage du solde avec plancher).
- **Budget extra** : montant mensuel supplémentaire affecté au remboursement après les minimums.
- **Stratégie** : règle d'allocation du budget extra (échéance la plus proche, avalanche, boule de neige).
- **Digest** : email quotidien groupé listant les dettes à échéance courte ou en retard.
- **Jalon** : moment de rappel relatif à l'échéance (J-7, J-3, J-1, J, puis retard).
- **Reste à vivre** : revenus récurrents − charges récurrentes − minimums de dettes.

### Modèle de données

Tables principales :

- **debts** : identifiant, propriétaire, nom, type (`amortizable`, `revolving`, `bnpl`, `informal`, `other`), prêteur optionnel, principal initial en centimes, solde courant en centimes, APR en points de base, mode de minimum (`fixed` ou `percent`), minimum fixe, pourcentage minimum, plancher minimum, paiement mensuel fixe pour l'amortissable, nombre d'échéances totales et restantes pour le BNPL, jour d'échéance (1–31), première date d'échéance, date de début, date de fin optionnelle, statut (`active` ou `archived`), notes, horodatages.
- **debt_entries** : identifiant, dette, type (`payment`, `fee`, `refund`, `adjustment`), date de l'écriture, montant en centimes, part principal, part intérêts, part frais, solde après écriture, note, horodatage. Les entrées sont immuables ; une correction se fait par une entrée inverse.
- **recurring_items** : identifiant, propriétaire, libellé, type (`income` ou `expense`), catégorie fixe (`housing`, `transport`, `food`, `health`, `insurance`, `subscriptions`, `other`), montant en centimes, fréquence (`monthly`, `weekly`, `biweekly`, `quarterly`, `annual`), prochaine date, date de fin optionnelle, actif, notes, horodatages.
- **settings** : une ligne par utilisateur, avec email de digest, heure de digest (08:00), fuseau, stratégie par défaut, budget extra mensuel, locale, devise, rappels activés, onboarding terminé, horodatages.
- **reminder_deliveries** : identifiant, dette, date d'échéance, jalon (`j7`, `j3`, `j1`, `j`, `overdue`), date du digest, date d'envoi, avec une contrainte d'unicité sur (dette, date d'échéance, jalon).
- **digest_runs** : identifiant, date du digest unique, début, fin, statut (`sent`, `skipped`, `failed`), erreur, destinataire.
- Les tables d'authentification (utilisateurs, sessions, comptes, codes de vérification, passkeys) sont gérées par Better Auth.

Index : dettes par propriétaire, statut et date d'échéance ; écritures par dette et date ; récurrences par propriétaire, actif et prochaine date ; unicité des livraisons de rappel et des digests.

Archivage plutôt que suppression pour les dettes et les récurrences. La suppression de compte supprime toutes les données en cascade. Les écritures ne sont jamais modifiées ni supprimées.

### Règles de calcul

- L'APR est un taux annuel effectif (TAEG ou taux débiteur). Le taux mensuel effectif est `(1 + APR)^(1/12) − 1`. Les calculs internes évitent les flottants pour les montants ; les intérêts sont arrondis au centime le plus proche (half-up) à chaque mois.
- **Prêt amortissable** : paiement mensuel fixe. Chaque mois, intérêts = arrondi(solde × taux mensuel), principal = paiement − intérêts. Si le principal est négatif, la dette est en amortissement négatif et une alerte est affichée. Le solde est plafonné à zéro ; le dernier paiement est ajusté.
- **Revolving/carte** : minimum = maximum(plancher, arrondi(solde × pourcentage minimum)). Les intérêts s'accumulent au mois ; le paiement solde d'abord les intérêts, puis le principal. Si le minimum est inférieur aux intérêts, une alerte est affichée.
- **BNPL** : échéances fixes, 0 % sauf APR renseigné ; pas de composition ; le nombre d'échéances restantes diminue à chaque paiement.
- **Dette informelle** : 0 %, pas d'intérêts, échéance libre.
- **Autre** : APR optionnel ; sans APR, 0 %.
- **Frais** : enregistrés comme écritures, augmentent le solde et ne portent pas intérêt.
- **Remboursements** : enregistrés comme paiements négatifs, diminuent le solde.
- **Allocation du budget extra** : après tous les minimums, le budget extra est alloué à la dette prioritaire selon la stratégie. Le principal est payé après les intérêts courus. Si le budget dépasse le solde d'une dette, le reliquat passe à la suivante.
- **Stratégies** : échéance la plus proche (départage : APR le plus élevé) ; avalanche (APR le plus élevé, départage : échéance la plus proche) ; boule de neige (plus petit solde, départage : APR le plus élevé).
- **Projection** : simulation mois par mois depuis la date courante, avec les minimums et le budget extra. Elle s'arrête quand toutes les dettes actives sont à zéro. Elle produit la date de sortie, le total des intérêts et le détail par dette.
- **Dette non amortissable** : si le minimum ne couvre pas les intérêts et qu'aucun budget extra ne compense, l'application affiche le montant extra nécessaire pour commencer à amortir.
- **Dates** : le jour d'échéance est ramené au dernier jour du mois si le mois est plus court. « Aujourd'hui » est calculé en `Europe/Paris`. Les intérêts sont accumulés une fois par mois, alignés sur le jour d'échéance de la dette.
- **Arrondis** : half-up au centime ; pas de stockage de flottants.

### Rappels et emails

- Un digest par jour maximum, à 08:00 `Europe/Paris`, envoyé par Vercel Schedules (fuseau IANA, jitter de 15 minutes). En secours, deux Cron Jobs quotidiens à 06:00 et 07:00 UTC avec idempotence.
- Jalons : J-7, J-3, J-1, J, puis tous les 3 jours de retard (J+3, J+6, …) tant que le solde n'est pas nul.
- Une dette créée après un jalon reçoit le prochain jalon applicable ; si elle est due aujourd'hui, le jalon J ; si elle est en retard, le jalon retard.
- Un paiement partiel maintient les rappels pour le reliquat. Un solde à zéro arrête les rappels.
- Snooze de 24 heures par dette ; les dettes snoozées sont exclues des digests jusqu'à expiration.
- Les week-ends sont inclus ; pas de calendrier de jours fériés.
- Contenu email : destinataire, nombre de dettes, montant total à payer, libellé, montant, échéance, badge d'urgence et lien vers l'application. Aucun détail bancaire.
- Si un envoi Brevo échoue, l'erreur est journalisée et le digest est réessayé au prochain run. Une bannière in-app apparaît après deux échecs consécutifs.
- Idempotence : `digest_runs` est unique par date ; `reminder_deliveries` est unique par (dette, date d'échéance, jalon). Un changement de date d'échéance crée de nouvelles clés.
- Les magic links sont envoyés séparément, à la demande.
- L'email de digest peut être changé dans les réglages ; l'heure reste fixée à 08:00 en v1. Les rappels peuvent être désactivés.

### Import/export et restauration

- Trois templates CSV : dettes, paiements, revenus/charges.
- Format : UTF-8, ligne d'en-tête, dates ISO `YYYY-MM-DD`, montants en euros avec deux décimales (accepter `.` et `,`), délimiteur `,` ou `;` auto-détecté.
- Dettes : nom, type, prêteur, principal initial, solde courant, APR, mode de minimum, minimum fixe, pourcentage minimum, plancher, paiement fixe, échéances totales, échéances restantes, jour d'échéance, première échéance, début, fin, notes.
- Paiements : nom de la dette (correspondance exacte et unique), date, montant, principal, intérêts, frais, note. L'export inclut aussi l'identifiant de la dette.
- Récurrences : libellé, type, catégorie, montant, fréquence, prochaine date, date de fin, actif, notes.
- Aperçu, validation ligne par ligne et import transactionnel : aucune ligne n'est importée si une ligne est invalide.
- Avertissement de doublon (même libellé, date et montant) mais import autorisé après confirmation.
- Export JSON complet et versionné (schéma, horodatage, tables) + export CSV par table.
- Restauration JSON : remplacement total avec confirmation, validation de la version de schéma et transaction. Import CSV : saisie/import, pas de remplacement total.
- Pas de mapping de relevés bancaires en v1.

### Authentification et sécurité

- Better Auth avec passkey principale, magic link de secours et 10 codes de récupération.
- Le premier lancement crée le seul utilisateur ; l'inscription est fermée ensuite. Pas d'inscription publique.
- Session de 30 jours, cookie HttpOnly, Secure, SameSite=Lax, révocable. Toutes les sessions sont listées dans les réglages.
- Rate limiting sur l'authentification et l'envoi de magic links. Protection CSRF.
- En-têtes de sécurité : CSP, HSTS, X-Frame-Options, Referrer-Policy, Permissions-Policy.
- Secrets uniquement dans les variables d'environnement Vercel ; aucun secret dans le bundle client. Accès base uniquement côté serveur.
- Suppression de compte avec confirmation par passkey, export préalable possible, suppression en cascade.
- Pas d'analytics, pas de Sentry, pas de traceur tiers. Les logs serveur ne contiennent ni montants ni emails.
- Brevo Free est utilisé pour les emails transactionnels. L'adresse expéditrice est vérifiée ; avec un Gmail, Brevo réécrit le From en `@brevosend.com`. Un domaine authentifié pourra améliorer la délivrabilité plus tard.
- Résidence des données : Neon `aws-eu-central-1` (Francfort), fonctions Vercel `fra1`, Blob `fra1`, Brevo UE. Les métadonnées de la plateforme Vercel ne sont pas garanties en UE, mais les données de l'application le sont.

### UI et PWA

- Mobile-first. Navigation basse à quatre onglets : Tableau de bord, Dettes, Simuler, Réglages, avec un bouton central « Payer ».
- Thème clair/sombre/système, par défaut système, avec un choix dans les réglages.
- Onboarding en trois étapes : passkey, première dette, revenus/charges + budget extra. Objectif : moins de trois minutes.
- Écrans : tableau de bord, liste des dettes, fiche dette, paiement rapide, simulation, réglages, import/export, authentification.
- Tableau de bord : dette totale, prochaine échéance, date de sortie, minimum mensuel, budget extra, liste d'urgence, répartition par type, intérêts projetés.
- Liste des dettes : badges d'urgence, recherche, filtres (actives/archivées, type, urgence), tri par échéance, APR ou solde.
- Fiche dette : champs, projection, historique, édition, archivage, paiement.
- Paiement rapide : sélection de dette, montant prérempli au minimum, date du jour, note, confirmation avec nouveau solde et prochaine échéance.
- Simulation : onglets des trois stratégies, champ/curseur de budget extra, graphique, date de sortie, intérêts totaux, comparaison côte à côte.
- Réglages : email de digest, rappels on/off, stratégie par défaut, budget extra, thème, gestion des passkeys et sessions, export/import, suppression de compte.
- Accessibilité AA : contraste, cibles de 44 px, libellés, navigation clavier, lecteur d'écran.
- Copie en français, formats `Intl.NumberFormat` fr-FR et EUR, dates jj/mm/aaaa.
- PWA : manifest, icônes, service worker, prompt d'installation après le premier paiement, shell hors ligne et dernières données en cache. Les écritures nécessitent le réseau ; bandeau hors ligne.
- Pas de gamification ; ton sobre et non culpabilisant.

### Déploiement et opérations

- Vercel Hobby, région de fonctions `fra1` ; Neon Free région `aws-eu-central-1` ; Vercel Blob région `fra1` ; Brevo Free.
- TanStack Start déployé via Nitro/Vite. Déploiement par Vercel CLI ou intégration Git.
- Variables d'environnement : `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `BREVO_API_KEY`, `BLOB_READ_WRITE_TOKEN`, `CRON_SECRET`.
- Migrations Drizzle exécutées manuellement ou en CI avant déploiement, jamais dans le build.
- Schedules : digest à 08:00 `Europe/Paris` ; export JSON de sauvegarde à 02:00 `Europe/Paris`.
- Sauvegardes : export JSON quotidien vers Vercel Blob `fra1` avec rétention de 30 jours ; PITR Neon de 6 heures ; snapshot manuel avant chaque migration ; test de restauration trimestriel documenté.
- Logs : Vercel, Brevo et Neon. Pas de Sentry. Les logs sont expurgés des données sensibles.
- Git local initialisé ; déploiement via Vercel CLI. Une connexion GitHub pourra être ajoutée plus tard.

### Contraintes du gratuit

- Vercel Hobby : usage personnel non commercial, 1 M invocations/mois, 4 CPU-h/mois, 100 Go de bande passante, une seule région de fonctions.
- Neon Free : 1 Go de stockage, 100 CU-heures/mois, scale-to-zero après 5 minutes, PITR 6 heures, un snapshot manuel.
- Brevo Free : 300 emails/jour, IP partagée, pas de domaine requis pour démarrer.
- Vercel Blob : 1 Go, 2 000 opérations avancées/mois, 10 Go de transfert.
- En cas de dépassement, l'application peut être suspendue jusqu'au mois suivant. Ce risque est accepté pour un usage solo.

## Testing Decisions

- Un bon test vérifie le comportement externe, pas l'implémentation : soldes, dates, montants, erreurs, emails générés, réponses des server functions. Pas de mocks de Drizzle, pas de tests de détails SQL, pas de tests de composants isolés, pas de snapshots fragiles.
- **Seam principal : server functions.** Tests d'intégration Vitest qui appellent les server functions avec une vraie base Postgres de test (branche Neon dédiée), une horloge fixe injectée et un `EmailSender` factice. Ce seam couvre les dettes, écritures, récurrences, réglages, calculs, simulation, import/export CSV, digest et guards d'authentification.
- **Seam haut : Playwright E2E.** Parcours navigateur critique : onboarding, ajout d'une dette, paiement rapide, simulation, réglages. Authentification par magic link avec une boîte email de test. La passkey est vérifiée manuellement dans un premier temps, ou via un virtual authenticator plus tard.
- Aucun seam de test supplémentaire : la logique pure de calcul est exercée à travers le seam server functions avec des cas table-driven.
- Cas couverts : intérêts mensuels et arrondis, amortissement, minimum revolving, BNPL, dette informelle, paiements partiels, frais, remboursements, amortissement négatif, allocation du budget extra, comparaison des trois stratégies, date de sortie, jour d'échéance ramené en fin de mois, DST, sélection des jalons, snooze, idempotence des digests, changement de date d'échéance, validation CSV, import tout ou rien, doublons, restauration JSON, refus d'accès sans session, expiration de session, suppression en cascade, échec d'envoi email et retry.
- Tests E2E : onboarding, ajout d'une dette amortissable, enregistrement d'un paiement, simulation avec budget extra, réglages de rappels, import CSV valide et invalide.
- Données de test : fixtures déterministes avec dates fixes, montants en EUR et résultats attendus explicites. Pas de données aléatoires non maîtrisées.
- Antériorité : aucune, le repo est greenfield ; cette suite établit le modèle.

## Out of Scope

- Agrégation bancaire DSP2 et import automatique de transactions.
- Multi-utilisateur, foyer partagé, rôles et invitations.
- Conseil financier, recommandations de renégociation ou de regroupement de crédits.
- Comptabilité complète : comptes, transactions, catégorisation de chaque dépense, rapprochement bancaire.
- Patrimoine net, investissements, objectifs d'épargne.
- Multi-devise ; EUR uniquement.
- Application native ; notifications push en v1.
- Écritures hors ligne et synchronisation bidirectionnelle.
- Historique des taux variables ; un seul APR courant par dette.
- Fonctionnalités immobilières spécifiques (assurance emprunteur, taux variable, escrow).
- Modélisation des frais de remboursement anticipé (possibles via une écriture de frais).
- Calculs fiscaux.
- Mapping de relevés bancaires CSV.
- Analytics, Sentry et traceurs tiers.
- Canaux email/SMS/WhatsApp autres que l'email ; un seul digest quotidien à 08:00.
- Calendrier de jours fériés.
- Domaine personnalisé pour les emails (amélioration ultérieure).
- Import d'historique d'intérêts antérieur au solde courant.

## Further Notes

- Le produit est un outil de suivi et de simulation, pas un conseil financier. Cette mention doit apparaître dans l'application et dans les réglages.
- L'usage est personnel et non commercial. Si l'application est partagée ou monétisée, l'hébergement gratuit Vercel Hobby ne conviendra plus.
- Les limites gratuites sont acceptées : Neon 1 Go/100 CU-heures, Brevo 300 emails/jour, Vercel Blob 1 Go. Une suspension temporaire en cas de dépassement est possible.
- La résidence des données est en UE pour la base, les fonctions, le stockage et l'email. Les métadonnées de la plateforme Vercel ne sont pas garanties en UE.
- La langue de l'interface est le français ; les formats sont `fr-FR`, EUR, `Europe/Paris`.
- Aucun code n'a encore été écrit. Cette spec est la source de vérité.
- Prochaine étape : découpage en tickets avec `/to-tickets`, puis implémentation avec `/implement-spec`.
