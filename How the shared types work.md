## Why we have shared types

INVESTIGATOR is written in [TypeScript](https://www.typescriptlang.org/), a statically typed superset of Javascript. The types that INVESTIGATOR uses for things like presets and themes are useful for people developing addons for INVESTIGATOR.

As a result, we publish a package on npm called [@lumphammer/investigator-fvtt-types](https://www.npmjs.com/package/@lumphammer/investigator-fvtt-types). If you are using Typescript, you can pull this package in as a [devDependency](https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file).

## The strategy

The goal is to allow addons to work for as long as possible, while acknowledging that we will want to make changes to things like the formats of themes and presets.

To accomplish this, we say that every theme and preset MUST contain a field saying what `schemaVersion` is uses. As of the time of writing, the only schema version is "v1".

In future, we might publish a schema version "v2". This would be incompatible with v1 in some way. But any add-ons using v1 would continue to work, because INVESTIGATOR will see the "v1" and automatically apply a transformation to bring it up to v2.

*It is key that INVESTIGATOR will always maintain an automated upgrade path between schema versions.*

