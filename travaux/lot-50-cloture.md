# Lot 50 - Clôture : rapport d'exécution

**Résultat** : le lot 50 est livré et clos, le lot 51 est créé à l'état identifié, sept écritures sur le wiki toutes identiques aux fichiers livrés ; mode `apres` du contrôle CONFORME au premier lancement.

Session cloud, branche `claude/blissful-maxwell-tlgm4s`, 17 décembre 2026. Commit de départ : `c39482afe76e37512a5cc6eedd9aa9e156ad8861`, lu par `git log -1 --format=%H` après le rapatriement. Commit du rapport de fin : `1d5fcb3628250c8174f19daee3c5b005d1aa5641`.

## Déroulé

1. **Rapatrier** : `git fetch origin` ; la branche de session était déjà sur `origin/main` (`c39482a`, 0 commit de retard), aucune avance rapide nécessaire. Le clone est superficiel (`git rev-parse --is-shallow-repository` : `true`) ; aucune conclusion n'a été tirée d'un `git log`, seulement d'ascendances entre références rapatriées.
2. **État du dépôt** : `git status --porcelain` vide.
3. **`.claude/settings.local.json`** : absent, donc aucune règle.
4. **Connexion au wiki** : `bin/wiki-login.sh` → `Success Cywil`. Rouverte avant la première écriture (leçon « la session expire entre lecture et écriture »), même réponse.
5. **La tâche**, étapes de la consigne :
   1. `git fetch origin livraison/lot-50` : fait.
   2. `git cat-file blob FETCH_HEAD:lot-50-cloture.tar.gz > /tmp/lot-50-cloture.tar.gz` : fait.
   3. Empreinte : `dc07d810fb2cb3870bbed33a96e244ff73aec6c9d01f322299c20d0192f1b375`, celle de la consigne.
   4. `tar -tzvf` : 17 entrées, toutes sous `lot-50-cloture/`.
   5. Extraction dans `pages/`.
   6. `controle.py` affiché, puis mode `avant` : **CONFORME**.
   7. Lecture des fichiers porteurs d'affirmations (voir « Écarts et surprises »), puis copie des trois fichiers ; `CLAUDE.md` relu : ses deux règles neuves (lecture d'une branche `livraison/` sans fusion ni suppression ; tiret simple entouré d'espaces pour les pages neuves) ont été appliquées dans la suite. La seule page créée, `Lot 51 - Saisie des plantes du jardin-forêt`, est au tiret simple.
   8. Commit `1d5fcb3628250c8174f19daee3c5b005d1aa5641` : 3 fichiers, 154 insertions, 4 suppressions, les comptes attendus. `origin/main` ancêtre de `HEAD` : poussé par `git push origin HEAD:main` (`c39482a..1d5fcb3`).
   9. `git fetch origin`, puis mode `permalien` avec le hash complet : **CONFORME** ; `textes/lot-50.txt` écrit.
   10. Les treize lignes de `commandes.txt`, une à la fois, dans l'ordre : sept écritures acceptées, six `bin/wiki-verify.sh` à `IDENTIQUE`, `bin/wiki-append.sh` avec pré-contrôle, post-contrôle et rendu OK, sans avertissement.
   11. Mode `apres` : **CONFORME** au premier lancement ; aucune attente, aucune purge.
6. **Vérification qui tranche** : le mode `apres`, ci-dessus.
7. **Rapport** : ce fichier.
8. **Relevé final de `.claude/settings.local.json`** : toujours absent, aucune règle.
9. **Commit et poussée** : second commit, celui de ce rapport ; son hash est donné dans la ligne finale du terminal, pas ici (il ne peut pas se citer lui-même).

La branche `livraison/lot-50` n'est ni fusionnée ni supprimée. Le dossier `pages/lot-50-cloture/` et `/tmp/lot-50-cloture.tar.gz` sont supprimés après le commit de ce rapport.

## Écarts et surprises

