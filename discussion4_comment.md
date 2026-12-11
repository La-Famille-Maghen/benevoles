### ✅ Drop unused `export` keywords on component helpers (#1569)

* **Lien de l'issue :** https://github.com/pvollenweider/benevoles/issues/1569
* **Lien de la PR fusionnée :** https://github.com/pvollenweider/benevoles/pull/1637
* **Contributeur :** @maghen-rostant (Rostant MAGHEN NEGOU)
* **Résumé de la solution apportée :**
  * Suppression du mot-clé `export` sur 6 helpers de composants qui n'étaient importés nulle part (`PublicFooter.tsx`, `PosteHint.tsx`, `SiteBrandLink.tsx`, `admin/WorkloadPolicyFields.tsx`, `admin/shifts/RoleSettings.tsx`, `admin/shifts/PosteHint.tsx`, `workload/PersonalLimitsFields.tsx`) — passage en scope privé de module.
  * Centralisation des annonces de rôle dans un nouveau module `src/lib/role-announcements.ts` avec 3 fonctions pures (`accessAnnouncement`, `sectorAnnouncement`, `roleAnnouncement`), facilement testables et réutilisables.
  * Ajout de 14 tests Vitest couvrant ces 3 fonctions (cas nominal, cas vides, cas avec `place` en index 0-based, cas avec `dropped` multiple).
  * Mise à jour du `CHANGELOG.md` (section `[Unreleased]` > `### Modifié`, rubrique « Qualité du code »).
  * Toutes les corrections de la relecture du mainteneur appliquées (retrait des fichiers de suivi internes LFM du diff, correction du titre de PR en `refactor(components):`, en-têtes SPDX, JSDoc complété, style des guillemets doubles, indentations des `expect`, suppression de la mention d'échecs pré-existants dans le corps de la PR).
* **Tests et vérifications effectués :**
  * [x] Tests unitaires Vitest validés en local (14/14 passent)
  * [x] `tsc --noEmit` OK
  * [x] `eslint` sur les fichiers modifiés OK
  * [x] Relecture interne effectuée (2 tours de corrections avec le mainteneur)
  * [x] CI amont verte sur le commit final ; PR mergée (squash) sur `main` le 05/12/2026 par pvollenweider

---

### 🔍 Issue #1663 — Design: laisser l'organisateur choisir la fréquence de réponse aux questions

* **Lien :** https://github.com/pvollenweider/benevoles/issues/1663
* **Statut :** analysée — retours du mainteneur reçus ; l'option « par créneau » est proposée comme prochaine étape.
* **Résumé :** l'issue couvre le besoin B1 de LA FAMILLE MAGHEN (répondre une fois par créneau plutôt qu'une seule fois pour l'événement entier). Le mainteneur confirme que ce besoin est adressé par #1663 et suggère un essai sur un événement séparé avant généralisation.

### 🔍 Issue #1664 — Weekly planning: choisir ce que la page et le CSV incluent

* **Lien :** https://github.com/pvollenweider/benevoles/issues/1664
* **Statut :** analysée — retours du mainteneur reçus ; B2 n'est pas un bloqueur, B3 partiellement couvert par le contenu d'export configurable.
* **Résumé :** l'issue couvre le besoin B3 de LA FAMILLE MAGHEN (personnaliser le contenu de la page de planning et du CSV exporté).

---

### 📨 Gestion des invitations d'organisation (opérationnel, sans PR)

* **Contexte :** invitations en attente récupérées depuis un fichier CSV interne, comparées à celles encore en attente via l'API GitHub de l'organisation `La-Famille-Maghen`.
* **Action :** annulation et renvoi des 37 invitations en attente via l'API GitHub, pour garantir les bons droits d'équipe (`benevol-app` = write, `actifs-lfm` = read, `relecteurs-lfm` = read).
* **Confidentialité :** le fichier de suivi (noms/emails) est conservé en interne uniquement — aucune donnée personnelle sensible n'est publiée ici, conformément au rappel du fil.

---

### 🗓️ Prochaines étapes pour LA FAMILLE MAGHEN

* Respecter le quota de 3 PR ouvertes simultanément max ; une nouvelle PR part quand une précédente est mergée ou fermée.
* Demander l'assignation officielle par le mainteneur sur chaque issue avant d'écrire du code.
* Maintenir la CI verte avant chaque ouverture de PR, et procéder à une relecture interne DINIS avant envoi.
* Tenir à jour `TODO.md` et le fichier de suivi bugs/leçons apprises dans `docs/`.
