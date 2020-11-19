## [Circular Dependency](https://golang.org/ref/spec#Import_declarations)

In Go, packages are not able to import themselves either directly or indirectly. During a refactor of our file structure, we faced this issue where one package was requiring another package, that package was requiring another, and inturn that package was requiring the original package, which lead to build errors. This is not an issue we had faced in languages we had previously been working within, but once discovered was quickly resolved. 