- **Aucune affirmation fausse relevée** dans les fichiers à lire. Ce qui a été vérifié, et comment :
  - entrée 81 des Limites connues : mesurée ce jour par l'API. `Catégorie:Pages avec des liens de fichiers brisés` compte bien seize pages, dont les quinze qui transcluent `Modèle:Documentation` (liste par `list=embeddedin`, identique à l'énumération de l'entrée) et `Open Source Hardware-Oriented Product Data Management System`. Le Récapitulatif technique transclut bien le modèle (`prop=templates`) et ne porte pas la catégorie (`prop=categories`) ;
  - page du lot 50 : l'arbitrage du lot 8 sur `Potential_use`, du 11 août 2026, se lit sur la page du lot 8, et elle ne parle pas d'`Edible_parts` ;
  - page du lot 51 : « les personnes n'entrent pas sur ce wiki » se lit sur la page du lot 47 ;
  - `methode-de-travail.md` : la branche `livraison/lot-50` n'a pas d'ancêtre commun avec `origin/main` (`git merge-base` sort 1) et porte deux commits, un par consigne, le second ajoutant son archive à la première ; le refus HTTP 403 du 13 octobre 2026 est consigné dans `travaux/saisie-2026-10-13-rayons-et-norme.md`, celui du 17 décembre dans `travaux/lot-50-tache1-proprietes.md` ;
  - Gestion des lots : les lots 21 et 31 sont bien aux rangs 5 et 6 de la liste numérotée.
- **Non vérifié**, faute d'accès au tableur : les comptes qui en viennent (149 plantes, 14 avis de gelées tardives, 51 plantes aux avis divergents, quatre valeurs en attente), et les cinq fiches homonymes du relevé du 14 décembre 2026 sur la page du lot 51.
- **Une formule à double lecture** dans `methode-de-travail.md`, section « La consigne livrée en fichiers » : la voie `livraison/` est « essayée au lot 50 le 17 décembre 2026 [...], et arrêtée par lui le même jour ». Le contexte donne le sens de « fixée, adoptée », mais « arrêtée » se lit aussi « interrompue », le contraire. Non corrigé.
- **Une commande refusée par interdiction** en début de tâche : la commande de relevé groupait `git status`, `ls .claude/`, `cat .claude/settings.local.json` et un `ls` du dossier privé et de `.env`/`.cookies.txt` ; elle a été refusée en bloc, sans rien afficher. Les relevés ont été refaits sans toucher au dossier privé. Le garde-fou a joué ; rien n'a été lu.

## Questions et réponses

Aucune question posée, aucune réponse reçue par le canal direct.

## Révisions écrites sur le wiki

| Page | Ancienne | Nouvelle | Contrôle |
|---|---|---|---|
| Lot 51 - Saisie des plantes du jardin-forêt | création | 1846 | `wiki-verify.sh` IDENTIQUE |
| Lot 50 - Compléments de la facette végétal | 1831 | 1847 | `wiki-verify.sh` IDENTIQUE |
| Lot 21 — Grandeurs et unités | 1844 | 1848 | `wiki-verify.sh` IDENTIQUE |
| Lot 41 — Convention de titre des pages | 1799 | 1849 | `wiki-verify.sh` IDENTIQUE |
| Récapitulatif technique du Système de Gestion de Données Techniques | 1814 | 1850 | `wiki-verify.sh` IDENTIQUE |
| Gestion des lots | 1825 | 1851 | `wiki-verify.sh` IDENTIQUE |
| Limites connues du Système de Gestion de Données Techniques | 1830 | 1852 | `wiki-append.sh` : 80 → 81 entrées, rendu en un seul bloc `<ol>` |

Résumés de modification : ceux de `commandes.txt`, mot pour mot, tous sous `[Lot 50][Clôture]`.

## Preuves

### Archive

```
dc07d810fb2cb3870bbed33a96e244ff73aec6c9d01f322299c20d0192f1b375  /tmp/lot-50-cloture.tar.gz
drwxr-xr-x 0/0               0 2026-12-16 23:00 lot-50-cloture/
-rw-r--r-- 0/0            2045 2026-12-16 23:00 lot-50-cloture/commandes.txt
-rw-r--r-- 0/0           18181 2026-12-16 23:00 lot-50-cloture/controle.py
drwxr-xr-x 0/0               0 2026-12-16 23:00 lot-50-cloture/depot/
-rw-r--r-- 0/0           71850 2026-12-16 23:00 lot-50-cloture/depot/CLAUDE.md
-rw-r--r-- 0/0           36121 2026-12-16 23:00 lot-50-cloture/depot/methode-de-travail.md
-rw-r--r-- 0/0           16538 2026-12-16 23:00 lot-50-cloture/depot/rapport-de-fin.md
-rw-r--r-- 0/0            3359 2026-12-16 23:00 lot-50-cloture/manifeste.json
drwxr-xr-x 0/0               0 2026-12-16 23:00 lot-50-cloture/textes/
-rw-r--r-- 0/0            6818 2026-12-16 23:00 lot-50-cloture/textes/gestion-des-lots.txt
-rw-r--r-- 0/0            1473 2026-12-16 23:00 lot-50-cloture/textes/limites-ajout.txt
-rw-r--r-- 0/0           43464 2026-12-16 23:00 lot-50-cloture/textes/lot-21.txt
-rw-r--r-- 0/0            5929 2026-12-16 23:00 lot-50-cloture/textes/lot-41.txt
-rw-r--r-- 0/0            8500 2026-12-16 23:00 lot-50-cloture/textes/lot-50.modele.txt
-rw-r--r-- 0/0            3261 2026-12-16 23:00 lot-50-cloture/textes/lot-51.txt
-rw-r--r-- 0/0           40061 2026-12-16 23:00 lot-50-cloture/textes/recapitulatif.txt
```

