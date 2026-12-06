# Vérifications de cette adaptation

Vérifications exécutées le 6 décembre 2026 avec Java 21.

- `.\mvnw.cmd -B -ntp test` : succès ; 1 test, 0 échec, 0 erreur.
- Cohérence des chemins et des packages Java : succès (16 fichiers).
- Validation XML du POM, liens locaux Markdown et `git diff --check` : succès.
- Maven Wrapper et ses avis de tiers : inchangés.

Adaptations : espace de noms `io.github.abdoheddaya`, coordonnées Maven et liens du dépôt, README neutre, nom de démonstration neutralisé. Les captures historiques sont omises de la version courante pour ne pas republier d'informations personnelles. Le code métier et l'historique d'origine sont conservés.

Le dépôt de destination ne présentait aucune référence Git avant l'import. Aucune licence de projet n'a été trouvée ; aucune nouvelle licence n'a été ajoutée. La publication repose sur l'autorisation déclarée par le responsable du dépôt.
