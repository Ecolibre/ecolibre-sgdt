# Lot 50 - Rapport de fin de la conversation

Résultat : le lot 50 a créé sur le wiki les propriétés végétales que demandait le tableur des plantes du jardin-forêt. Il est livré et clos le 17 décembre 2026 par la consigne qui verse ce rapport. La saisie des plantes devient le lot 51.

Contradictions avec le wiki relevées pendant le fil, toutes traitées par cette clôture :

- le titre du lot 50, au tiret simple, contredisait la règle du lot 41, qui gardait le tiret cadratin aux pages neuves : Cyril a tranché pour le tiret simple (point 10) ;
- la page du lot 50 attribuait `Edible_parts` à une décision du lot 8, qui n'en parle pas ;
- la page du lot 21 disait le besoin en froid "hors du SI", alors que l'heure est admise avec le SI ; ce sont les unités de froid des modèles de calcul qui en sortent ;
- deux comptes, l'un sur la page du lot 50, l'autre sur celle du lot 21, étaient justes mais incomplets : le noyer compte à la fois pour les fleurs et pour les jeunes pousses, et le néflier du Japon porte deux des trois minimums pour fructifier ;
- l'onglet Critères du tableur annonçait "à créer" des propriétés créées depuis, et citait `Pollination_type`, qui n'existe pas.

## 1. La conversation

Conversation claude.ai du projet Wiki Ecolibre data, menée par l'architecte du 14 au 17 décembre 2026. Son titre n'a pas pu être relevé depuis la conversation elle-même. Elle commence par le message du 14 décembre 2026 où Cyril apporte le tableur "Plantes jardin-forêt (chaîne permacultureetc)" et demande d'en verser les propriétés sur le wiki.