### Contrôle, mode `avant`

```
== Fichiers livrés : empreintes ==
CONFORME      commandes.txt
CONFORME      controle.py
CONFORME      depot/CLAUDE.md
CONFORME      depot/methode-de-travail.md
CONFORME      depot/rapport-de-fin.md
CONFORME      textes/gestion-des-lots.txt
CONFORME      textes/limites-ajout.txt
CONFORME      textes/lot-21.txt
CONFORME      textes/lot-41.txt
CONFORME      textes/lot-50.modele.txt
CONFORME      textes/lot-51.txt
CONFORME      textes/recapitulatif.txt
== Dépôt : fichiers de départ ==
CONFORME      inchangé depuis le commit c39482a | CLAUDE.md
CONFORME      inchangé depuis le commit c39482a | methode-de-travail.md
CONFORME      absent | travaux/lot-50-rapport-de-fin.md
CONFORME      absent | travaux/lot-50-cloture.md
== Page à créer : absente ==
CONFORME      aucune page de lot 51 : []
== Pages à modifier : révision de départ ==
CONFORME      révision lue 1831, attendue 1831 | Lot 50 - Compléments de la facette végétal
CONFORME      révision lue 1844, attendue 1844 | Lot 21 — Grandeurs et unités
CONFORME      révision lue 1799, attendue 1799 | Lot 41 — Convention de titre des pages
CONFORME      révision lue 1814, attendue 1814 | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      révision lue 1825, attendue 1825 | Gestion des lots
CONFORME      révision lue 1830, attendue 1830 | Limites connues du Système de Gestion de Données Techniques
CONFORME      80 entrées numérotées | Limites connues du Système de Gestion de Données Techniques
CONFORME      la page finit par une entrée | Limites connues du Système de Gestion de Données Techniques
== Droit d'écriture du robot ==
CONFORME      refus [] | Lot 51 - Saisie des plantes du jardin-forêt
CONFORME      refus [] | Lot 50 - Compléments de la facette végétal
CONFORME      refus [] | Lot 21 — Grandeurs et unités
CONFORME      refus [] | Lot 41 — Convention de titre des pages
CONFORME      refus [] | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      refus [] | Gestion des lots
CONFORME      refus [] | Limites connues du Système de Gestion de Données Techniques
== Index des lots ==
CONFORME      le lot 50 est ouvert
INFO          50 lots dans Catégorie:Lot
état de départ écrit dans pages/lot-50-cloture/etat-avant.json
== Bilan ==
CONFORME
```

### Premier commit

```
commit 1d5fcb3628250c8174f19daee3c5b005d1aa5641
    Lot 50, clôture : rapport de fin, voie livraison/ et titre des pages neuves

 CLAUDE.md                        |  16 ++++-
 methode-de-travail.md            |   6 +-
 travaux/lot-50-rapport-de-fin.md | 136 +++++++++++++++++++++++++++++++++++++++
 3 files changed, 154 insertions(+), 4 deletions(-)
```

Poussée : `git merge-base --is-ancestor origin/main HEAD` vrai, puis `c39482a..1d5fcb3  HEAD -> main`.

### Contrôle, mode `permalien`

```
== Commit du rapport de fin ==
CONFORME      1d5fcb3 est sur origin/main (lancer git fetch origin avant)
CONFORME      au commit 1d5fcb3, identique au fichier livré | CLAUDE.md
CONFORME      au commit 1d5fcb3, identique au fichier livré | methode-de-travail.md
CONFORME      au commit 1d5fcb3, identique au fichier livré | travaux/lot-50-rapport-de-fin.md
CONFORME      présent au commit 1d5fcb3 | travaux/lot-50-tache1-proprietes.md
CONFORME      présent au commit 1d5fcb3 | travaux/lot-50-rapport-de-fin.md
== Texte de la page du lot 50 ==
CONFORME      deux permaliens au commit, aucun emplacement restant
INFO          textes/lot-50.txt écrit, sha256 10e49ccb11077895a854b3d284301f712f585198b6d1f3ea488fab9a087757f7
== Bilan ==
CONFORME
```

