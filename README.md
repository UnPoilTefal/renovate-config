# renovate-config

Preset [Renovate](https://docs.renovatebot.com/config-presets/) partagé des repos UnPoilTefal (GitHub) et webdropzone (GitLab). Objectif : un comportement Renovate identique quelle que soit la plateforme — l'uniformisation passe par la config, pas par l'infra.

## Usage

Dans le `renovate.json` de chaque repo :

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>UnPoilTefal/renovate-config"]
}
```

Fonctionne depuis GitHub (app Mend hébergée) **et** depuis GitLab (Renovate CE / renovate-runner) : les presets `github>` sont récupérables des deux côtés (repo public). Le preset est lu sur `main` à chaque scan — un merge ici s'applique partout au scan suivant.

## Ce que le preset impose

| Réglage | Valeur | Pourquoi |
|---------|--------|----------|
| Base | `config:recommended` | défauts Renovate raisonnables ; groupement des seuls monorepos connus — sinon 1 MR par dépendance (blame précis, revert facile) |
| Commits | gitmoji `:arrow_up:` (`:pushpin:` pour pins/digests), semantic commits désactivés | convention gitmoji de tous les repos |
| Go | mises à jour non majeures des modules regroupées en une PR, `gomodTidy` | elles modifient toutes `go.sum` : en PR séparées, chaque merge met les autres en conflit (voir plus bas) |
| Majors | `dependencyDashboardApproval` | MR créée uniquement quand on coche la case dans le Dependency Dashboard — zéro bruit non sollicité |
| Stabilité | `minimumReleaseAge: 3 days`, `minimumReleaseAgeBehaviour: timestamp-optional` | évite les releases cassées/retirées à chaud (les fixes de sécurité contournent le délai) ; une release sans date de publication (fréquent sur GHCR) est tenue pour stable au lieu d'être bloquée indéfiniment |
| Automerge | aucun | tout passe en revue — sur les repos GitOps un merge = déploiement (ArgoCD selfHeal). Les dépôts qui ne déploient rien peuvent adopter le preset optionnel `automerge-niveau-a` (voir plus bas) |
| Vulnérabilités | `:enableVulnerabilityAlerts`, label `security` | MR immédiate dès qu'une alerte Dependabot est détectée — Renovate bypasse alors lui-même `minimumReleaseAge` et `dependencyDashboardApproval` en interne (comportement documenté de Renovate, pas une règle qu'on écrit ici). Gratuit, aucune licence Mend requise — juste la permission GitHub App à jour (couverte si l'installation est en mode « All repositories »). |
| Créneau | `schedule: ["* 0-6 * * 1"]` (lundi avant 7 h, Europe/Paris) | les nouvelles PR arrivent en une fois, pour une routine de traitement hebdomadaire plutôt qu'au fil de l'eau (voir plus bas) |
| Rebase | `rebaseWhen: auto` | une PR n'est tenue à jour avec la branche par défaut (`behind-base-branch`) que si elle est en automerge ou si la plateforme exige des branches à jour ; sinon Renovate ne la rebase qu'en cas de conflit (`conflicted`), ce qui évite de rejouer sa CI à chaque fusion (voir plus bas) |
| Limites | 6 MRs concurrentes, débit horaire désactivé | un seul gouverneur : le nombre de MRs ouvertes borne déjà les pipelines en vol |
| Divers | dependency dashboard (issue épinglée), timezone Europe/Paris, label `renovate` | visibilité et cohérence |

`prConcurrentLimit` porté de 3 à 6 le 2026-08-09 : sur `ansible/homedropzone`, trois MRs restées ouvertes depuis fin juillet saturaient le plafond, et les cinq mises à jour suivantes sont restées en « Rate-Limited » pendant neuf jours. À 3, le moindre retard de merge suffit à bloquer un repo entier — d'autant que le rebase automatique (`rebaseWhen: behind-base-branch` à cette date) ne rattrapait rien quand Renovate avait classé les MRs en « Edited (Blocked) ».

`prHourlyLimit` désactivé (`0`) dans la foulée, le même jour. Les deux limites ne font pas le même travail et leur interaction rend tout diagnostic pénible : `prConcurrentLimit` borne les MRs **ouvertes**, `prHourlyLimit` borne les MRs **créées par heure**. Une fois le deadlock levé, le run suivant n'a créé que 2 MRs sur 5 — non plus à cause du plafond, mais du débit. On garde un seul gouverneur : le nombre de MRs ouvertes borne déjà les pipelines en vol sur le runner mono-job du NAS. Le justificatif d'origine (lisser la charge CI) datait de l'époque où Renovate scannait depuis la CI, avant Renovate CE.

Décisions revues le 2026-07-18 : `group:allNonMajor` retiré (tout-ou-rien au merge, changelogs mélangés — et l'argument runner est tombé depuis que Renovate CE sort les scans de la CI).

Exception pour Go, le 2026-10-04 : les mises à jour non majeures des modules `gomod` sont regroupées. Sur `night-shift`, onze PR en une journée se sont mises en conflit l'une après l'autre sur `go.sum` : chaque merge en rendait d'autres non mergeables, et il fallait attendre le rebase de Renovate puis un nouveau tour de CI, ou les regrouper à la main. Les deux inconvénients relevés le 2026-07-18 valent toujours, mais restent limités aux modules Go. Les alertes de sécurité restent en PR séparées, et les majeures sur approbation.

Créneau hebdomadaire ajouté le 2026-12-21 : au fil de l'eau, le stock était monté à 45 PR, dont la plus ancienne datait d'avril. Renovate ne crée plus de branche que le lundi entre 0 h et 7 h. Trois choses restent hors créneau, toutes par défaut Renovate et sans réglage ici :

- les alertes de sécurité : la valeur par défaut de `vulnerabilityAlerts` contient `schedule: []`, et ses règles sont ajoutées après toutes les autres avec `force`. La doc précise que Renovate ignore toujours `schedule` pour ces alertes ;
- la mise à jour des PR déjà ouvertes : `updateNotScheduled` vaut `true` par défaut, donc `rebaseWhen: auto` s'applique aussi pendant la semaine. Pour les fusions en série, une PR sans conflit se fusionne sans attendre de rebase, sauf si la plateforme exige une branche à jour ; une PR en conflit, ou tenue à jour (`behind-base-branch`), est rebasée à un scan suivant ;
- les cases cochées dans le Dependency Dashboard (majors) : la PR est créée au scan suivant, quel que soit le créneau. Le tableau de bord lui-même est mis à jour à chaque scan.

Le créneau suppose qu'un scan a lieu dans la fenêtre : la fréquence de l'app Mend hébergée n'est pas garantie (sept heures devraient couvrir au moins un passage, à vérifier le premier lundi), et côté GitLab, le cron de Renovate CE doit tomber dans la plage.

## Rebase : `auto`, et sa contrepartie

Passage de `behind-base-branch` à `auto` le 2026-12-30 : chaque fusion sur la branche par défaut faisait rebaser toutes les PR Renovate ouvertes et rejouait leur CI, pour la même mise à jour. D'après la [documentation de `rebaseWhen`](https://docs.renovatebot.com/configuration-options/#rebasewhen), `auto` choisit pour chaque PR :

- `behind-base-branch` si elle est en automerge (preset `automerge-niveau-a` ou règle locale) ou si le dépôt exige des branches à jour. Côté GitLab, Renovate considère que c'est le cas dès que la méthode de fusion n'est pas `merge`, donc en fast-forward ;
- `conflicted` sinon, et toujours quand la branche par défaut a une merge queue (ou des merge trains).

**Contrepartie** : une PR en `conflicted` peut être fusionnée sans avoir été testée avec le dernier état de la branche par défaut. Chaque dépôt consommateur doit donc garder une CI au push sur cette branche ; elle voit le problème, mais après la fusion. Un dépôt sans cette CI n'a pas ce filet. Pour tester une PR sensible avant de la fusionner, demander son rebase (case à cocher dans la PR, ou label `rebase`).

## Preset optionnel `automerge-niveau-a`

Le niveau A, c'est tout ce qui ne déploie rien : actions CI, dépendances de développement, libs et outils publiés seulement sur un tag. Ces PR finissent toujours fusionnées au vert sans autre vérification. Un dépôt l'adopte en ajoutant le preset **après** le preset de base :

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>UnPoilTefal/renovate-config",
    "github>UnPoilTefal/renovate-config:automerge-niveau-a"
  ]
}
```

