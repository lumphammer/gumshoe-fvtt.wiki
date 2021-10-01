## Translation matrix

| System            | es | ca | fr | pt-BR |
|-------------------|----|----|----|-------|
| Core              | X  | X  | X  | X     |
| Path of Cthulhu   | X  |    | X  | X     |
| Nothing to Fear   |    |    | X  |       |
| Nice Black Agents |    |    | X  |       |
| Pallid Stars      |    |    | X  |       |
| SRD Weapons       |    |    | X  | X     |

## How to translate

First of all THANK YOU! I love seeing INVESTIGATOR being made accessible to more communities.

### Core system translations

1. First of all, grab a copy of the [English translations][en.json]. These should always be the most complete.
2. Rename it to replace `en` with the appropriate IETF language tag. Here's [a list of the most commonly used tags](https://gist.github.com/traysr/2001377) and [here's another list](http://www.i18nguy.com/unicode/language-identifiers.html).
3. Go through and replace the English strings. Be careful to preserve any `{PlaceHolders}` - they will get inserted by the translation system.
4. Either 
    * send it to me (I'm @n3dst4 on GitLab, Discord, and Twitter)
    * or if you're technically inclined or just brave, try forking the repo and sending a Merge Request on GitLab

### Compendium translations

We use [Babele][babele] to translate the compendiums. Any contribution is gratefully accepted - please don't feel that you have to translate *every* compendium.

1. Get babele installed on your own Foundry server.
2. Open the compendium pack you would like to translate.
3. Click "Translations" (or local equivalent) in the title bar.
4. Select "Compatible" as the format.
5. Click "Export!"
6. Download the file it gives you, unzip it, and fill in the translations. You can [browse through our existing translations](https://gitlab.com/n3dst4/investigator-fvtt/-/tree/master/src/lang/babele) for inspiration if you like.
7. Send it to me as per step (4) above.


[en.json]: https://gitlab.com/n3dst4/investigator-fvtt/-/raw/master/src/lang/en.json
[Babele]: https://gitlab.com/riccisi/foundryvtt-babele