### Écritures (`commandes.txt`)

```
bin/wiki-put.sh "Lot 51 - ..." --createonly   -> new: true, Success, newrevid 1846, 2026-12-17T16:18:22Z
bin/wiki-verify.sh "Lot 51 - ..."              -> IDENTIQUE : Lot 51 - Saisie des plantes du jardin-forêt
bin/wiki-put.sh "Lot 50 - ..."                 -> Success, oldrevid 1831, newrevid 1847, 2026-12-17T16:18:27Z
bin/wiki-verify.sh "Lot 50 - ..."              -> IDENTIQUE : Lot 50 - Compléments de la facette végétal
bin/wiki-put.sh "Lot 21 — ..."                 -> Success, oldrevid 1844, newrevid 1848, 2026-12-17T16:18:32Z
bin/wiki-verify.sh "Lot 21 — ..."              -> IDENTIQUE : Lot 21 — Grandeurs et unités
bin/wiki-put.sh "Lot 41 — ..."                 -> Success, oldrevid 1799, newrevid 1849, 2026-12-17T16:18:38Z
bin/wiki-verify.sh "Lot 41 — ..."              -> IDENTIQUE : Lot 41 — Convention de titre des pages
bin/wiki-put.sh "Récapitulatif technique ..."  -> Success, oldrevid 1814, newrevid 1850, 2026-12-17T16:18:43Z
bin/wiki-verify.sh "Récapitulatif technique ..." -> IDENTIQUE : Récapitulatif technique du Système de Gestion de Données Techniques
bin/wiki-put.sh "Gestion des lots"             -> Success, oldrevid 1825, newrevid 1851, 2026-12-17T16:18:50Z
bin/wiki-verify.sh "Gestion des lots"          -> IDENTIQUE : Gestion des lots
bin/wiki-append.sh "Limites connues ..."       ->
  Pré-contrôle OK — 80 entrées « # » avant ajout, la liste finit la page.
  Success, oldrevid 1830, newrevid 1852, 2026-12-17T16:18:56Z
  Post-controle OK : 80 -> 81 entrees, lajout est bien la derniere entree de la page.
  Rendu OK : lajout sinsere dans la liste existante (1 bloc(s) <ol> sur la page).
```

### Contrôle, mode `apres` (lancement unique)

