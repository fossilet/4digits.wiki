We use three hosting site for this project: Sourceforge, Github and Launchpad.

Sourceforge is for downloading released versions.

Github is for code hosting, issue tracking and patch merging.

Launchpad is for translation.

There are 2 branch on Launchpad.

The default one `lp:4digits` points to `~fossilet/4digits/develop`, which imports Github HEAD branch automatically.  The other branch is `~fossilet/4digits/translations`, which imports translations done by Launchpad Translators Group automatically.

The Process
===

We merge `lp:4digits` with `~fossilet/4digit/translations`, and exports `lp:4digits` to Github.  This results in a perfect loop of developing process.