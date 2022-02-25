* [Idiome](https://kotlinlang.org/docs/idioms.html)
* [Scope Functions](https://kotlinlang.org/docs/scope-functions.html)
* [Extensions](https://kotlinlang.org/docs/extensions.html)
  * Extension als Parameter - Beispiel: `T.() -> Unit`

## [Code Documentation](https://kotlinlang.org/docs/kotlin-doc.html)
Kotlins documentation language is KDoc. HTML documentation can be generated from KDoc in source files via the tool Dokka.

To generate the documentation for this project, use the gradle goal `./gradlew dokkaHtml`. This will generate the html sources for the code documentation in the folder build/dokka/html.