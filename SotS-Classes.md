# Swords of the Serpentine HTML requirements

## Callouts

* In world text callout
  * Example: page ii
  * These are different in the book, but I think if we just use the 240 treatment we’ll be fine for VTT. Both examples included here for reference
  * `aside.in-world-callout`

    ```html
    <aside class="in-world-callout">
      In the Darkest Times, before Eversink even had a history, a Calamity
      befell the world. The Calamity swept through
    </aside>
    ```

* Quick Reference Callout
  * Example page 11

    ```html
    <aside class="in-world-callout">
      In the Darkest Times, before Eversink even had a history, a Calamity
      befell the world. The Calamity swept through
    </aside>
    ```

* Designer Note callouts
  * Example page 2
  * Colored for each chapter
  * `aside.designer-notes-callout`

    ```html
    <aside class="designer-notes-callout">
      <h3 class="designer-notes-callout__header">Designer Note: Creating House Rules</h3>
      In the Darkest Times, before Eversink even had a history, a Calamity
      befell the world. The Calamity swept through
    </aside>
    ```

* Formula Callout

    ```html
    <p class="formula">
      <b>Base Damage</b> +
      your <b>Damage Modifier</b> +
      <b>Investigative Spends</b> (p. 51) +
      <b>Critical Hits</b> (p.68) +
      <b>Teamwork Attacks</b> (p. 69).
    </p>
    ```

  * Example page 65




* Player Advice and GM Advice colors as well
  * `aside.gm-advice`
  * `aside.player-advice`
  * Page 4 for example
  * Player Advice seems to be a darker color of the chapter color
  * GM Advice seems to be a consistent brown throughout


## Headers

* Chapter Headers
  * Example page v
  * `h1.chapter-header`
* Section Headers
  * Example page ii
  * `h2.section-header`
* Subsection Headers
  * Example pg 8
  * `h3.header-3`
* Sub-sub-section Headers
  * Example page 24
  * `h4.header-4`
* An alternate format on page 118 (looks to be the Colored Italic text font in the light chapter color and larger font size)
  * `h5.header-5`

* Bullet point symbols
  * `ul.bullet-list`
  * See page 5 for examples
  * Colored by chapter

* Colored Italic Text
  * `blockquote.example`
  * Seems like it’s used for in text examples
  * Example page 17

* Paragraph labels
  * Example on page 28 shows the same font used as like… paragraph labels?
  * **This will**


    ```html
    <p>
      <i class="p__label">Sample spend:<i>
      Your ability to foretell the future can gain you benefits including the following:
    </p>

    <div class="indented">
      <p>
        <i class="p__label">Wealth:<i>
        You see the location of minor treasures, from coin-bags dropped in a
        sewer to lost and hidden art. Spend 1 point to foresee the location of
        forgotten wealth worth.
      </p>
      <p>
        If you let it be known that you have the gift of prophecy, strangers may approach...
      <p>
    </div>

    <div class="indented">
      <p>
        <i class="p__label">Stealth:<i>
        You gain a vision of exactly the right time to sneak unobserved. You...
      </p>
    </div>
    ```


* Table

    ```html
    <div class="table">
      <div class="table__header">
        # of players
      </div>
      <div class="table__header">
        Investigative build points
      </div>
      <div class="table__cell">
        1
      </div>
    </div>
    ```

  * Example page 19, page 20
  * Colored by chapter
* Quote
  * Example pg 31

    ```html
    <blockquote class="example">
    ```

    (This is the same as above)

* Colored Text
  * Example Page 86

    ```html
    <ul class="bullet-list">
      <li>
        <i class="bullet-list__label">Stage 1:</i>
        You look different under Spirit Sight, mottled and sickly.
      </li>
    </ul>
    ```


* Item/Monster Headers
  * Example pg 134 (might not be needed since these will likely be links to compendium items)
* Faction Callouts
  * Example pg 168
* Plot Hook Callout
  * Example pg 245
* Scene Summary Callout
  * Example page 337

Each chapter has it’s own color
Pregen example character on page 12
Quickstart pregens starting page 45 (also art to mine)
Need a plan for showing scene maps in Gumshoe – would love to have links to the specific journal entries/scenes

