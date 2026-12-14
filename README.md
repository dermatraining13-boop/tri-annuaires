# Tri des annuaires

Tri des annuaires compare une liste de sites candidats avec un suivi de backlinks existant. Il s’adresse aux indépendants et aux petites équipes qui tiennent leurs listes dans un fichier texte, Markdown ou CSV.

## Utilisation

1. Ouvrir **index.html** dans un navigateur récent.
2. Coller le suivi de backlinks ou importer son fichier.
3. Coller les sites à vérifier, puis cliquer sur **Comparer les domaines**.
4. Télécharger le CSV si besoin.

Le bouton **Charger un exemple** remplit les deux champs avec des domaines de démonstration et affiche le résultat.

## Comparaison

L’outil identifie les liens HTTP ou HTTPS dans le texte et les noms de domaine placés seuls sur une ligne ou dans une cellule. Il ramène les liens au nom d’hôte, retire le préfixe www et conserve les autres sous-domaines. Chaque domaine candidat apparaît une seule fois.

| Statut | Signification |
|---|---|
| Déjà répertorié | Le même domaine apparaît dans le suivi. |
| À vérifier | Le domaine n’apparaît pas dans le texte fourni. |

La comparaison porte sur les deux listes fournies. La présence d’un lien sur un site externe doit être vérifiée séparément. Le code s’exécute dans le navigateur, sans service externe. Le CSV est encodé en UTF-8 et utilise le point-virgule.

## Contribution

Pour proposer une correction, indique le résultat attendu et un exemple de données fictives qui reproduit le problème. Le code et l’interface se trouvent dans **index.html**.

## Licence

[MIT](LICENSE)
