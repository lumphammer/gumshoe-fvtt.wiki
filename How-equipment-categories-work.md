Equipment categories allow you to set up custom categories for your equipment. For example, you might have a category for "general equipment" and a category for "magic items". You could also use this system to set up categories for intangible items like "spells" or "powers".

- [How to create a new category](#how-to-create-a-new-category)
- [How to create a new "world" item (i.e. not owned by a character) in a category](#how-to-create-a-new-world-item-ie-not-owned-by-a-character-in-a-category)
- [How to add create a new item in a category in a character's inventory](#how-to-add-create-a-new-item-in-a-category-in-a-characters-inventory)
- [How to change an item's category](#how-to-change-an-items-category)
- [How to add a custom field](#how-to-add-a-custom-field)
- [How to change the order of categories, or the order of fields within a category](#how-to-change-the-order-of-categories-or-the-order-of-fields-within-a-category)
- [How to delete a category or field](#how-to-delete-a-category-or-field)
- [Field and category IDs - how do they work?](#field-and-category-ids---how-do-they-work)


## How to create a new category

1. Open the **INVESTIGATOR System Settings** from the Game Settings sidebar.
2. Go to the **Equipment** tab.
3. Scroll all the way down and click **Add a new equipment category**.
4. Where it says "New category", type in the name of your new category.

And don't forget to "Save Changes"!

## How to create a new "world" item (i.e. not owned by a character) in a category

1. From the **Items** sidebar, click **Create Item** (as normal).
2. Choose "Equipment" as the item type (again, the normal Foundry way).
3. In the equipment sheet that pops up, choose the category you want from the dropdown menu.

## How to add create a new item in a category in a character's inventory

1. Open the character's sheet and go to the **Equipment** tab.
2. All the equipment types are listed as headings - just click **+Add Equipment** next to the category you want to add to.

## How to change an item's category

1. Open the item's sheet.
2. Choose the category you want from the dropdown menu.

## How to add a custom field

You can add custom fields to your equipment categories, to track extra bits of information. For example, you might want to add a "weight" field to your "general equipment" category, or "sanity cost" field to your "ancient tomes" category.

1. Open the **INVESTIGATOR System Settings** from the Game Settings sidebar.
2. Go to the **Equipment** tab.
3. Scroll down to the category you want to add a field to.
4. Click **+ Add a new field to this category**.
5. Where it says "New field", type in the name of your new field.
6. Choose the type of field you want - Text, Number, or Checkbox.
     * For **Number** Fields, you can set a Default value, and (optionally) a Minimum and Maximum value.
     * For **Checkbox** Fields, you can set a Default value (checked or not).
     * For **Text** Fields, you can set a Default value.
   
Don't forget to "Save Changes"!

## How to change the order of categories, or the order of fields within a category

1. Open the **INVESTIGATOR System Settings** from the Game Settings sidebar.
2. Go to the **Equipment** tab.
3. Click the *...* button next to the category or field you want to move.
4. Click **Move Up** or **Move Down**.

## How to delete a category or field

1. Open the **INVESTIGATOR System Settings** from the Game Settings sidebar.
2. Go to the **Equipment** tab.
3. Click the *...* button next to the category or field you want to delete.
4. Click **Delete**.

## Field and category IDs - how do they work?

⚠️ **Warning:** *This section is advanced information, for people who want to get super deep into the system. If you're just getting started, you can ignore this.*

Behind the scenes, each category and field has an ID. This is used to identify the category or field so that even if it gets renamed, it still works.

In some circumstances when you're setting up your game, you might find that you have a bunch of equipment which is supposed to be in a certain category, but it's show up as "uncategorized". This is probably because the original category was deleted and new one was created. In this situation, the best thing to do is to change the ID of the new category to match the old one.

After that you may find that the 

First, you need to find out what the ID of the old category or field was. To do this:

1. Open an item sheet which is supposed to be in that category.
2. Hover over the word "Category" in the equipment sheet.
3. The tooltip will say something like "Category ID: 1234567890. Click to copy to clipboard". 
4. Click to copy it to your clipboard.

Now update your new category to use the same ID:

1. Open the **INVESTIGATOR System Settings** from the Game Settings sidebar.
2. Go to the **Equipment** tab.
3. Click the *...* button next to the category you want to delete.
4. Click **Delete**.


