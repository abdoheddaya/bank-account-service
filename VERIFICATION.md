# Vérifications de cette adaptation

Vérifications exécutées le 6 décembre 2026 avec Java 21.

- `.\mvnw.cmd -B -ntp test` : succès ; 1 test, 0 échec, 0 erreur.
- Cohérence des chemins et des packages Java : succès (16 fichiers).
- Validation XML du POM, liens locaux Markdown et `git diff --check` : succès.
- Maven Wrapper et ses avis de tiers : inchangés.

Adaptations : espace de noms `io.github.abdoheddaya`, coordonnées Maven et liens du dépôt, README neutre, nom de démonstration neutralisé. Les captures historiques sont omises de la version courante pour ne pas republier d'informations personnelles. Le code métier est conservé ; l'historique d'origine est sauvegardé sur la branche d'archive.

Le dépôt de destination ne présentait aucune référence Git avant l'import. Aucune licence de projet n'a été trouvée ; aucune nouvelle licence n'a été ajoutée. La publication repose sur l'autorisation déclarée par le responsable du dépôt.

## Nouvel import de main

La branche principale utilise désormais deux nouveaux commits d'import et de documentation. L'ancien historique est intégralement conservé sur [archive/history-before-import-20261206215103](https://github.com/abdoheddaya/bank-account-service/tree/archive/history-before-import-20261206215103), au commit `08dd287138fbe436be90df2b7cb7f9f585a44571`. Ce changement ne modifie pas le code validé ci-dessus et ne réattribue aucun ancien commit.
