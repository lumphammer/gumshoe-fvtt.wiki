INVESTIGATOR is written to be extended by Foundry modules. There are three main ways to do this:

* Compendium packs for abilities. The core INVESTIGATOR system can only contain abilities referenced in the GUMSHOE SRD, so it's up to add-in modules to provide full ability lists.
* "Trade dress" themes. INVESTIGATOR comes with a bunch of cool themes, but they are visually distinct from the graphic design of any published character sheet.
* Presets. These are short snippets of configuration tying together compendium packs, themes, and optional GUMSHOE-related settings. Using a preset sets up the game for a particular GUMSHOE variant on one click.

## Themes

*If you want to just chuck some JSON in a folder, see [Adding new themes from local data](Adding-new-themes-from-local-data).*

### The basic idea

* You create a [Foundry module][module-development].
* Said module defines a "theme seed", which is the minimal set of values required to define a theme.
  * If you're using TypeScript, you can use the type definitions from [@lumphammer/investigator-fvtt-types][investigator-fvtt-types].
* Your module then calls

    ```
    CONFIG.Investigator?.installTheme("name-of-theme-goes-here", themeSeed);
    ```

And that's basically it!


### What goes in a Theme Seed?

A theme seed is expressed using CSS-in-JS, using [@emotion/react][@emotion/react]-compatible syntax. If you're familiar with CSS you'll get it quickly.

Theme seed structure is versioned! At the time of writing, there's only one schema version, V1. In future, there may be more. But the important thing is that as we add new schema versions

Rather than document all the parts here, I'll link you to [the type definition for the V1 Schema][v1] - even if you don't use TypeScript (you should start, probably) this will give you a reference for everything.

I'll also link the actual [code of the example legal notebook theme][notebook-code] project below

### Example project

For an example project that use the API to inject a new theme into INVESTIGATOR at runtime, see [Legal Notebook Theme][legal-notebook-theme]. It's not meant to be pretty, but it contains "one of everything" to produce a theme module.



[legal-notebook-theme]: https://gitlab.com/n3dst4/investigator-legal-notebook-theme
[module-development]: https://foundryvtt.com/article/module-development/
[investigator-fvtt-types]: https://www.npmjs.com/package/@lumphammer/investigator-fvtt-types
[@emotion/react]: https://emotion.sh/docs/@emotion/reac
[v1]: https://gitlab.com/n3dst4/investigator-fvtt-types/-/blob/main/index.d.ts#L6
[notebook-code]: https://gitlab.com/n3dst4/investigator-legal-notebook-theme/-/blob/main/src/legal-notebook-theme.ts