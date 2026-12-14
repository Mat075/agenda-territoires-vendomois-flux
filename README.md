# Flux des événements du Territoire Vendômois

Ce dépôt publie les événements à venir annoncés sur les sites publics de trois organismes du Territoire Vendômois. Le flux sert à alimenter le réseau d'agendas OpenAgenda du territoire.

Il est mis à jour automatiquement : chaque jour pour l'Office de Tourisme, chaque lundi pour la Communauté d'agglomération et la Ville de Vendôme.

## Adresses à utiliser

| Contenu | JSON | CSV |
|---|---|---|
| Description du flux et état des sources | [index.json](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/index.json) | |
| Toutes les sources | [tous.json](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/tous.json) | [tous.csv](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/tous.csv) |
| Office de Tourisme du Vendômois | [ot-vendome.json](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/ot-vendome.json) | [ot-vendome.csv](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/ot-vendome.csv) |
| Communauté d'agglomération Territoires Vendômois | [catv.json](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/catv.json) | [catv.csv](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/catv.csv) |
| Ville de Vendôme | [ville-vendome.json](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/ville-vendome.json) | [ville-vendome.csv](https://raw.githubusercontent.com/Mat075/agenda-territoires-vendomois-flux/main/flux/ville-vendome.csv) |

Les CSV sont séparés par des points-virgules et encodés en UTF-8 avec BOM, pour s'ouvrir correctement dans Excel.

## D'où viennent les événements

| Source | Page d'origine | Méthode |
|---|---|---|
| Office de Tourisme du Vendômois | vendome-tourisme.fr, agenda | Lecture des fiches de l'agenda public, lui-même alimenté par Tourinsoft |
| Communauté d'agglomération Territoires Vendômois | territoiresvendomois.fr, événements | Flux RSS officiel du site, complété par la fiche de chaque événement |
| Ville de Vendôme | vendome.eu, événements | Flux RSS officiel du site, complété par la fiche de chaque événement |

Chaque événement porte sa provenance :

- `source_id`, `source_nom`, `source_site` : l'organisme qui publie l'information et sa page agenda ;
- `source_methode` : la manière dont l'information a été obtenue ;
- `url_fiche` : la page de l'événement sur le site d'origine ;
- `date_collecte` : le jour où l'événement a été lu.

Les informations restent sous la responsabilité de l'organisme qui les publie. Une erreur se corrige sur le site d'origine, et la correction apparaît au passage suivant.

## Pour l'intégration

**Agenda de destination.** `agenda_cible_uid` et `agenda_cible_slug` indiquent l'agenda du réseau où intégrer l'événement. Les événements de l'Office de Tourisme vont dans **Vendôme Tourisme** (`vendome-tourisme`, uid 3531706), qui remonte lui-même dans Territoires Vendômois. Les événements de la CATV et de la Ville n'ont pas de destination : ils sont saisis directement dans OpenAgenda et ne sont pas à importer depuis ce flux.

**Horaires.** `creneaux` liste les séances à venir sous la forme `début/fin | début/fin`, en ISO 8601 à l'heure de Paris (par exemple `2027-02-18T20:30:00+01:00/2027-02-18T22:30:00+01:00`), au plus 60 séances sur 400 jours. Chaque séance correspond à une occurrence OpenAgenda. Quand la fiche ne donne que l'heure de début, la fin est fixée deux heures plus tard (au plus tard 23:59) et `horaires_fin_estimee` vaut `oui`. `creneaux` est vide quand la fiche n'indique aucune heure, ou quand une note restreint les horaires (« sauf… », « semaines impaires », « vacances scolaires », « peuvent varier selon la météo »…) : le texte de la fiche est alors dans `horaires`, et les séances sont à saisir à la main.

**Lieux existants.** À chaque passage, le flux lit le jeu de lieux partagé du réseau. Il ne crée aucun lieu et, en cas de doute, n'en choisit aucun :

- `lieu_uid` : lieu OpenAgenda existant à utiliser ;
- `lieu_correspondance` : `nom` (même nom, même code postal et même commune), `nom_proche` (un nom contient l'autre avec un mot distinctif, à moins de 150 m), `plusieurs` (lieux possibles listés dans `lieu_candidats`, en général des doublons restants du jeu de lieux), `aucun` (pas de lieu reconnu : décider à partir de `lieu_nom` et `adresse`).

- `id` est stable d'un passage à l'autre (par exemple `ot-vendome-2627554` ou `catv-arturo-brachetti`). Il permet de créer un événement puis de le mettre à jour sans le dupliquer.
- `empreinte` change quand le contenu de l'événement, son agenda de destination ou son `lieu_uid` change. Un événement dont l'empreinte n'a pas bougé n'a pas besoin d'être réimporté.
- `doublons_possibles` liste les `id` d'autres sources qui annoncent probablement le même événement (même date de début, titre proche). Rien n'est supprimé : la fusion se décide à l'intégration.
- Seuls les événements à venir figurent dans le flux. Un événement qui disparaît du flux est passé ou a été retiré du site d'origine.
- Si une source tombe en panne ou renvoie un volume anormalement bas, son fichier précédent est conservé et `index.json` le signale dans `alertes`.

Les champs sont décrits dans `index.json`, rubrique `champs`.
