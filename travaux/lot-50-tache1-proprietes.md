# Lot 50, tâche 1 — propriétés végétales du tableur des plantes : rapport d'exécution

17 décembre 2026, session cloud de Claude Code, branche de session
`claude/ecstatic-knuth-vls544`. Commit de départ, lu par
`git log -1 --format=%H` : `68a2111e564161b8d28076a4913659d4b0fd4d98`.

## Résultat

Quinze écritures faites et relues identiques, barrière et contrôle `apres`
CONFORME ; seule la suppression de la branche `livraison/lot-50` a échoué,
sur un refus HTTP 403 de la politique git de la session, non réessayé
(question A).

## Déroulé

1. **Rapatrier.** `git fetch origin` : `HEAD` et `origin/main` tous deux à
   `68a2111`, aucune avance rapide nécessaire, `CLAUDE.md` inchangé. Le clone
   est superficiel (`git rev-parse --is-shallow-repository` rend `true`) :
   aucune conclusion n'a été tirée de l'historique, sinon le commit de départ.
2. **État du dépôt.** `git status --porcelain` vide au départ.
3. **Relevé de `.claude/settings.local.json`.** Fichier absent : aucune règle.
4. **Connexion au wiki.** `bin/wiki-login.sh` rend `Success Cywil`. Le
   conteneur n'a pas de `.env` ni de dossier `../ecolibre-sgdt-prive/` : le
   script a pris ses trois variables dans l'environnement, repli qu'il prévoit,
   et a écrit le fichier de cookies à la racine du dépôt, où `.gitignore`
   (ligne 4) l'ignore.
