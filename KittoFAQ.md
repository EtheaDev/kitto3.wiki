# Kitto Q&A #

This page links to a growing collection of questions about Kitto2. If you need an article covering a particular subject, or if you think you have something to contribute, let us know by [posting in the issues section of this repository](https://github.com/EtheaDev/kitto2/issues).

**Does Kitto work with FreePascal/Lazarus?**

_Currently Kitto supports only Delphi from XE7 to latest version. We have no own interest in supporting earlier versions or Delphi nor Lazarus/FPC, but contributions in this regard are welcome._

**Why are my Kitto applications (even the examples) not showing any GUI when launched?**

_They are probably trying to run as a service, which Kitto does when started under an administrative account. In such cases, you can force them to run in GUI mode by passing `-a` on the command line (or in Delphi's debugger parameters)._

