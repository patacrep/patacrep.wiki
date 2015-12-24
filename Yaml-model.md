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
  template: STRING

chords: # Options relatives aux accords
  diagramreminder : CHOICE[important, none, all] (anciennement importantdiagramonly)
  diagrampage : BOOLEAN Montrer la page d'accords
  repeatchords: BOOLEAN
  lilypond: BOOLEAN
  instruments: CHOICE[guitar, ukulele]
  show: BOOLEAN (anciennement booktype=chorded ou booktype=lyrics)
  notation: CHOICE[alphascale, solfedge]

authors : # Comment sont analysés les auteurs
  separators: LISTE
  ignore: LISTE
  by: LISTE

titles : # Comment sont analysés les titres
  prefix: LISTE

template: # Des choses spécifiques aux templates
  default.tex:
    title: STRING
    author: STRING
    classoptions: STRING

  patacrep.tex:
    color: # Des couleurs
      songlink: STRING
      hyperlink: STRING
    bgcolor:
      songnumber: STRING
      note: STRING
      index: STRING

    #Configuration de la page de garde
    subtitle: STRING
    version: STRING
    url: STRING
    email: STRING
    picture: STRING
    picturecopyright: STRING
    footer: STRING
```