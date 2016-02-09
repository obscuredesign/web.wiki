# A place for ideas

## Simplify user management
 * minimum for github account support
 * ideally single table
 * roles/permissions as flag enum

## Enhance Article by PreprocessorAQM and PostprocessorAQM
 * they should confront to some interface TODO
 * generic and composable GithubMarkdownPostprocessor < LinkUnfoldingPostprocessor < EmptyPostprocessor > >
 * lightweight, created and discarded on the fly (no serialization or caching)