5. **La tâche**, dans la numérotation de la consigne :
   1. `git fetch origin livraison/lot-50` : `FETCH_HEAD` à `0f85b06`, un seul
      commit, un seul fichier, `lot-50.tar.gz`.
   2. `git cat-file blob FETCH_HEAD:lot-50.tar.gz > /tmp/lot-50.tar.gz`.
   3. Empreinte SHA-256 conforme à celle de la consigne, contrôlée aussi par
      `sha256sum -c` (`OK`).
   4. `tar -tzvf` : 19 entrées, toutes sous `lot-50/`, aucun lien, aucun
      chemin absolu ni remontant.
   5. Extraction dans `pages/` ; `pages/lot-50/` n'existait pas avant.
      Fichiers porteurs d'affirmations lus avant écriture : `lot-50.txt`,
      `liste-eee-union.txt`, `organe-fleur.txt`, `organe-jeune-pousse.txt`, et
      les paragraphes ajoutés par `lot-21.txt` et `lot-31.txt`, isolés par
      `diff` contre la page en ligne : les deux fichiers ne font qu'ajouter
      (deux paragraphes au lot 21, un au lot 31), sans rien retirer. Ce qui
      m'a paru faux ou discutable est dans « Écarts et surprises » ; ce qui a
      été vérifié et tient est résumé à la fin du présent déroulé.
   6. `controle.py` affiché en entier, puis mode `avant` : **CONFORME**
      (empreintes des 17 fichiers, 9 pages absentes, 6 révisions de départ,
      droits d'écriture du robot sur les 15 pages, refus d'`aquatique` avant
      écriture, 31 fiches témoins relevées).
   7. Les 31 lignes de `commandes.txt` exécutées dans l'ordre, une à la fois,
      telles qu'écrites : 15 écritures, 15 `IDENTIQUE`. Avant la première, j'ai
      relancé `bin/wiki-login.sh` (voir écart 10). La barrière a rendu
      ATTENDRE au premier passage (`_CHGPRO` encore présent sur les trois
      propriétés), puis, après `bin/wiki-wait-jobs.sh`, **CONFORME** à la
      première relance : `Plant late frost damage` et `Regulated by` résolues
      en `_wpg`, témoin `Taxon name` résolu en `_txt`. `_CHGPRO` a donc
      disparu au plus deux minutes après les créations (12:03:37 et
      12:03:42 UTC), la relance ayant précédé l'écriture de 12:05:39. Aucun
      refus de verrou, sur `Attribut:Forest garden layer` ni ailleurs.
   8. Mode `apres` : ATTENDRE au premier passage, sur la seule ligne des
      31 fiches de plantes pas encore retraitées depuis la révision du modèle
      (12:05:45 UTC) ; tout le reste était déjà conforme, section
      « Formulaire : champs servis » comprise. Après une attente de la file,
      **CONFORME** à la première relance : 31 fiches retraitées, faits
      inchangés. Aucune purge n'a été nécessaire.
   9. `git push origin --delete livraison/lot-50` : **refusé**, HTTP 403.
      Non réessayé, aucune autre voie tentée. La branche reste sur `origin`
      à `0f85b06`. Voir écart 1 et question A.

   Affirmations vérifiées et qui tiennent : les douze propriétés citées pour
   les onze critères existent sur le wiki, ainsi que `Realizes_function`,
   `Edible_parts`, `Documentation_source` et `Toxicity_note` ; `Water_need` et
   `Toxicity_note` sont de type Text sans valeurs autorisées, ce qui justifie
   « texte libre » ; la page `Procédure d'ouverture d'un lot` existe et décrit
   le régime court, dont la première consigne crée la page à l'état ouvert ;
   le lot 26 pose que « la convention vaut déjà pour toute propriété
   nouvelle », réservée aux propriétés dont l'espace de valeurs n'a de sens
   qu'à l'intérieur d'une facette, ce qui s'accorde avec `Regulated_by` sans
   préfixe ; le lot 19 pose que « tout vocabulaire nouveau » suit le patron
   des pages ; le lot 31 dépend bien du lot 21 (`Work_package_depends_on` et
   section « Dépendances ») ; le lot 21 porte le rôle « minimal admissible » et
   traite « au cas par cas » les grandeurs hors du SI. Les références au
   droit de l'Union (règlement n° 1143/2014, articles 4, 7 et 8 ; règlement
   d'exécution 2016/1141 du 13 juillet 2016 ; kudzu inscrit sur la liste) et
   les deux textes d'organe (aoûtement, kiwi et vigne qui fleurissent sur les
   pousses de l'année) concordent avec ce que je sais, **sans relecture d'une
   source en ligne** : EUR-Lex n'est pas parmi les hôtes autorisés de cette
   session. Les chiffres tirés du tableur (149 plantes, 251 avis sur 145
   plantes, 51 divergences, quatorze avis de gelée, quatre valeurs,
   400 heures pour l'asiminier, massette première plante aquatique) ne sont
   pas vérifiables d'ici : le tableur n'est pas dans le dépôt, dont les deux
   fichiers de plantes sont des inventaires de plantation de 38 et 42 lignes.
6. **Vérifications.** Celle qui tranche, le mode `apres` du contrôle :
   CONFORME. S'y ajoutent les quinze `bin/wiki-verify.sh` (`IDENTIQUE`) et la
   barrière (CONFORME). Sorties complètes dans les preuves.
7. **Rapport** : ce fichier.
8. **Relevé final de `.claude/settings.local.json`** : fichier toujours
   absent, aucune règle, relevé avant la rédaction et de nouveau avant le
   commit.
9. **Commit, puis poussée selon l'ascendance**, par
   `git push origin HEAD:main` si `origin/main` est l'ancêtre de `HEAD`. Ce
   rapport ne peut pas citer son propre hash : il est donné dans le
   terminal, tel que l'imprime `git show --stat`. `pages/lot-50/` et
   `/tmp/lot-50.tar.gz` sont supprimés après ce commit, comme le demande la
   consigne ; le terminal en donne le constat.
10. **Ligne de terminal.**

## Écarts et surprises

1. **La branche `livraison/lot-50` n'est pas supprimée.** La politique git de
   la session refuse la suppression d'une branche distante (HTTP 403). Le
   même refus a déjà été mesuré le 13 octobre 2026, sur deux branches, dans
   une session cloud qui avait pu pousser vers `main` le même jour
   (`travaux/saisie-2026-10-13-rayons-et-norme.md`, étape 1 bis). Aucune
   ligne `[agent-proxy]` sous l'échec : ce n'est pas l'hôte qui est refusé,
   c'est l'opération. La voie de livraison par branche, telle que la décrit
   `methode-de-travail.md` (« l'exécuteur [...] supprime la branche »), n'est
   donc pas exécutable jusqu'au bout par un exécuteur en session cloud.
   Question A.
2. **Le titre de la page du lot porte un trait d'union, les 49 autres un
   tiret cadratin.** « Lot 50 - Compléments de la facette végétal » emploie
   U+002D ; les 49 membres de `Catégorie:Lot`, lots 48 et 49 compris, créés
   après le 16 novembre 2026, emploient « — » (U+2014). Le caractère de
   remplacement du tiret cadratin est le premier point ouvert du
   lot 41, à l'état identifié. Le titre est le même partout dans
   l'archive, ce qui suggère un choix ; il n'est inscrit nulle part sur le
   wiki. Non corrigé. Question B.
3. **« Qui avancent dans l'ordre des prochains travaux tenu en tête de la
   Gestion des lots »** (`lot-50.txt`, et les deux ajouts aux lots 21 et 31).
   La section « Ordre des prochains travaux », lue avant écriture, place le
   lot 21 (livraison réduite) au 7e rang sur 9 et ne cite le lot 31 que
   sous « Viennent ensuite » ; elle ne mentionne aucun arbitrage du
   17 décembre 2026, et aucune ligne de `commandes.txt` ne la modifie. Si
   « avancent » veut dire que les deux lots remontent dans l'ordre, la
   section n'en dit rien ; s'il veut dire qu'ils progressent à leur place,
   le lot 31 n'est pas dans la liste numérotée. Question C.
4. **Quatorze avis, dix plantes plus cinq** (`lot-50.txt`) : « les quatorze
   avis du tableur sur les gelées tardives [...] nomment l'organe touché, les
   fleurs pour dix plantes, les jeunes pousses pour cinq ». Dix et cinq font
   quinze : c'est juste si un avis au moins nomme les deux organes, ou si une
   plante porte deux avis ; le texte ne le dit pas. À vérifier sur le
   tableur.
5. **Trois minimums pour deux plantes** (ajout au lot 21) : « trois minimums
   pour fructifier, du figuier et du néflier du Japon ». Juste si l'une des
   deux plantes porte deux avis ; le texte ne le dit pas. À vérifier sur le
   tableur.
6. **Le rappel de l'arbitrage du lot 8** (`lot-50.txt`) lui attribue que
   « les parties consommées vont dans `Edible_parts` ». La page du lot 8 date
   bien du 11 août 2026 les deux arbitrages sur les fonctions
   (`Realizes_function`) et sur l'abandon de `Potential_use`, « au profit de
   l'arbre fonctionnel et d'un texte libre », mais ne mentionne nulle part
   `Edible_parts`. Imprécision d'attribution, sans conséquence sur le fond.
7. **Nuance sur « grandeur hors du SI »** (ajout au lot 21, besoin en froid).
   Compté en heures sous un seuil, le besoin en froid est une durée, et
   l'heure est admise avec le SI ; ce sont les unités de froid des modèles
   de calcul qui en sortent. La phrase reste défendable, son motif (seuil et
   méthode variables selon les sources) étant exact ; je ne la tiens pas
   pour fausse.
8. **Anomalie préexistante sur `Modèle:Organic facet plant`**, sans rapport
   avec cette tâche : à la révision de départ 764, la page portait déjà
   `Catégorie:Pages avec des liens de fichiers brisés` et un lien rouge vers
   `Modèle:Organic facet plant/doc` (état relevé par le mode `avant`).
   L'écriture n'a rien changé, et le contrôle l'a reconnu. Ni l'une ni
   l'autre ne figure aux *Limites connues* (recherche de « Organic facet
   plant », « fichiers brisés » et « /doc » dans la page). Non examiné plus
   avant.
9. **`bin/wiki-wait-jobs.sh` lancé une fois avec des paramètres.** Au premier
   appel, sans paramètre, il s'est arrêté au bout de cinq relevés, une
   douzaine de secondes, sur « FILE FIGEE a 25 travaux », fausse alarme
   connue de `CLAUDE.md` ; la relance de la barrière a pourtant abouti. Pour
   l'attente du mode `apres`, je l'ai lancé avec `20 15` (20 relevés au
   plus, 15 s d'intervalle), pour que l'attente dure au moins une minute
   avant de conclure, d'après les délais de 1 min 30 s à 6 min relevés dans
   les rapports du lot 21. La file est passée de 14 à 0 au cinquième relevé.
   Écart à la lettre de la consigne, qui disait seulement « lance
   bin/wiki-wait-jobs.sh ».
10. **Seconde connexion avant d'écrire.** `bin/wiki-put.sh` écrit avec
    `assert=user` : une session expirée entre la phase de lecture et la
    première écriture aurait fait refuser celle-ci, et la consigne interdit
    de réessayer une écriture refusée. J'ai donc relancé
    `bin/wiki-login.sh` juste avant la première ligne de `commandes.txt`,
    selon la leçon de `CLAUDE.md` sur la session qui expire. Hors consigne,
    sans effet sur le wiki.
11. **Deux refus de permission de mon fait, sans conséquence.** Deux
    commandes de reconnaissance mêlaient au même appel un nom de fichier de
    secrets (`.env`, puis le fichier de cookies) et une commande que
    `.claude/settings.json` interdit sur ces noms (`cat`, `head`) ; elles ont
    été refusées avant exécution. Aucun contenu de secret n'a été lu ; les
    vérifications ont été refaites en commandes séparées.

## Questions posées et réponses rendues

Aucune question n'a été posée par le canal direct pendant l'exécution, et
aucune réponse n'a été reçue. Questions à Cyril :

**A.** La suppression de `livraison/lot-50` est refusée par la politique git
des sessions cloud (HTTP 403, mesuré le 13 octobre puis aujourd'hui), alors
que la poussée vers `main` passe ; la branche reste sur `origin` à `0f85b06`.
Qui la supprime ? Suggestion : toi, depuis la page des branches du dépôt sur
GitHub, ou l'architecte s'il en a le droit ; et la règle complète de la voie
de livraison, qui doit s'écrire après ce premier essai, confie la suppression
à qui peut la faire.

**B.** La page « Lot 50 - Compléments de la facette végétal » est créée avec
un trait d'union, alors que les 49 autres pages de lot ont un tiret
cadratin et que le choix du caractère de remplacement reste un point ouvert
du lot 41. Le trait d'union est-il voulu ? Suggestion : s'il l'est, inscrire
la décision sur la page du lot 41 ; sinon, renommer maintenant par
`bin/wiki-move.sh`, tant que deux pages seulement y renvoient (lots 21
et 31), en sachant que le renommage laisse une redirection.

**C.** Trois textes écrits disent que les lots 21 et 31 « avancent dans
l'ordre des prochains travaux tenu en tête de la Gestion des lots », mais
cette section ne porte aucun arbitrage du 17 décembre 2026 et ne cite le
lot 31 que sous « Viennent ensuite ». Ton arbitrage du 17 décembre
déplace-t-il ces deux lots dans cet ordre ? Suggestion : si oui, la consigne
suivante écrit la section avec leurs nouveaux rangs ; sinon, l'architecte
reprend les trois phrases.

## Révisions écrites sur le wiki

Quinze révisions consécutives, de 1831 à 1845 : aucune autre modification du
wiki ne s'est intercalée pendant les écritures.

| Page | Ancienne | Nouvelle | Horodatage (UTC) | Résumé |
|---|---|---|---|---|
| Lot 50 - Compléments de la facette végétal | création | 1831 | 12:03:26 | [Lot 50][Tâche 1] Création de la page du lot, à l'état ouvert |
| Attribut:Forest garden layer | 420 | 1832 | 12:03:32 | [Lot 50][Tâche 1] Ajout de la valeur aquatique, décidé par Cyril le 17 décembre 2026 |
| Attribut:Plant late frost damage | création | 1833 | 12:03:37 | [Lot 50][Tâche 1] Création de la propriété des organes détruits par une gelée tardive |
| Attribut:Regulated by | création | 1834 | 12:03:42 | [Lot 50][Tâche 1] Création de la propriété de réglementation |
| Modèle:Plant organ | création | 1835 | 12:03:47 | [Lot 50][Tâche 1] Création du modèle des pages d'organe végétal |
| Catégorie:Organe végétal | création | 1836 | 12:03:52 | [Lot 50][Tâche 1] Création de la catégorie des organes végétaux |
| Organe fleur | création | 1837 | 12:03:57 | [Lot 50][Tâche 1] Création de l'organe fleur |
| Organe jeune pousse | création | 1838 | 12:04:02 | [Lot 50][Tâche 1] Création de l'organe jeune pousse |
| Catégorie:Réglementation | création | 1839 | 12:04:07 | [Lot 50][Tâche 1] Création de la catégorie des règles |
| Liste des espèces exotiques envahissantes préoccupantes pour l'Union | création | 1840 | 12:05:39 | [Lot 50][Tâche 1] Création de la page de la liste de l'Union |
| Modèle:Organic facet plant | 764 | 1841 | 12:05:45 | [Lot 50][Tâche 1] Gelées tardives et réglementation ajoutées au bloc et à l'affichage |
| Formulaire:Organic item/bloc facette végétal | 421 | 1842 | 12:05:51 | [Lot 50][Tâche 1] Champs des gelées tardives et de la réglementation, strate aquatique |
| Facette végétal | 728 | 1843 | 12:05:56 | [Lot 50][Tâche 1] Trente-neuf propriétés au niveau organique |
| Lot 21 — Grandeurs et unités | 1785 | 1844 | 12:06:01 | [Lot 50][Tâche 1] Le tableur des plantes comme cas d'essai, et deux besoins venus des plantes |
| Lot 31 — Qualification des données et confiance entre pairs | 1791 | 1845 | 12:06:07 | [Lot 50][Tâche 1] Le tableur des plantes comme premier cas d'essai |

Pages créées : identifiants de page 728 à 736. Chaque `bin/wiki-verify.sh`
a rendu `IDENTIQUE`.

---

# Preuves

## P1. Rapatriement et état de départ

```
$ git status -sb
## claude/ecstatic-knuth-vls544
$ git rev-parse --is-shallow-repository
true
$ git log -1 --format='%H %s'
68a2111e564161b8d28076a4913659d4b0fd4d98 [Correctif] Le commit de départ d'un rapport se lit par git log, jamais de mémoire
$ git rev-list --count HEAD..origin/main   (après git fetch origin)
0
$ git rev-list --count origin/main..HEAD
0
$ git status --porcelain
(vide)
$ cat .claude/settings.local.json
cat: .claude/settings.local.json: No such file or directory
$ bin/wiki-login.sh
Success Cywil
$ git check-ignore -v .cookies.txt
.gitignore:4:.cookies.txt	.cookies.txt
```

Avant le commit : `git fetch origin` puis `git rev-list --count HEAD..origin/main`
rend `0`, `git status --porcelain` ne montre que `?? pages/lot-50/` et ce
rapport, `.claude/settings.local.json` est toujours absent.

## P2. Archive

```
$ git ls-tree -r FETCH_HEAD
100644 blob cfd0a3801a8829cd4963c8cc44f89a0636a1bf65	lot-50.tar.gz
$ git log -3 --format='%H %an %ad %s' FETCH_HEAD
0f85b06367dfdaa4c5b90cfbf739ad72240ab375 Claude architecte Thu Dec 17 09:00:00 2026 +0100 Livraison du lot 50, tâche 1 : archive des textes et du contrôle (branche à supprimer après usage)
$ sha256sum /tmp/lot-50.tar.gz
048eedceca711ea7fdc30179ac6115f7e339f7ddd8b651c096959cbaff749b01  /tmp/lot-50.tar.gz
$ echo "048eedceca711ea7fdc30179ac6115f7e339f7ddd8b651c096959cbaff749b01  /tmp/lot-50.tar.gz" | sha256sum -c
/tmp/lot-50.tar.gz: OK
$ tar -tzvf /tmp/lot-50.tar.gz
drwxr-xr-x 0/0               0 2026-12-16 23:00 lot-50/
-rw-r--r-- 0/0            4168 2026-12-16 23:00 lot-50/commandes.txt
-rw-r--r-- 0/0           20215 2026-12-16 23:00 lot-50/controle.py
-rw-r--r-- 0/0            4949 2026-12-16 23:00 lot-50/manifeste.json
drwxr-xr-x 0/0               0 2026-12-16 23:00 lot-50/textes/
-rw-r--r-- 0/0             646 2026-12-16 23:00 lot-50/textes/attribut-forest-garden-layer.txt
-rw-r--r-- 0/0             540 2026-12-16 23:00 lot-50/textes/attribut-plant-late-frost-damage.txt
-rw-r--r-- 0/0             704 2026-12-16 23:00 lot-50/textes/attribut-regulated-by.txt
-rw-r--r-- 0/0             687 2026-12-16 23:00 lot-50/textes/categorie-organe-vegetal.txt
-rw-r--r-- 0/0             443 2026-12-16 23:00 lot-50/textes/categorie-reglementation.txt
-rw-r--r-- 0/0            4367 2026-12-16 23:00 lot-50/textes/facette-vegetal.txt
-rw-r--r-- 0/0            7358 2026-12-16 23:00 lot-50/textes/formulaire-bloc-facette-vegetal.txt
-rw-r--r-- 0/0            1586 2026-12-16 23:00 lot-50/textes/liste-eee-union.txt
-rw-r--r-- 0/0           43308 2026-12-16 23:00 lot-50/textes/lot-21.txt
-rw-r--r-- 0/0            5724 2026-12-16 23:00 lot-50/textes/lot-31.txt
-rw-r--r-- 0/0            6623 2026-12-16 23:00 lot-50/textes/lot-50.txt
-rw-r--r-- 0/0            7553 2026-12-16 23:00 lot-50/textes/modele-organic-facet-plant.txt
-rw-r--r-- 0/0            1101 2026-12-16 23:00 lot-50/textes/modele-plant-organ.txt
-rw-r--r-- 0/0             357 2026-12-16 23:00 lot-50/textes/organe-fleur.txt
-rw-r--r-- 0/0             495 2026-12-16 23:00 lot-50/textes/organe-jeune-pousse.txt
$ tar -xzf /tmp/lot-50.tar.gz -C pages
```

## P3. Diffs des six pages modifiées, page en ligne avant écriture contre fichier livré

Lus par `bin/wiki-get.sh` avant toute écriture, comparés par `diff <en ligne> <livré>`.

`Attribut:Forest garden layer` :

```
8a9
> [[Allows value::aquatique]]
```

`Modèle:Organic facet plant` :

```
12c12
< Aucune des 37 propriétés de ce bloc n'étant garantie, aucune ne peut
---
> Aucune des 39 propriétés de ce bloc n'étant garantie, aucune ne peut
35a36,37
> |Plant_late_frost_damage={{{Plant_late_frost_damage|}}}
> |+sep=,
58a61,62
> |Regulated_by={{{Regulated_by|}}}
> |+sep=,
133a138,140
> ! style="background:#f2f2f2; width:30%;" | Ce qu'une gelée de printemps abîme
> | {{#arraymap:{{{Plant_late_frost_damage|}}}|,|@@@|[[@@@]]|,&#32;}}
> |-
180a188,190
> |-
> ! style="background:#f2f2f2; width:30%;" | Réglementation
> | {{#arraymap:{{{Regulated_by|}}}|,|@@@|[[@@@]]|,&#32;}}
```

`Formulaire:Organic item/bloc facette végétal` :

```
31c31
< | <nowiki>{{{field|Forest_garden_layer|input type=checkboxes|list|delimiter=,|values=canopée,arbres bas,arbustive,herbacée,couvre-sol,rhizosphère,grimpante}}}</nowiki>
---
> | <nowiki>{{{field|Forest_garden_layer|input type=checkboxes|list|delimiter=,|values=canopée,arbres bas,arbustive,herbacée,couvre-sol,rhizosphère,grimpante,aquatique}}}</nowiki>
67a68,70
> ! Ce qu'une gelée de printemps abîme : {{#info: Organe(s) qu'une gelée tardive de printemps détruit : les fleurs, ce qui compromet la récolte de l'année, ou les jeunes pousses. Laisser vide si on ne sait pas.}}
> | <nowiki>{{{field|Plant_late_frost_damage|input type=tokens|list|delimiter=,|values from category=Organe végétal}}}</nowiki>
> |-
114a118,120
> |-
> ! Réglementation : {{#info: Règle qui interdit ou encadre la vente, la culture ou la détention de la plante, par exemple la liste des espèces exotiques envahissantes de l'Union européenne. Une page par règle, dans la catégorie Réglementation.}}
> | <nowiki>{{{field|Regulated_by|input type=tokens|list|delimiter=,|values from category=Réglementation}}}</nowiki>
```

`Facette végétal` :

```
8c8
< |properties=Niveau organique : voir [[Modèle:Organic facet plant]] pour la liste complète (37 propriétés, groupées en identité, structure et cycle, exigences, calendrier, multiplication, récolte et innocuité, associations, images). Niveau physique : <code>Planting_date</code>, <code>Specimen_status</code>, <code>Planting_rank</code>, <code>Planted_count</code>, <code>Propagated_from</code>.
---
> |properties=Niveau organique : voir [[Modèle:Organic facet plant]] pour la liste complète (39 propriétés, groupées en identité, structure et cycle, exigences, calendrier, multiplication, récolte et innocuité, associations, images). Niveau physique : <code>Planting_date</code>, <code>Specimen_status</code>, <code>Planting_rank</code>, <code>Planted_count</code>, <code>Propagated_from</code>.
```

`Lot 21 — Grandeurs et unités` :

```
14a15,16
> '''Le tableur des plantes du jardin-forêt comme cas d'essai.''' Arbitrage de Cyril du 17 décembre 2026, rendu au [[Lot 50 - Compléments de la facette végétal|lot 50]]. Ce tableur, tenu hors du wiki, porte 251 avis de rusticité sur 145 plantes, chacun avec sa source, l'endroit où il est dit, son année et son statut de vérification, et ces avis divergent pour 51 plantes : c'est le cas d'essai de ce lot et de la première couche du [[Lot 31 — Qualification des données et confiance entre pairs|lot 31]]. Les valeurs chiffrées des plantes attendent ces deux lots, qui avancent dans l'ordre des prochains travaux tenu en tête de la [[Gestion des lots]].
> 
144a147,148
> 
> '''Deux besoins venus des plantes, inscrits le 17 décembre 2026 par le [[Lot 50 - Compléments de la facette végétal|lot 50]].''' Le minimum pour fructifier, froid au-delà duquel la plante survit mais ne donne pas de fruits l'année suivante, est une seconde température de la plante, à côté de sa rusticité : le rôle les distinguera, le rôle minimal admissible convenant à la survie, et il en faudra un pour la fructification. Le besoin en froid, durée hivernale passée sous un seuil de température pour fleurir et fructifier, est une grandeur hors du SI, à traiter à part : son seuil et sa méthode de calcul varient selon les sources, et deux valeurs ne se comparent qu'à méthode égale. Quatre valeurs attendent dans le tableur des plantes : trois minimums pour fructifier, du figuier et du néflier du Japon, et un besoin en froid, celui de l'asiminier, environ 400 heures.
```

`Lot 31 — Qualification des données et confiance entre pairs` :

```
11a12,13
> '''Premier cas d'essai, retenu le 17 décembre 2026.''' Arbitrage de Cyril, rendu au [[Lot 50 - Compléments de la facette végétal|lot 50]] : les avis sur les plantes du jardin-forêt, relevés hors du wiki avec pour chacun la source, l'endroit où il est dit, l'année et le statut de vérification. Ce lot avance avec le [[Lot 21 — Grandeurs et unités|lot 21]], dont il dépend, dans l'ordre des prochains travaux tenu en tête de la [[Gestion des lots]].
> 
```

## P4. Sorties complètes du contrôle

### Mode `avant`, seul lancement (code 0)

```
== Fichiers livrés : empreintes ==
CONFORME      commandes.txt
CONFORME      controle.py
CONFORME      textes/attribut-forest-garden-layer.txt
CONFORME      textes/attribut-plant-late-frost-damage.txt
CONFORME      textes/attribut-regulated-by.txt
CONFORME      textes/categorie-organe-vegetal.txt
CONFORME      textes/categorie-reglementation.txt
CONFORME      textes/facette-vegetal.txt
CONFORME      textes/formulaire-bloc-facette-vegetal.txt
CONFORME      textes/liste-eee-union.txt
CONFORME      textes/lot-21.txt
CONFORME      textes/lot-31.txt
CONFORME      textes/lot-50.txt
CONFORME      textes/modele-organic-facet-plant.txt
CONFORME      textes/modele-plant-organ.txt
CONFORME      textes/organe-fleur.txt
CONFORME      textes/organe-jeune-pousse.txt
== Pages à créer : absentes ==
CONFORME      aucune page de lot 50 : []
CONFORME      absente | Lot 50 - Compléments de la facette végétal
CONFORME      absente | Attribut:Plant late frost damage
CONFORME      absente | Attribut:Regulated by
CONFORME      absente | Modèle:Plant organ
CONFORME      absente | Catégorie:Organe végétal
CONFORME      absente | Organe fleur
CONFORME      absente | Organe jeune pousse
CONFORME      absente | Catégorie:Réglementation
CONFORME      absente | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
== Pages à modifier : révision de départ ==
CONFORME      révision lue 420, attendue 420 | Attribut:Forest garden layer
CONFORME      révision lue 764, attendue 764 | Modèle:Organic facet plant
CONFORME      révision lue 421, attendue 421 | Formulaire:Organic item/bloc facette végétal
CONFORME      révision lue 728, attendue 728 | Facette végétal
CONFORME      révision lue 1785, attendue 1785 | Lot 21 — Grandeurs et unités
CONFORME      révision lue 1791, attendue 1791 | Lot 31 — Qualification des données et confiance entre pairs
== Droit d'écriture du robot ==
CONFORME      refus [] | Lot 50 - Compléments de la facette végétal
CONFORME      refus [] | Attribut:Forest garden layer
CONFORME      refus [] | Attribut:Plant late frost damage
CONFORME      refus [] | Attribut:Regulated by
CONFORME      refus [] | Modèle:Plant organ
CONFORME      refus [] | Catégorie:Organe végétal
CONFORME      refus [] | Organe fleur
CONFORME      refus [] | Organe jeune pousse
CONFORME      refus [] | Catégorie:Réglementation
CONFORME      refus [] | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      refus [] | Modèle:Organic facet plant
CONFORME      refus [] | Formulaire:Organic item/bloc facette végétal
CONFORME      refus [] | Facette végétal
CONFORME      refus [] | Lot 21 — Grandeurs et unités
CONFORME      refus [] | Lot 31 — Qualification des données et confiance entre pairs
== Strate : l'essai de rendu détecte un refus ==
CONFORME      aquatique refusée avant écriture, comme attendu
CONFORME      canopée acceptée
CONFORME      Forest garden layer sans _CHGPRO
== Fiches de plantes qui appellent le modèle de la facette : état de départ ==
CONFORME      31 fiches relevées
état de départ écrit dans pages/lot-50/etat-avant.json
== Bilan ==
CONFORME
```

### Mode `barriere`, premier lancement (code 2)

```
== Barrière avant d'employer les deux propriétés neuves ==
ATTENDRE      _CHGPRO encore présent, aucune requête émise | Attribut:Plant late frost damage
ATTENDRE      _CHGPRO encore présent, aucune requête émise | Attribut:Regulated by
ATTENDRE      _CHGPRO encore présent | Attribut:Forest garden layer
== Bilan ==
ATTENDRE
```

### Mode `barriere`, relance 1 sur 3 (code 0)

```
== Barrière avant d'employer les deux propriétés neuves ==
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Plant late frost damage
CONFORME      témoin Taxon name résolu en _txt
CONFORME      type résolu _wpg | Plant late frost damage
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Regulated by
CONFORME      témoin Taxon name résolu en _txt
CONFORME      type résolu _wpg | Regulated by
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_txt'] | Attribut:Forest garden layer
INFO          _PVAL compte 8 valeurs, aquatique présente ; le rendu du mode apres tranche
== Bilan ==
CONFORME
```

### Mode `apres`, premier lancement (code 2)

```
== Pages écrites : texte en ligne comparé au fichier livré ==
IDENTIQUE     révision 1831, départ création | Lot 50 - Compléments de la facette végétal
IDENTIQUE     révision 1832, départ 420 | Attribut:Forest garden layer
IDENTIQUE     révision 1833, départ création | Attribut:Plant late frost damage
IDENTIQUE     révision 1834, départ création | Attribut:Regulated by
IDENTIQUE     révision 1835, départ création | Modèle:Plant organ
IDENTIQUE     révision 1836, départ création | Catégorie:Organe végétal
IDENTIQUE     révision 1837, départ création | Organe fleur
IDENTIQUE     révision 1838, départ création | Organe jeune pousse
IDENTIQUE     révision 1839, départ création | Catégorie:Réglementation
IDENTIQUE     révision 1840, départ création | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
IDENTIQUE     révision 1841, départ 764 | Modèle:Organic facet plant
IDENTIQUE     révision 1842, départ 421 | Formulaire:Organic item/bloc facette végétal
IDENTIQUE     révision 1843, départ 728 | Facette végétal
IDENTIQUE     révision 1844, départ 1785 | Lot 21 — Grandeurs et unités
IDENTIQUE     révision 1845, départ 1791 | Lot 31 — Qualification des données et confiance entre pairs
== Propriétés neuves : faits ==
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Plant late frost damage
CONFORME      Property_cardinality ['multiple'] | Attribut:Plant late frost damage
CONFORME      Property_domain ['Organic_item#14##'] | Attribut:Plant late frost damage
CONFORME      Property_range ['Organe végétal'] | Attribut:Plant late frost damage
CONFORME      Property_description_FR présente | Attribut:Plant late frost damage
CONFORME      Property_description_EN présente | Attribut:Plant late frost damage
CONFORME      aucune erreur _ERRC | Attribut:Plant late frost damage
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Regulated by
CONFORME      Property_cardinality ['multiple'] | Attribut:Regulated by
CONFORME      Property_domain ['Organic_item#14##'] | Attribut:Regulated by
CONFORME      Property_range ['Réglementation'] | Attribut:Regulated by
CONFORME      Property_description_FR présente | Attribut:Regulated by
CONFORME      Property_description_EN présente | Attribut:Regulated by
CONFORME      aucune erreur _ERRC | Attribut:Regulated by
== Strate : valeur aquatique, vérification qui tranche par le rendu ==
INFO          _PVAL compte 8 valeurs, aquatique présente
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_txt'] | Attribut:Forest garden layer
CONFORME      aquatique acceptée au rendu
CONFORME      canopée toujours acceptée
== Vocabulaire des organes végétaux ==
CONFORME      _INST ['Organe_végétal#14##'] | Organe fleur
CONFORME      libellés [('fleur', 'fr'), ('flower', 'en')] | Organe fleur
CONFORME      aucun autre fait [] | Organe fleur
CONFORME      _INST ['Organe_végétal#14##'] | Organe jeune pousse
CONFORME      libellés [('jeune pousse', 'fr'), ('young shoot', 'en')] | Organe jeune pousse
CONFORME      aucun autre fait [] | Organe jeune pousse
== Page de la règle ==
CONFORME      _INST ['Réglementation#14##']
CONFORME      aucun fait parasite []
CONFORME      la requête de la page répond, sans fiche pour l'instant
== Lot 50 : faits ==
CONFORME      Work_package_number ['50']
CONFORME      Work_package_status ['ouvert']
CONFORME      Work_package_opening_date ['1/2026/12/17']
CONFORME      pages produites : 4
CONFORME      lots recoupés : 5
CONFORME      _INST ['Lot#14##']
CONFORME      aucune erreur _ERRC
CONFORME      le lot 50 figure parmi les lots ouverts : ['Lot 21 — Grandeurs et unités', 'Lot 24 — Adminsys autonome', 'Lot 44 — Mémoire des choix contraints et clôture des travaux', 'Lot 50 - Compléments de la facette végétal']
== Pages modifiées : faits inchangés ==
CONFORME      faits identiques | Facette végétal
CONFORME      faits identiques | Lot 21 — Grandeurs et unités
CONFORME      faits identiques | Lot 31 — Qualification des données et confiance entre pairs
== Catégories, liens vers des pages absentes, erreurs au rendu ==
CONFORME      catégories ['Catégorie:Lot'] | Lot 50 - Compléments de la facette végétal
CONFORME      liens rouges [] | Lot 50 - Compléments de la facette végétal
CONFORME      0 classe error au rendu | Lot 50 - Compléments de la facette végétal
CONFORME      catégories [] | Attribut:Forest garden layer
CONFORME      liens rouges [] | Attribut:Forest garden layer
CONFORME      0 classe error au rendu | Attribut:Forest garden layer
CONFORME      catégories [] | Attribut:Plant late frost damage
CONFORME      liens rouges [] | Attribut:Plant late frost damage
CONFORME      0 classe error au rendu | Attribut:Plant late frost damage
CONFORME      catégories [] | Attribut:Regulated by
CONFORME      liens rouges [] | Attribut:Regulated by
CONFORME      0 classe error au rendu | Attribut:Regulated by
CONFORME      catégories [] | Modèle:Plant organ
CONFORME      liens rouges [] | Modèle:Plant organ
CONFORME      catégories [] | Catégorie:Organe végétal
CONFORME      liens rouges [] | Catégorie:Organe végétal
CONFORME      0 classe error au rendu | Catégorie:Organe végétal
CONFORME      catégories ['Catégorie:Organe végétal'] | Organe fleur
CONFORME      liens rouges [] | Organe fleur
CONFORME      0 classe error au rendu | Organe fleur
CONFORME      catégories ['Catégorie:Organe végétal'] | Organe jeune pousse
CONFORME      liens rouges [] | Organe jeune pousse
CONFORME      0 classe error au rendu | Organe jeune pousse
CONFORME      catégories [] | Catégorie:Réglementation
CONFORME      liens rouges [] | Catégorie:Réglementation
CONFORME      0 classe error au rendu | Catégorie:Réglementation
CONFORME      catégories ['Catégorie:Réglementation'] | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      liens rouges [] | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      0 classe error au rendu | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      catégories ['Catégorie:Modèles de documentation', 'Catégorie:Pages avec des liens de fichiers brisés'] | Modèle:Organic facet plant
CONFORME      liens rouges ['Modèle:Organic facet plant/doc'] | Modèle:Organic facet plant
CONFORME      catégories [] | Formulaire:Organic item/bloc facette végétal
CONFORME      liens rouges [] | Formulaire:Organic item/bloc facette végétal
CONFORME      catégories ['Catégorie:Facette'] | Facette végétal
CONFORME      liens rouges [] | Facette végétal
CONFORME      0 classe error au rendu | Facette végétal
CONFORME      catégories ['Catégorie:Lot'] | Lot 21 — Grandeurs et unités
CONFORME      liens rouges [] | Lot 21 — Grandeurs et unités
CONFORME      0 classe error au rendu | Lot 21 — Grandeurs et unités
CONFORME      catégories ['Catégorie:Lot'] | Lot 31 — Qualification des données et confiance entre pairs
CONFORME      liens rouges [] | Lot 31 — Qualification des données et confiance entre pairs
CONFORME      0 classe error au rendu | Lot 31 — Qualification des données et confiance entre pairs
== Modèle de la facette : rendu d'essai avec les deux propriétés ==
CONFORME      libellé des gelées
CONFORME      libellé de la réglementation
CONFORME      lien vers Organe fleur
CONFORME      lien vers Organe jeune pousse
CONFORME      lien vers la règle
CONFORME      aucun avertissement ni erreur au rendu
== Formulaire : champs servis ==
CONFORME      champ des gelées tardives
CONFORME      champ de la réglementation
CONFORME      case aquatique de la strate
== Fiches de plantes qui appellent le modèle de la facette ==
ATTENDRE      31 fiches pas encore retraitées depuis 2026-12-17T12:05:45Z
== Bilan ==
ATTENDRE
```

### Mode `apres`, relance 1 sur 3 (code 0) — la vérification qui tranche

```
== Pages écrites : texte en ligne comparé au fichier livré ==
IDENTIQUE     révision 1831, départ création | Lot 50 - Compléments de la facette végétal
IDENTIQUE     révision 1832, départ 420 | Attribut:Forest garden layer
IDENTIQUE     révision 1833, départ création | Attribut:Plant late frost damage
IDENTIQUE     révision 1834, départ création | Attribut:Regulated by
IDENTIQUE     révision 1835, départ création | Modèle:Plant organ
IDENTIQUE     révision 1836, départ création | Catégorie:Organe végétal
IDENTIQUE     révision 1837, départ création | Organe fleur
IDENTIQUE     révision 1838, départ création | Organe jeune pousse
IDENTIQUE     révision 1839, départ création | Catégorie:Réglementation
IDENTIQUE     révision 1840, départ création | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
IDENTIQUE     révision 1841, départ 764 | Modèle:Organic facet plant
IDENTIQUE     révision 1842, départ 421 | Formulaire:Organic item/bloc facette végétal
IDENTIQUE     révision 1843, départ 728 | Facette végétal
IDENTIQUE     révision 1844, départ 1785 | Lot 21 — Grandeurs et unités
IDENTIQUE     révision 1845, départ 1791 | Lot 31 — Qualification des données et confiance entre pairs
== Propriétés neuves : faits ==
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Plant late frost damage
CONFORME      Property_cardinality ['multiple'] | Attribut:Plant late frost damage
CONFORME      Property_domain ['Organic_item#14##'] | Attribut:Plant late frost damage
CONFORME      Property_range ['Organe végétal'] | Attribut:Plant late frost damage
CONFORME      Property_description_FR présente | Attribut:Plant late frost damage
CONFORME      Property_description_EN présente | Attribut:Plant late frost damage
CONFORME      aucune erreur _ERRC | Attribut:Plant late frost damage
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_wpg'] | Attribut:Regulated by
CONFORME      Property_cardinality ['multiple'] | Attribut:Regulated by
CONFORME      Property_domain ['Organic_item#14##'] | Attribut:Regulated by
CONFORME      Property_range ['Réglementation'] | Attribut:Regulated by
CONFORME      Property_description_FR présente | Attribut:Regulated by
CONFORME      Property_description_EN présente | Attribut:Regulated by
CONFORME      aucune erreur _ERRC | Attribut:Regulated by
== Strate : valeur aquatique, vérification qui tranche par le rendu ==
INFO          _PVAL compte 8 valeurs, aquatique présente
CONFORME      _TYPE ['http://semantic-mediawiki.org/swivt/1.0#_txt'] | Attribut:Forest garden layer
CONFORME      aquatique acceptée au rendu
CONFORME      canopée toujours acceptée
== Vocabulaire des organes végétaux ==
CONFORME      _INST ['Organe_végétal#14##'] | Organe fleur
CONFORME      libellés [('fleur', 'fr'), ('flower', 'en')] | Organe fleur
CONFORME      aucun autre fait [] | Organe fleur
CONFORME      _INST ['Organe_végétal#14##'] | Organe jeune pousse
CONFORME      libellés [('jeune pousse', 'fr'), ('young shoot', 'en')] | Organe jeune pousse
CONFORME      aucun autre fait [] | Organe jeune pousse
== Page de la règle ==
CONFORME      _INST ['Réglementation#14##']
CONFORME      aucun fait parasite []
CONFORME      la requête de la page répond, sans fiche pour l'instant
== Lot 50 : faits ==
CONFORME      Work_package_number ['50']
CONFORME      Work_package_status ['ouvert']
CONFORME      Work_package_opening_date ['1/2026/12/17']
CONFORME      pages produites : 4
CONFORME      lots recoupés : 5
CONFORME      _INST ['Lot#14##']
CONFORME      aucune erreur _ERRC
CONFORME      le lot 50 figure parmi les lots ouverts : ['Lot 21 — Grandeurs et unités', 'Lot 24 — Adminsys autonome', 'Lot 44 — Mémoire des choix contraints et clôture des travaux', 'Lot 50 - Compléments de la facette végétal']
== Pages modifiées : faits inchangés ==
CONFORME      faits identiques | Facette végétal
CONFORME      faits identiques | Lot 21 — Grandeurs et unités
CONFORME      faits identiques | Lot 31 — Qualification des données et confiance entre pairs
== Catégories, liens vers des pages absentes, erreurs au rendu ==
CONFORME      catégories ['Catégorie:Lot'] | Lot 50 - Compléments de la facette végétal
CONFORME      liens rouges [] | Lot 50 - Compléments de la facette végétal
CONFORME      0 classe error au rendu | Lot 50 - Compléments de la facette végétal
CONFORME      catégories [] | Attribut:Forest garden layer
CONFORME      liens rouges [] | Attribut:Forest garden layer
CONFORME      0 classe error au rendu | Attribut:Forest garden layer
CONFORME      catégories [] | Attribut:Plant late frost damage
CONFORME      liens rouges [] | Attribut:Plant late frost damage
CONFORME      0 classe error au rendu | Attribut:Plant late frost damage
CONFORME      catégories [] | Attribut:Regulated by
CONFORME      liens rouges [] | Attribut:Regulated by
CONFORME      0 classe error au rendu | Attribut:Regulated by
CONFORME      catégories [] | Modèle:Plant organ
CONFORME      liens rouges [] | Modèle:Plant organ
CONFORME      catégories [] | Catégorie:Organe végétal
CONFORME      liens rouges [] | Catégorie:Organe végétal
CONFORME      0 classe error au rendu | Catégorie:Organe végétal
CONFORME      catégories ['Catégorie:Organe végétal'] | Organe fleur
CONFORME      liens rouges [] | Organe fleur
CONFORME      0 classe error au rendu | Organe fleur
CONFORME      catégories ['Catégorie:Organe végétal'] | Organe jeune pousse
CONFORME      liens rouges [] | Organe jeune pousse
CONFORME      0 classe error au rendu | Organe jeune pousse
CONFORME      catégories [] | Catégorie:Réglementation
CONFORME      liens rouges [] | Catégorie:Réglementation
CONFORME      0 classe error au rendu | Catégorie:Réglementation
CONFORME      catégories ['Catégorie:Réglementation'] | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      liens rouges [] | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      0 classe error au rendu | Liste des espèces exotiques envahissantes préoccupantes pour l'Union
CONFORME      catégories ['Catégorie:Modèles de documentation', 'Catégorie:Pages avec des liens de fichiers brisés'] | Modèle:Organic facet plant
CONFORME      liens rouges ['Modèle:Organic facet plant/doc'] | Modèle:Organic facet plant
CONFORME      catégories [] | Formulaire:Organic item/bloc facette végétal
CONFORME      liens rouges [] | Formulaire:Organic item/bloc facette végétal
CONFORME      catégories ['Catégorie:Facette'] | Facette végétal
CONFORME      liens rouges [] | Facette végétal
CONFORME      0 classe error au rendu | Facette végétal
CONFORME      catégories ['Catégorie:Lot'] | Lot 21 — Grandeurs et unités
CONFORME      liens rouges [] | Lot 21 — Grandeurs et unités
CONFORME      0 classe error au rendu | Lot 21 — Grandeurs et unités
CONFORME      catégories ['Catégorie:Lot'] | Lot 31 — Qualification des données et confiance entre pairs
CONFORME      liens rouges [] | Lot 31 — Qualification des données et confiance entre pairs
CONFORME      0 classe error au rendu | Lot 31 — Qualification des données et confiance entre pairs
== Modèle de la facette : rendu d'essai avec les deux propriétés ==
CONFORME      libellé des gelées
CONFORME      libellé de la réglementation
CONFORME      lien vers Organe fleur
CONFORME      lien vers Organe jeune pousse
CONFORME      lien vers la règle
CONFORME      aucun avertissement ni erreur au rendu
== Formulaire : champs servis ==
CONFORME      champ des gelées tardives
CONFORME      champ de la réglementation
CONFORME      case aquatique de la strate
== Fiches de plantes qui appellent le modèle de la facette ==
CONFORME      31 fiches retraitées après 2026-12-17T12:05:45Z
CONFORME      faits inchangés sur les 31 fiches ; changées : []
== Bilan ==
CONFORME
```

## P5. Attentes de la file de travaux

Après le premier passage de la barrière, `bin/wiki-wait-jobs.sh` (code 2) :

```
essai 1 : jobs=25
essai 2 : jobs=25
essai 3 : jobs=25
essai 4 : jobs=25
essai 5 : jobs=25
FILE FIGEE a 25 travaux — inutile d'attendre davantage
```

Après le premier passage du mode `apres`, `bin/wiki-wait-jobs.sh 20 15`
(code 0) :

```
essai 1 : jobs=14
essai 2 : jobs=14
essai 3 : jobs=14
essai 4 : jobs=14
essai 5 : jobs=0
FILE VIDE
```

## P6. Suppression de la branche de livraison

```
$ git ls-remote origin refs/heads/livraison/lot-50
0f85b06367dfdaa4c5b90cfbf739ad72240ab375	refs/heads/livraison/lot-50
$ git push origin --delete livraison/lot-50
fatal: --negotiate-only needs one or more --negotiation-tip=*
warning: push negotiation failed; proceeding anyway with push
error: RPC failed; HTTP 403 curl 22 The requested URL returned error: 403
send-pack: unexpected disconnect while reading sideband packet
fatal: the remote end hung up unexpectedly
Everything up-to-date
(code de sortie 1)
```

## P7. État de départ des pages modifiées, relevé par le mode `avant`

Lu dans `pages/lot-50/etat-avant.json` : révision, catégories, liens vers
des pages absentes, nombre de classes `error` au rendu (`None` pour les
espaces sans faits).

```
Attribut:Forest garden layer | 420 | [] | [] | 0
Modèle:Organic facet plant | 764 | ['Catégorie:Modèles de documentation', 'Catégorie:Pages avec des liens de fichiers brisés'] | ['Modèle:Organic facet plant/doc'] | None
Formulaire:Organic item/bloc facette végétal | 421 | [] | [] | None
Facette végétal | 728 | ['Catégorie:Facette'] | [] | 0
Lot 21 — Grandeurs et unités | 1785 | ['Catégorie:Lot'] | [] | 0
Lot 31 — Qualification des données et confiance entre pairs | 1791 | ['Catégorie:Lot'] | [] | 0
```
