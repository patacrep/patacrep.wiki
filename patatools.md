# Utilisateur

Il dispose des commandes :

- `patatools cache clear SONGBOOK.yml` : Supprime les caches des datadirs utilisés par `SONGBOOK.yml`.
- `patatools convert csg tsg *.csg` : Convertit des chansons entre plusieurs formats.

# Développeur

Je veux créer une commande `foo`, qui affiche `Hello, world!`, suivi des arguments de la commande. Il suffit de créer un fichier `patacrep/tools/foo/__main__.py` (avec un fichier vide `patacrep/tools/foo/__init__.py`) contenant : 

~~~python
import sys

SUBCOMMAND_DESCRIPTION = "Print `Hello, world!`."

def main(args=None):
    if args is None:
        args = sys.argv[1:]
    print("Hello, world!", args)

if __name__ == "__main__":
    main()
~~~

On obtient alors :

~~~sh
$ patatools -h
usage: patatools [-h] [--version] {cache,convert,foo} ...

Miscellaneous tools for patacrep.

optional arguments:
  -h, --help           show this help message and exit
  --version            Show version

Subcommands:
  List of available subcommands.

  {cache,convert,foo}
    cache              Perform operations on cache.
    convert            Convert between song formats
    foo                Print `Hello, world!`.
$ patatools foo bar baz
Hello, world! ['bar', 'baz']
$ python -m patacrep.tools.foo bar baz
Hello, world! ['bar', 'baz']
~~~