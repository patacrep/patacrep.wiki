# List of versions

* Versions prior to 4.0 are not documented on this wiki. Some information can be found at http://www.patacrep.com.
* [[v4.0.0]]

# Publishing a new version

1. Close relevant bugs
  * Bugs of current milestone
  * Check if no unclassed bug should belong to current milestone.
2. Update documentation (or make sure it is up to date)
3. Update changelog
4. Look for every instance the following items in the repository, and update the relevant ones:
  * previous version number;
  * year of previous version (to update stuff like `Copyright 2012 The Patacrep team`);
  * the word `TODO`.
5. Build and publish packages (tar.gz, Debian/Ubuntu, Windows, etc.). See the [[Packaging]] page for more informations.
6. Update README
  * Installation
  * Look for other outdated information
7. Apply git tag
8. Look for `TODO` in the documentation, and update links to installation packages if necessary.
9. Apply git tag to the documentation.
10. Advertise the new version
