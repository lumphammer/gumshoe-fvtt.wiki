# Project Rework-Roll-Messages

## 2021-10-21

Some ChatMessage examples from various repos:

[VanceCole's ChatMessage macros]((https://github.com/VanceCole/macros/blob/master/chat-messages.js)) - basic usage

[Kekilla0's ChatMessage macros](https://github.com/Kekilla0/Personal-Macros/blob/master/Useful%20Functions/Chat_Message.js) - basic usage

[ChatMessage in the Foundry API docs](https://foundryvtt.com/api/ChatMessage.html) - chocolate fucking teapot like most of the API docs

[BitD's code for doing roll messages](https://github.com/megastruktur/foundryvtt-blades-in-the-dark/blob/749707a43464937cf08682976a4d650e5f0d55f1/module/blades-roll.js#L32)

[Simone's docs about integrating Dice So Nice](https://gitlab.com/riccisi/foundryvtt-dice-so-nice/-/wikis/Integration) - this is properly helpful, thanks Simone!

## 2021-10-22

ChatLog renders the contents of `game.messages` in batches. Each one is a ChatMessage. We can override `getHTML` in our ChatMessage subclass and assign it to CONFIG.ChatMessage.documentClass. We can return a jQuery instance from there so I guess??? that gives us a chance to assign event handlers or whatnot.

PS. "getHTML" is crappy naming for something which returns a jQuery instance.

I wonder if we could actually return a little self-contained Reactified DOM instance, wrapped in jQ?

Maybe: look at how Toolkit13 does it - they have cool interactive chat messages.


## 2021-10-23

The React-into-DOM-element idea worked a treat but you lose all the standard message furniture :-/

Copied the handlebars template and translated into JSX - this "works" but feels fragile - Atro & co might change the template at any moment. `resources/app/templates/sidebar/chat-message.html`.

Also it breaks Louder Whispers, which is probably fixable but indicates that something is wonky.

We *could* use the template and just replace out the "content" value, which comes from the `Roll` object.

So `Roll` has a `render` method which returns... string HTML 🤬! ~~Seriously Atro, your damn naming leaves a lot to be desired.~~ 👈 typed in anger - who knows what forces were at play when it was decied that one render should return jQuery, and another should return string.

But still it feels a lot better to be adapting Roll rather than the entire ChatMessage class.

So I had a look at Toolkit13 and what they do is neither - they just provide `content` when creating a chatMessage and then use a hook to add click handlers etc.

I've tried this and it works - I can actually use the hook to ReactDOM.render a component into the chat box!

## 2021-10-24

So what seems weirdly hard is passing arbitrary data through rolls or chat messages. Maybe there's something I could have done with a custom ChatMessage subclass? But what I'm going with is attaching `data-*` attributes to the html and then using those to locate the actor and ability objects at rendertime.

## 2021-10-25 to 2021-10-28

Once I had the ability to render React into a chat message, and the ability to pass data along as data-atributes, it was just a case of designing the UI. I made a cool little term visualiser but used Foundry's own classes for showing the roll totals so it looks the same as the equivalent bit of a normal roll.