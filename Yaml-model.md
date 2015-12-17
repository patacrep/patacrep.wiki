Outils pour convertir du JSON en YAML: http://www.json2yaml.com/

```yaml
content:
  # L'idée est qu'on puisse définir un carnet fonctionnel juste avec cette section
  # (avec des bonnes options par défaut dans les autres sections).
  # je propose d'en faire une section séparée
  # Cf #179: https://github.com/patacrep/patacrep/issues/179

book: 
  lang: STRING
  datadir: LISTE
  encoding: STRING
  pictures: BOOLEAN

chords: # Options relatives aux accords
  diagramreminder : ENUM[important, none, all] (anciennement importantdiagramonly)
  diagrampage : BOOLEAN Montrer la page d'accords
  repeatchords: BOOLEAN
  lilypond: BOOLEAN
  instruments: ENUM[guitar, ukulele]
  show: BOOLEAN (anciennement booktype=chorded ou booktype=lyrics)
  notation: ENUM[alphascale, solfedge]

authors : # Comment sont analysés les auteurs
  separators: LISTE
  ignore: LISTE
  by: LISTE

titles : # Comment sont analysés les titres
  prefix: LISTE

template: # Des choses spécifiques au template
  file: STRING
  latex : # Des choses spécifiques au LaTeX
    classoptions: STRING

  # Peut dépendre fortement du template
  color : # Des couleurs
    songnumber: STRING
    notebg: STRING
    indexbg: STRING

  titlepage : #Configuration de la page de garde
    title: STRING
    author: STRING
    subtitle: STRING
    version: STRING
    url: STRING
    email: STRING
    picture: STRING
    picturecopyright: STRING
    footer: STRING
```