## How to translate

First of all THANK YOU! I love seeing INVESTIGATOR being made accessible to more people.

We are using Transifex, an online translation management tool.

1. Head over to [the INVESTIGATOR project on Transifex](https://www.transifex.com/investigator-system/investigator-system/dashboard/) to get started.
2. Click **"Help Translate..."**
3. Sign up for an account (unless you happen to already have one.
4. Give me a shout on Discord (I'm `@n3dst4`) so I know to go and approve your membership request.
5. Once you're allowed in, head to **"Resources"** to see all the catalogs of translations you can help with. **"Core Strings"** is the main text for the actual GUMSHOE system, and the rest are the various packs.

## If you'd rather work by editing JSON

Feel free to jump into the source code and find the translation JSONs in [`src/lang`](https://gitlab.com/n3dst4/investigator-fvtt/-/tree/master/src/lang)! Send me a pull request when you're done.

## How to pull translations from Transifex

*(This section is here for me to remember how to do this - you don't need to worry about it unless you're a GUMSHOE developer.)*

```sh
pn pullTranslations
```

The command to pull translations has gone through a few iterations and never quite seemed right. Here's the current version (this is in `package.json`):

```sh
tx pull --all --force --workers 16
```

* `--all` - pull all languages, not just the pre-existing ones.
* `--workers 16` - seems to make sense on a 16-core machine. I'm not sure if it's actually helping.
* `--force` - overwrite "newer" files. This should only happen if there has been a PR or commit that changed the translations without also uploading those changes to Transifex.

> ⚠️ After running `pn pullTranslations` (or the `tx pull` command above), you MUST look through the changes in git and confirm that they make sense. Look for languages with a lot of changes and double check that you are not accidentally overwriting changes that were added to git but not TX.
>
> ⚠️ To that point - when someone sends a PR with translation changes, it's better to feed those into TX (resources -> language -> upload file) and then pull them back down again, rather than committing directly. This way TX remains the single source of truth for translations.
