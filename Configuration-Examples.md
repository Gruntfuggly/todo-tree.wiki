# Regexs for various languages

If you are modifying the settings directly in `settings.json` you'll need to escape the backslashes, as shown in these examples. If you are using the setting GUI, you only need one backslash.

## JavaDoc 

`"todo-tree.regex.regex": "(//|#|<!--|/\\*|^\\s*\\*)\\s*($TAGS)"`

It will match
- `//`
- `#`
- `<!--`
- `/*`, 
- `* `(for JSDoc)

Also works with JS, BASH, PHP, HTML, CSS, MD, JSON, XML.

## Ocaml (and other ML languages using `(* comment *)` style comments)

`"todo-tree.regex.regex": "(//|#|<!--|;|/\\*|^|\\(\\*)\\s*($TAGS)"`

## PQSL

`"todo-tree.regex.regex": "(//|#|<!--|;|/\\*|^|\\(\\*|--)\\s*($TAGS)"`

## PHP

To match standard `@todo` tags:

```
"todo-tree.regex.regex": "(//|#|<!--|;|/?\\*|^)\\s*($TAGS)",
"todo-tree.general.tags": [
    "@todo",
    "TODO",
    "FIXME"
  ]
```

## PUG and BAT files

PUG comments: `//- TODO: Example TODO`

BAT comments: `REM TODO: Another example`

`"todo-tree.regex.regex": "(//|//-|#|<!--|;|REM|/\\*|^)\\s*($TAGS)"`

# Mulitline regexs

These get quite complex, so you can try the following to see if they work for you...

```
"todo-tree.regex.regex": "(?:(?://|#|<!--|;|/\\*\\*?|\\*)\\s*($TAGS)|^\\s*- \\[ \\])"
```

```
"todo-tree.regex.regex": "((//|#|;|\\*)[ ]*($TAGS)[^\\n]*)|(/\\*(\\*?\\s*)*($TAGS)(.|\\n|\\r)*?\\*/)|(<!--\\s*($TAGS)(.|\\n|\\r)*?-->)"
```

```
"todo-tree.regex.regex": "((//|#|;)[ ]*($TAGS)[^\\n]*)|(/\\*(\\*?\\s*)*($TAGS)(.|\\n|\\r)*?\\*/)|(<!--\\s*($TAGS)(.|\\n|\\r)*?-->)"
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