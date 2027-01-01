# marcozwyssig/public

Homebrew formulae for the products delivered by [simplon](https://github.com/marcozwyssig/simplon).

```
brew install marcozwyssig/public/simplon
```

Or tap once and install by name:

```
brew tap marcozwyssig/public
brew install simplon
```

The formulae are generated, not written by hand: the version, the download URL, its sha256 and the Python
resources come from the released artefact (si#449). A change made here by hand is overwritten by the next
release; change it in the product's manifest or in the kernel instead.

This tap was called `marcozwyssig/tap` until simplon 0.102.0. If you have simplon from there, move once:

```
brew uninstall simplon
brew untap marcozwyssig/tap
brew install marcozwyssig/public/simplon
```
