These are *hopefully* temporary instructions, until we can add proper 1-to-1 support! In the meantime, here's what I did for a recent short run of NBA_SO.

Also, I know this looks like a lot of steps but it's mainly just screenshots! Please reach out on Discord if anything is unclear or doesn't work.

Finally, I should explain that GUMSHOE 1-to-1 **Investigative** abilities work fine, because they are effectively the same as QuickShock abilities. However, **General** abilities take a bit of manual work because the rules for rolling are different. I found the best way was to set the "pool" to 2 for every ability, then knock it down to 1 when the ability is depleted. We did the rolls "by hand" by typing `/roll d6` in the chat sidebar. With only one player and 1 GM it's easy enough to do by hand.

## 1. Create ability compendium

> ***Reach out to me on Discord and I may be able to help quite a lot with this step***

This is the slowest part. You need to create a compendium pack containing all the standard PC abilities. 

For all the Investigative abilities, remember to go in the settings tab and mark them as "Quickshock".

![image](https://github.com/user-attachments/assets/049d6768-7151-4011-8853-27df5486cfe1)

Also remember to create a "Push Pool" general ability:

![image](https://github.com/user-attachments/assets/b114d03f-190d-45c5-a557-b5e2868f58a2)


## 2. Open GUMSHOE System Settings from the di and Start with the "Night's Black Agent's" preset:

![image](https://github.com/user-attachments/assets/6fdbd076-22f3-4ea0-a2c5-96386e1d1f67)

## 3. Delete all the "Personal Details"

![image](https://github.com/user-attachments/assets/50da3c85-cf19-4c33-9579-8c7a68d057ea)

## 4. Enable crads and create card categories

![image](https://github.com/user-attachments/assets/ea0ae5da-18fb-4815-ab0c-b1623a842fe9)

All the categories are set up the same:

![image](https://github.com/user-attachments/assets/80a27033-f55b-43ed-a8fc-a4ef1b59e5b6)

## 5. Custom styling for cards

By default, card categories all the the same (quite plain) styling. However you can use the [Custom CSS module](https://foundryvtt.com/packages/custom-css/) to spice it up. Install Custom CSS and enable it:

![image](https://github.com/user-attachments/assets/33b63d63-ad9c-4a42-ac3c-9ba1013da8ab)

Find the Custom CSS settings in the Foundy config window and click **Custom CSS Rules**:

![image](https://github.com/user-attachments/assets/e2d1a47e-cb51-4b79-a550-2425639bb3a3)

Paste in this CSS:

```css
@import url('https://fonts.googleapis.com/css2?family=Averia+Sans+Libre:ital,wght@0,300;0,400;0,700;1,300;1,400;1,700&display=swap');

/* Custom CSS */
.investigator-card-display.investigator-card-display {
	--accent: #767;
	background-color: #fff7;
	box-shadow: 0.2em 0.2em 0.4em 0.0em #0004;
	padding-top: 2em;
	border-width: 0.5em 0.2em 0.2em 0.2em;
	border-color: var(--accent);	
	margin-top: 1em;
	text-align: center;
	position: relative;
	
	
}

.investigator-card-display .supertitle {
	color: white;
	background-color: var(--accent);
	position: absolute;
	top: 0em;
	left: 50%;
	transform: translate(-50%, -50%);
	padding: 0 1em;
	border-radius: 0.5em;
	font-size: 1.4em;
	width: max-content;
	max-width: 100%;
	font-family: "Big Shoulders Display", sans-serif;
	font-weight: bold;
	font-variant: all-small-caps;
	margin: 0;
}
.investigator-card-display .subtitle {
	font-variant: all-small-caps;
}
.investigator-card-display .title {
	font-weight: bold;
}
.investigator-card-display .description {
	font-style: italic;
	border-style: solid none;
	border-width: 1px;
	
}
.investigator-card-display .effects {
	font-style: normal;
	
}
.investigator-card-display.heat {
	--accent: #f83c01;
}

.investigator-card-display.injury {
	--accent: #a1010f;
}

.investigator-card-display.shadow {
	--accent: #47007e;
}

.investigator-card-display.problem {
	--accent: #a30044;
}

.investigator-card-display.problem .supertitle {
}

.investigator-card-display.edge {
	--accent: #3b7d63;
}

.investigator-card-display.contact {
	--accent: #388ec8;
}


.journal-entry-content.vamps .journal-entry-page {
	padding: 1em;	
	font-family: "Averia Sans Libre", sans-serif;
	font-size: 1.2em;
	background-image: url("systems/investigator/assets/wallpaper/marjanblan-5Ft4NWTmeJE-unsplash.webp");
	min-height: 100%;
}

.journal-entry-content.vamps .journal-entry-page {
	padding: 1em;	
}
```

6. Try creating a character!

![image](https://github.com/user-attachments/assets/1f5555a8-66d0-40df-823f-27bf787e536f)

7. Add cards!

![image](https://github.com/user-attachments/assets/4f1f9700-b094-44ba-b016-5f9fd017f3c4)

