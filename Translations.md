## How to translate

First of all THANK YOU! I love seeing INVESTIGATOR being made accessible to more communities.

We are using Transifex, an online translation management tool. 

1. Head over to [the INVESTIGATOR project on Transifex](https://www.transifex.com/investigator-system/investigator-system/dashboard/) to get started.
2. Click **"Help Translate..."**
3. Sign up for an account (unless you happen to already have one.
4. Give me a shout on Discord (I'm `@n3dst4`) so I know to go and approve your membership request.
5. Once you're allowed in, head to **"Resource"** to see all the catalogs of translations you can help with. **"Core Strings"** is the main text for the actual INVESTIGATOR system, and the rest are the various packs.

## If you'd rather work by editing JSON

Feel free to jump into the source code and find the translation JSONs in [`src/lang`](https://gitlab.com/n3dst4/investigator-fvtt/-/tree/master/src/lang)! Send me a pull request when you're done.

## Notes re `tx pull` options

The command to pull translations has gone through a few iterations and never quite seems right, so I'm going to start keeping notes here about decisions made.

Originally we had it as

```
tx pull --all --mode onlytranslatedtx pull --all
```

Then, sadly without documenting my reasoning I changed it to

```
tx pull
```

The problem with this is that I doesn't pull newly-added files, only new translations within the existing ones.

I have put it back on 

```
tx pull --all
```

For now... we will see.
