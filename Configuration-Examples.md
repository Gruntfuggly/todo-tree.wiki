# Regexs for various languages

## JavaDoc 

`(//|#|<!--|/\\*|^\\s*\\*)\\s*($TAGS)`

It will match
- `//`
- `#`
- `<!--`
- `/*`, 
- `* `(for JSDoc)

Also works with JS, BASH, PHP, HTML, CSS, MD, JSON, XML.

## Ocaml (and other ML languages using `(* comment *)` style comments)

`((//|#|<!--|;|/\*|^|\(\*)\s*($TAGS)`

## PQSL

`((//|#|<!--|;|/\*|^|\(\*|--)\s*($TAGS)`

## PHP

To match standard `@todo` tags:

```
{
    "todo-tree.regex.regex": "((//|#|<!--|;|/?\\*|^)\\s*($TAGS)",
    "todo-tree.general.tags": [
        "@todo",
        "TODO",
        "FIXME"
      ]
}
```

# Globs

A useful exclude globs list:

```
"todo-tree.filtering.excludeGlobs": [
        "**/vendor/**",
        "**/node_modules/**",
        "**/dist/**",
        "**/bower_components/**",
        "**/build/**",
        "**/.vscode/**",
        "**/.github/**",
        "**/_output/**",
        "**/*.min.*",
        "**/*.map"
    ]
```