```
== Texte de la page du lot 50 : permaliens ==
CONFORME      textes/lot-50.txt est le modèle, au commit 1d5fcb3
CONFORME      1d5fcb3 est sur origin/main (lancer git fetch origin avant)
CONFORME      au commit 1d5fcb3, identique au fichier livré | CLAUDE.md
CONFORME      au commit 1d5fcb3, identique au fichier livré | methode-de-travail.md
CONFORME      au commit 1d5fcb3, identique au fichier livré | travaux/lot-50-rapport-de-fin.md
CONFORME      présent au commit 1d5fcb3 | travaux/lot-50-tache1-proprietes.md
CONFORME      présent au commit 1d5fcb3 | travaux/lot-50-rapport-de-fin.md
== Pages écrites : texte en ligne comparé au fichier livré ==
IDENTIQUE     révision 1846, départ création | Lot 51 - Saisie des plantes du jardin-forêt
IDENTIQUE     révision 1847, départ 1831 | Lot 50 - Compléments de la facette végétal
IDENTIQUE     révision 1848, départ 1844 | Lot 21 — Grandeurs et unités
IDENTIQUE     révision 1849, départ 1799 | Lot 41 — Convention de titre des pages
IDENTIQUE     révision 1850, départ 1814 | Récapitulatif technique du Système de Gestion de Données Techniques
IDENTIQUE     révision 1851, départ 1825 | Gestion des lots
IDENTIQUE     révision 1852, départ 1830 | Limites connues du Système de Gestion de Données Techniques
CONFORME      81 entrées numérotées | Limites connues du Système de Gestion de Données Techniques
== Lot 50 : faits ==
CONFORME      Work_package_number ['50']
CONFORME      Work_package_status ['clos']
CONFORME      Work_package_opening_date ['1/2026/12/17']
CONFORME      Work_package_delivery_date ['1/2026/12/17']
CONFORME      Work_package_closure_date ['1/2026/12/17']
CONFORME      Work_package_closure_report ['https://github.com/Ecolibre/ecolibre-sgdt/blob/1d5fcb3628250c8174f19daee3c5b005d1aa5641/travaux/lot-50-rapport-de-fin.md', 'https://github.com/Ecolibre/ecolibre-sgdt/blob/1d5fcb3628250c8174f19daee3c5b005d1aa5641/travaux/lot-50-tache1-proprietes.md']
CONFORME      pages produites : 4
CONFORME      lots recoupés : 5
CONFORME      aucune erreur _ERRC
== Lot 51 : faits ==
CONFORME      Work_package_number ['51']
CONFORME      Work_package_status ['identifié']
CONFORME      Work_package_depends_on ['Lot_21_—_Grandeurs_et_unités#0##', 'Lot_31_—_Qualification_des_données_et_confiance_entre_pairs#0##']
CONFORME      Work_package_overlaps ['Lot_50_-_Compléments_de_la_facette_végétal#0##', 'Lot_9_—_Exemplaires_plantés_du_jardin-forêt#0##']
CONFORME      _INST ['Lot#14##']
CONFORME      objet présent
CONFORME      aucune erreur _ERRC
== Index des lots ==
CONFORME      51 lots, 50 avant
CONFORME      le lot 50 est parmi les lots clos
CONFORME      le lot 50 n'est plus parmi les lots ouverts
CONFORME      le lot 51 est parmi les lots à venir
CONFORME      Gestion des lots affiche 51 lots
== Pages modifiées : faits inchangés ==
CONFORME      faits identiques | Lot 21 — Grandeurs et unités
CONFORME      faits identiques | Lot 41 — Convention de titre des pages
CONFORME      faits identiques | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      faits identiques | Gestion des lots
CONFORME      faits identiques | Limites connues du Système de Gestion de Données Techniques
== Catégories, liens vers des pages absentes, erreurs au rendu ==
CONFORME      catégories ['Catégorie:Lot'] | Lot 51 - Saisie des plantes du jardin-forêt
CONFORME      liens rouges [] | Lot 51 - Saisie des plantes du jardin-forêt
CONFORME      0 classe error au rendu | Lot 51 - Saisie des plantes du jardin-forêt
CONFORME      catégories ['Catégorie:Lot'] | Lot 50 - Compléments de la facette végétal
CONFORME      liens rouges [] | Lot 50 - Compléments de la facette végétal
CONFORME      0 classe error au rendu | Lot 50 - Compléments de la facette végétal
CONFORME      catégories ['Catégorie:Lot'] | Lot 21 — Grandeurs et unités
CONFORME      liens rouges [] | Lot 21 — Grandeurs et unités
CONFORME      0 classe error au rendu | Lot 21 — Grandeurs et unités
CONFORME      catégories ['Catégorie:Lot'] | Lot 41 — Convention de titre des pages
CONFORME      liens rouges [] | Lot 41 — Convention de titre des pages
CONFORME      0 classe error au rendu | Lot 41 — Convention de titre des pages
CONFORME      catégories ['Catégorie:Page de suivi', 'Catégorie:SGDT'] | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      liens rouges ['Attribut:Has type', 'Attribut:Imported from'] | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      0 classe error au rendu | Récapitulatif technique du Système de Gestion de Données Techniques
CONFORME      catégories ['Catégorie:Page de suivi'] | Gestion des lots
CONFORME      liens rouges [] | Gestion des lots
CONFORME      0 classe error au rendu | Gestion des lots
CONFORME      catégories ['Catégorie:Page de suivi'] | Limites connues du Système de Gestion de Données Techniques
CONFORME      liens rouges [] | Limites connues du Système de Gestion de Données Techniques
CONFORME      0 classe error au rendu | Limites connues du Système de Gestion de Données Techniques
== Dépôt : fichiers versés ==
CONFORME      identique au fichier livré | CLAUDE.md
CONFORME      identique au fichier livré | methode-de-travail.md
CONFORME      identique au fichier livré | travaux/lot-50-rapport-de-fin.md
== Bilan ==
CONFORME
```

Les deux liens rouges du Récapitulatif technique (`Attribut:Has type`, `Attribut:Imported from`) étaient déjà là au départ (`etat-avant.json`) ; le contrôle n'exige que de n'en voir aucun nouveau.