| Réglage | Valeur | Pourquoi |
|---------|--------|----------|
| Automerge | `minor`, `patch`, `pin`, `pinDigest`, `digest` | les majors restent sur approbation dans le Dependency Dashboard (`default.json`) et ne sont jamais fusionnées seules |
| `platformAutomerge` | `false` | c'est Renovate qui fusionne, et seulement quand tous les statuts du commit sont verts, même si le dépôt n'a aucun check requis. Avec la fusion automatique de GitHub, une PR sans check requis serait fusionnée sur-le-champ |
| `ignoreTests` | `false` (défaut, non surchargé) | aucun statut, aucune fusion : un dépôt sans CI n'a rien à faire de ce preset |

Le preset n'étend pas `default.json` : il ne porte que l'automerge, et le dépôt garde le contrôle de l'ordre.

**Exclure une dépendance** : avec une packageRule `"automerge": false` dans le dépôt, par exemple Talos dans `homelab`. Renovate fusionne les presets de gauche à droite, puis la config du dépôt par-dessus, en concaténant les `packageRules` : celles du dépôt viennent donc après celles du preset, et la dernière règle qui correspond l'emporte. En revanche, `"automerge": false` **à la racine** du `renovate.json` ne suffit pas : les packageRules s'appliquent par-dessus la config de premier niveau, donc la règle du preset gagne. Dans ce cas, retirer le preset de l'`extends`.

## Ce qui reste local aux repos

Les managers spécifiques au contenu du repo — ex. dans HomeDropZoneFlux : managers `kubernetes`/`flux` sur les `*.yaml` et le customManager regex des `targetRevision` annotés `# renovate:`. Le preset ne porte que le comportement commun.

## Ajuster

Modifier `default.json` via MR ici ; le schéma est validé par `$schema`. Les repos peuvent surcharger n'importe quel réglage après le `extends` (le local gagne).