Lots touchés : 50 (créé, livré et clos, au régime court), 51 (créé à la clôture), 21 et 31 (paragraphes ajoutés, rang dans l'ordre des travaux), 41 (décision sur le séparateur des titres). Autres pages du wiki : Gestion des lots, Récapitulatif technique, Limites connues. Dans le dépôt : `methode-de-travail.md` et `CLAUDE.md`.

Le fil a été résumé une fois, le 17 décembre 2026, pendant la préparation de la clôture. Ce rapport ne s'appuie pas sur ce résumé : chaque réponse de l'architecte était écrite dans un fichier de l'espace de travail avant d'être envoyée, et les points 1 à 12 sont repris de ces fichiers. Les messages de Cyril sont cités ci-dessous en entier, sauf l'adresse du tableur.

Messages de Cyril, dans l'ordre :

- 14 décembre 2026 : "Dans la conversation récapitulatif des plantes en permaculture, j'ai fait faire un tableur ( [adresse du tableur] ) avec toute une liste de plantes et toute une liste de propriétés. Certaines existent déjà sur le wiki. L'idée étant de rajouter les nouvelles. Commençons d'abord par les propriétés, on remplira les plantes plus tard. Je te laisse choisir si cela constitue un nouveau lot ou si on le fait là maintenant"
- 17 décembre 2026 : "OK pour 1 à 6 / 7 J'autorise cette conversation à ajouter le dépôt Ecolibre/ecolibre-sgdt à sa session, avec le droit d'y pousser une branche livraison/ pour le lot 50. / On peut ajouter la strate aquatique, j'aurai d'autre plantes de ce type"
- 17 décembre 2026 : la ligne finale de l'exécuteur pour la tâche 1 (rapport, commit c39482a, poussée, questions A, B et C), puis "9 : ok je te suis sur l'ordre que tu proposes. Pas d'urgence à avancer un sujet plus tôt qu'un autre"
- 17 décembre 2026 : "10 tiret simple ok. Gardons en mémoire de modifier les pages existantes / 11 ok / 12 ok vas y"

## 2. La table des points

| N° | Étiquette, enjeu | Objet | Ce qu'il est devenu |
|---|---|---|---|
| 1 | VALIDATION, moyen | Un nouveau lot, le 50, mené au régime court | Accepté le 17 décembre 2026. Page du lot 50, "Ce qui est déjà tranché". |
| 2 | INFO, faible | Les usages ne sont pas une propriété ; onze critères sur quinze existaient | Page du lot 50, "Ce qui est déjà tranché" ; attribution au lot 8 corrigée à la clôture. |
| 3 | VALIDATION, moyen | Minimum pour fructifier et besoin en froid attendent le lot 21 | Accepté. Page du lot 21, "Points ouverts" ; page du lot 50, "Ce qui est écarté". |
| 4 | VALIDATION, moyen | Gelées tardives : ce que le gel abîme | Accepté. `Attribut:Plant late frost damage`, `Modèle:Plant organ`, `Catégorie:Organe végétal`, `Organe fleur`, `Organe jeune pousse` ; modèle et formulaire de la facette végétal. |
| 5 | VALIDATION, faible | Réglementation : un lien vers la règle | Accepté. `Attribut:Regulated by`, `Catégorie:Réglementation`, `Liste des espèces exotiques envahissantes préoccupantes pour l'Union`. |
| 6 | ARBITRAGE, fort | Avant de remplir les plantes : les avis chiffrés et leurs sources | Tranché le 17 décembre 2026 comme proposé. Pages des lots 50, 21 et 31 ; lot 51. |
| 7 | FAIT, faible | D'où lancer la consigne du lot 50 | Le téléphone, avec l'autorisation écrite de Cyril : voie de la branche `livraison/`. |
| 8 | FAIT, moyen | Lancer la consigne de la tâche 1 | Exécutée le 17 décembre 2026 : `travaux/lot-50-tache1-proprietes.md`, commit c39482a. |
| 9 | ARBITRAGE, faible | Rang des lots 21 et 31 dans l'ordre des travaux | Option a), rangs 5 et 6. Gestion des lots ; page du lot 50. |
| 10 | ARBITRAGE, moyen | Le séparateur des titres de pages neuves | Tiret simple entouré d'espaces ; les pages existantes seront renommées. Page du lot 41, Récapitulatif technique, `CLAUDE.md`. |
| 11 | VALIDATION, faible | Les branches `livraison/` restent après usage | Accepté. `methode-de-travail.md`, `CLAUDE.md`. |
| 12 | ARBITRAGE, faible | L'onglet Critères du tableur suit le wiki | Accepté ; huit cases corrigées le 17 décembre 2026, tableur à sa révision 32. |
| 13 | FAIT | Consigne de clôture | Cette consigne ; son rapport d'exécution est `travaux/lot-50-cloture.md`. |

Hors numérotation : l'ajout de la strate aquatique, demandé par Cyril dans sa réponse aux points 1 à 7. `Attribut:Forest garden layer`, formulaire de la facette, page du lot 50.

## 3. Les arbitrages

- Point 6, 17 décembre 2026 : les fiches des plantes se versent sans leurs valeurs chiffrées, et le tableur devient le cas d'essai des lots 21 et 31. Motif : le tableur tient 251 avis de rusticité sur 145 plantes, sourcés et datés, et ils divergent pour 51 plantes, ce qu'une valeur unique par plante effacerait.
- Strate aquatique, 17 décembre 2026 : ajoutée à la liste fermée de `Forest_garden_layer`. Motif donné par Cyril : "j'aurai d'autre plantes de ce type". Elle renverse une décision mineure de l'architecte, qui la renvoyait à la saisie des plantes.
- Point 7, 17 décembre 2026 : la consigne de la tâche 1 se lance depuis le téléphone, par une branche `livraison/` du dépôt, sur autorisation écrite de Cyril. Motif : c'est la seule voie qui permet une consigne livrée en fichiers dans une session cloud.
- Point 9, 17 décembre 2026 : les lots 21 puis 31 aux rangs 5 et 6, devant les deux cahiers des charges. Motif : la saisie des plantes est la seule saisie en nombre prête, et seuls ces deux lots bloquent ses valeurs chiffrées ; aucun des deux cahiers des charges n'a d'échéance. Cyril ajoute : "Pas d'urgence à avancer un sujet plus tôt qu'un autre".
- Point 10, 17 décembre 2026 : le tiret simple entouré d'espaces sépare les parties d'un titre de page neuve. Motifs : un titre au tiret simple se retrouve en tapant, ce qui est l'objet du lot 41 ; une page créée d'emblée au caractère retenu n'aura jamais à être renommée ; la consigne permanente de Cyril sur les caractères le demandait. Cyril ajoute : "Gardons en mémoire de modifier les pages existantes."
- Point 12, 17 décembre 2026 : l'onglet Critères du tableur est corrigé pour suivre le wiki. Motif : il servira de guide à la saisie des plantes.

Validations acceptées par une réponse expresse : points 1 à 5 ("OK pour 1 à 6"), point 11 ("11 ok").

## 4. Les points appliqués par défaut

Aucun : chaque point a reçu une réponse.

## 5. Les décisions mineures

- Les seuils de froid de l'onglet Terrain ne deviennent pas des propriétés de lieu : ce sont des températures, qui suivront le lot 21.
- Les colonnes de liens vers des passages de vidéos n'appellent pas de propriété : elles iront dans `Documentation_source` à la saisie des plantes.
- Les colonnes calculées du tableur ne deviennent pas des propriétés : ce sont des calculs, à refaire par requête une fois les valeurs versées.
- La strate aquatique était renvoyée à la saisie des plantes : décision renversée par Cyril le 17 décembre 2026.
- Le titre du lot 50 au tiret simple : une erreur, la règle du lot 41 n'ayant pas été lue avant la création ; régularisée par le point 10.
- Le vocabulaire des organes a son propre modèle, `Plant organ`, calqué sur celui des rôles de caractéristique.
- Les deux nouveaux champs du formulaire sont des listes à jetons, comme celui des variétés pollinisatrices.
- Les pages de règle n'ont pas de libellés par langue : ce sont des textes officiels nommés par leur titre.
- La page du lot ne nomme pas les deux praticiens dont viennent les avis.
- Les remarques 4 à 7 de l'exécuteur sur les textes de la tâche 1 sont justes, et la clôture corrige les quatre passages.
- Le lot 31 monte seul au 6e rang ; le lot 42 reste dans "Viennent ensuite", la page du lot 31 disant qu'ils se cadrent ensemble.
- La saisie des plantes devient le lot 51, à l'état identifié, comme le veut la procédure de clôture d'un lot pour tout travail qui n'appartient à aucun lot. Elle n'entre pas dans l'ordre des travaux, où un lot né d'une clôture n'entre que sur décision de Cyril. La réponse précédente de l'architecte l'annonçait en marge de l'ordre et sans lot : corrigé.
- L'icône absente du modèle Documentation va aux Limites connues, sans correction du modèle, qui est en service.
- La règle des titres neufs va aussi au Récapitulatif technique, que la réponse au point 10 laissait au lot 41 : la procédure de clôture d'une conversation y range toute convention de nommage. Cela achève la première tâche du lot 41, retirée de la marge de l'ordre des travaux.

## 6. Les idées écartées

- Deux propriétés de type Number pour le minimum de fructification et le besoin en froid, 17 décembre 2026 : elles seraient à vider dès la livraison du lot 21, pour quatre valeurs en tout.
- Un oui ou non pour les gelées tardives, 17 décembre 2026 : il perdrait l'organe touché, que les sources donnent.
- Un texte libre pour les gelées tardives ou pour la réglementation, 17 décembre 2026 : contraire à la règle du lot 19 pour un vocabulaire nouveau, et impropre à demander la liste des plantes visées par une règle.
- Une propriété d'usages : déjà écartée par le lot 8 le 11 août 2026, sous le nom `Potential_use`, parce que les usages sont des fonctions, qui ont leur arbre.
- Des propriétés pour les colonnes calculées et pour les colonnes de liens du tableur, 17 décembre 2026 : voir les décisions mineures.
- Des propriétés de lieu pour les seuils de froid d'un terrain, 17 décembre 2026 : ce sont des températures, qui suivront le lot 21.
- Verser tout de suite l'avis le plus prudent de chaque plante, avec ses sources dans `Documentation_source`, puis reprendre après le lot 31 ; ou tout attendre. 17 décembre 2026, point 6 : la première option efface les divergences, la seconde retarde des fiches qui n'ont pas besoin des valeurs.
- Le lot 31 juste après le lot 21, qui aurait gardé son rang. 17 décembre 2026, point 9 : la lecture la plus étroite de l'accord de Cyril, qui laissait les cahiers des charges devant sans motif.
- Garder le tiret cadratin aux pages neuves jusqu'au lot 41. 17 décembre 2026, point 10 : la règle de Cyril sur les caractères et l'objet même du lot 41 vont contre.
- Renommer le lot 50 au tiret cadratin, 17 décembre 2026 : la règle du lot 41 interdisait tout renommage avant lui, et le point 10 a rendu le titre conforme.
- Faire supprimer chaque branche `livraison/` par l'exécuteur, 17 décembre 2026 : une session cloud ne le peut pas (refus HTTP 403).

## 7. Ce qui a été vérifié, et comment ; ce qui n'a pas pu l'être

Vérifié :

- Les quinze écritures de la tâche 1 : identiques aux fichiers livrés, par `bin/wiki-verify.sh` et le mode `apres` du contrôle, puis par une relecture indépendante de l'architecte le 17 décembre 2026. Elle a porté sur le texte en ligne, les faits des deux propriétés, leur type résolu (`_wpg`, avec un témoin rendu en `_txt`), la valeur aquatique acceptée à un rendu sans écriture, un rendu d'essai du modèle de la facette, les deux champs présents sur la page de saisie de Paulownia, la requête de la page de la règle, les catégories et les liens.
- Les références du droit de l'Union, lues sur EUR-Lex avant l'écriture de la page de la liste : règlement (UE) 1143/2014, articles 4, 7 et 8 ; règlement d'exécution (UE) 2016/1141.
- Les huit cases de l'onglet Critères, relues après écriture, à la révision 32 du tableur.
- L'icône absente du modèle Documentation, mesurée par l'API le 17 décembre 2026 : catégorie de suivi des liens de fichiers brisés, pages qui appellent le modèle, page du fichier.
- Les textes de la clôture : construits par remplacement exact sur les pages en ligne, puis rendus sans écriture le 17 décembre 2026, sans erreur ni lien vers une page absente, hors le lot 51, que la clôture crée avant d'écrire le lot 50.

Non vérifié :

- La valeur aquatique n'a été éprouvée que par un rendu sans écriture : aucun item réel ne la porte encore. Selon `CLAUDE.md`, la vérification qui fait foi est l'enregistrement d'un item réel.
- Aucune fiche ne porte encore `Plant_late_frost_damage` ni `Regulated_by` : les champs du formulaire ont été vus sur la page de saisie, jamais employés.
- La présence de la page "Open Source Hardware-Oriented Product Data Management System" dans la catégorie des liens de fichiers brisés n'a pas été examinée.
- L'architecte n'a fait qu'une tentative de suppression de la branche `livraison/lot-50`.

## 8. Ce qui n'appartient à aucun lot, et où cela va

- L'icône absente du modèle Documentation : Limites connues, entrée 81.
- La règle complète de la voie `livraison/` : `methode-de-travail.md`, section "La consigne livrée en fichiers", et `CLAUDE.md`, sections "Les fichiers fournis" et "Garde-fous d'exécution (dépôt git)".
- La règle des titres de pages neuves : la décision sur la page du lot 41, la convention au Récapitulatif technique, la règle d'exécution dans `CLAUDE.md`.
- La saisie des plantes : le lot 51, créé à cette clôture.
- L'onglet Critères du tableur : corrigé dans le tableur, hors du wiki.

## 9. L'effet sur le cahier des charges

Aucun chapitre écrit ne bouge. Le modèle de référence, chapitre à écrire, devra porter la relation de réglementation (une page par règle, valable pour tout type d'item), le vocabulaire des organes végétaux et la valeur aquatique de la strate. L'exigence que le tableur met en lumière, plusieurs avis sourcés, datés et divergents pour une même grandeur d'un même item, relève des lots 21 et 31 et des chapitres qu'ils nourriront.

## 10. Le relevé pour la suite

- La saisie des plantes : lot 51, identifié. Il n'entre dans l'ordre des travaux que sur décision de Cyril.
- Le mécanisme des valeurs chiffrées, avec le tableur pour cas d'essai, et les deux besoins venus des plantes : lot 21, au 5e rang.
- La provenance des avis, et la manière de citer une source qui est une personne : lot 31, au 6e rang, avec le lot 51.
- Le renommage des pages existantes au tiret cadratin, les autres caractères concernés et le sort des redirections : lot 41.
- La reprise des vocabulaires existants, dont celui des parties comestibles vers les organes végétaux : lot 19.
- La correction du modèle Documentation, sur accord de Cyril : sans lot, consignée aux Limites connues, entrée 81.
- La conversation "Wiki Ecolibre : espace de données" attend encore la réponse à son point 12, que le point 10 de celle-ci a tranché, et prévoyait le numéro 50, pris depuis : l'architecte remet à Cyril, après la clôture, un texte à lui coller.
- Le tableur sert aussi le terrain de Cerzat, suivi par le projet transverse : l'architecte remet à Cyril, après la clôture, un texte pour la conversation d'interface "État des lieux du projet pour coordination transverse".

## 11. Le texte d'amorçage

Aucun : aucune conversation ne relaie celle-ci, et le lot 50 se clôt avec elle.
