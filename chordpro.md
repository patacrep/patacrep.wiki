# Balises utilisées pour le format chordpro

Voici la liste des balises utilisées pour le format chordpro. Les balises cochées sont celles pour lesquelles il y a consensus.

## Metadonnées

- [ ] ``title`` ``t`` ``subtitle`` ``st`` : Titres et sous-titre. La première balise ``title`` (ou ``t``) désigne le titre principal, les autres balises désignent les autres titres (il n'y a alors pas de différences entre titres et sous-titres).
- [x] ``key`` : Tonalité. La tonalité doit être renseignée dans le format [A-G]\([b#][m]), soit par exemple `A` ou `Gbm`. 
- [x] ``tag`` : Étiquette. Utiliser plusieurs fois cette balise pour plusieurs tags.

    > Ou séparer par des `;` ou `,` ? -- oliverpool
- [x] ``lang`` ``language`` Code langue (usuellement 2 lettres) représentant la langue principale de la chanson : ([fr, en, de, es, it, pt](https://github.com/patacrep/patacrep/blob/a2973d2272cee2ba42c5fb42f8436dbbaa9f61e7/patacrep/latex/__init__.py#L15-L21)) [#124](https://github.com/patacrep/patacrep/pull/124)

- [ ] ``album`` ``a`` : Album.
- [x] ``artist`` ``by`` : Artiste. TODO Comment faire pour plusieurs artistes (par exemple, une musique de Jean Boyer chantée par Brassens) ?
  - Plusieurs balises `artist` : ``{artist: Georges Brassens}`` ``{artist: Jean Boyer}``
  - Une balise artiste, interprétée comme le champ `by` de ``\beginsong``, et configurable dans le fichier `.sb` (voir la section [auteur](/patacrep/patacrep-doc/blob/405c25f6c0242424f8967668945790b6c89803ee/song.rst#index)) : ``{artist:Paroles et musique de Jean Boyer, chantée par Brassens…``.
  - Des balises spécifiques : ``{lyrics:Jean Boyer}`` ``{singer:Georges Brassens}``.
  - Autre ?

  > Ma préférence va à la combinaison des deux premières propositions. -- spalax

  > Ok pour les deux premières propositions (soit des balises différentes, soit les artistes sont séparés par de la ponctuation : `,` ou `;`) -- [paternal & oliverpool](https://github.com/patacrep/patadata/issues/19#issuecomment-123645274)

- [ ] ``copyright`` : Champs `copyright` de songs.
- [x] ``cover`` : Image (fichier présent dans le même répertoire que le fichier de chanson).
- [ ] ``vcover`` : Image (fichier présent dans le répertoire `<datadir>/img`, ou relatif à `<datadir>`.
> La balise `cover` couvre les deux das de figure : elle est remplacée par `vcover` par l'interpréteur si nécéssaire -- [paternal & oliverpool](https://github.com/patacrep/patadata/issues/19#issuecomment-125765097)

- [x] ``capo`` : Entier.

## Partition

- [x] ``lilypond`` : Fichier `.ly`. Le chemin doit être relatif à la chanson ou à un datadir [#125](https://github.com/patacrep/patacrep/pull/125)

## Musique


- [x] ``comment`` ``c`` : Équivalent à ``\textnote``
- [x] ``guitar_comment`` ``gc`` : Équivalent à ``\musicnote``
- [x] ``start_of_chorus`` ``soc`` ``end_of_chorus`` ``eoc`` : Refrain
- [x] ``start_of_tab`` ``sot`` ``end_of_tab`` ``eot`` : Tablatures. Ces tablatures sont des tablatures ASCII qui seront rendues dans une police à chasse fixe.
- [x] ``define`` : Définition de diagrammes d'accords
  - Format du diagramme ``<chord> base-fret <base> frets <Low-E> <A> <D> <G> <B> <E>``.
- [x] ``start_of_bridge`` ``sob`` ``end_of_bridge`` ``eob`` : Bridge.

## Spécifique

- [ ] ``columns`` : Nombre de colonnes.
- [ ] ``#`` : Commentaire : les lignes commençant par ce symbole sont ignorées.
- [ ] ``encoding`` : Encodage du fichier (doit être présent dans les X premières lignes). Je ne suis pas vraiment sûr pour celui-là. Ne pas l'utiliser si on accepte les commentaires (point précédent).

    > Plutôt favorable pour utiliser les commentaires, si cela s'avère nécessaire -- [paternal & oliverpool](https://github.com/patacrep/patadata/issues/19#issuecomment-125956342)
- [x] ``meta:<key>`` : Si l'utilisateur (avancé) a défini une nouvelle clef clef au paquet songs, il peut la définir dans ses chansons en utilisant ``{meta:clef:Valeur}`` [#220](https://github.com/patacrep/patacrep/pull/220)

## Ignorée

- [ ] `new_song` `ns` : Commencer une nouvelle chanson. Pour le moment, on n'accepte qu'une chanson par fichier. Donc l'analyseur affiche un warning « Balise ignorée », mais il compile normalement.

## Liens

Voici les pages décrivant les variantes du format utilisées par d'autres logiciels.

- http://tenbyten.com/software/songsgen/help/HtmlHelp/files_reference.htm
- http://www.vromans.org/johan/projects/Chordii/chordpro/index.html
- http://home.online.no/~oeborger/skript/choprodirectives.html
- http://linkesoft.com/songbook/manual.html#chordproformat
- http://linkesoft.com/songbook/chordproformat.html
- http://onsongapp.com/docs/features/formats/chordpro/
- http://www.845tools.com/blog/index.php/2012/10/11/introducing-the-new-chordpro-viewer-in-guitartapp/
- http://www.gillesmaire.com/tiki-index.php?page=chordV