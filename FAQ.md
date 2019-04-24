## In what ways can I customize the theme?
There are several variables at the top of the theme file:
### Background
`--background`

The background image that comes by default was made by me, but you can change it to anything you'd like as long as you have an URL or hex value. Simply copy the link to an image or find the hex value for the color you want, and paste it.

Have an image on your computer that you want to use? I recommend using [Imgur](https://imgur.com) to upload it, then paste the URL into your theme. You can also convert the image to [base64](https://www.base64encode.org) and [use it as an URL](https://css-tricks.com/data-uris/), but I don't recommend that if you're a beginner.

If you want to try this now, but don't have any images, you can copy the link to this [image of cardboard](http://designpackagingandtapes.co.za/wp-content/uploads/2015/09/cardboard.jpg) and paste it.

![Cardboard background](https://dl.dropboxusercontent.com/s/vl9p63jxyv0cvpz/wiki_cardboard.png)

¯\\\_(ツ)\_/¯ whatever floats your boat, i guess.

### Accent Color
`--accent-color`

By default, the theme comes with an accent color that matches the background. But, if you had, say, a [Razer](https://www.dropbox.com/s/kabkzyas3q4iley/wiki_razer.png?dl=0) [background](http://www.legitreviews.com/wp-content/uploads/2016/07/Denial-esports-professional-gaming-razer-logo-2.jpg), you'd obviously want the accent color to be green. With this option, you can change the accent color to anything you'd like.

If you need help on setting the value, try [Google's color picker](https://www.google.com/search?&q=rgb+color+picker).

### The Fonts
`--font`
`--font-text`
`--font-header`

Every person has their own favorite font. Maybe you like Roboto? Perhaps Verdana is more your thing. Or maybe your favorite font is Comic Sans! Either way, you can use any font as long as it's installed on your device.

As of [November 1 2018](https://github.com/PlusInsta/discord-plus/commit/e5df96801bb5b9fa952a66414b3132c4f647c60f), you can set fonts for three different types of text:

Display (UI), body (messages), and headers (titles, names, etc.) The default fonts included with the theme were picked by me for legibility and style, but you can set them to anything you'd like. You can even set them all to the same font, if you can't think of anything else.

### Roundness
`--roundness`

This variable is self-explanatory if you know what a circle is. My theme rounds a lot of things: corners, profile pictures, images, you name it. But maybe you hate circles. Maybe you'd rather just look at squares. Or maybe it's just a bit too round for your tastes. Well, I gave you the option to change it to your liking.

...oh yeah, and if you set the value to 50%, [this happens](https://www.dropbox.com/s/h8iypbjp5iuduwd/wiki_truechaos.png?dl=0).

## Can I customize the code locally?
Sure you can! Just drop CSS at the bottom of the file and it'll take precedence over my theme. If necessary, use `!important`.

Below are some cool hacks made by yours truly that can be pasted into the theme.

### Accessibility and functionality

#### Always show typing indicator names

This will make it so you don't have to hover over the typing indicator to show who's typing.

```
.da-typing .da-text {
    opacity: 1 !important;
}
```

#### Increase contrast
A user recently came to me, telling me they couldn't tell which user they were selecting in the mentions autocomplete. That's when I realized, **"my theme sucks for people with accessibility needs!"**

This code snippet will greatly increase the contrast in the theme:

```
:root {
	--transparency: hsla(0, 0%, 10%, 0.68);
	--transparency-dark: hsla(0, 0%, 10%, 0.74);
	--transparency-darker: hsla(0, 0%, 8%, 0.82);
}
```


### Eyecandy and aesthetics

#### Rounded window

**NOTE:** For this to work, Enable Transparency must be on in BandagedBD settings.

```
html {
	background-color: transparent !important;
	margin: 5px;
}

.da-appMount {
	border-radius: var(--roundness);
	height: calc(100vh - 10px) !important;
	width: calc(100vw - 10px) !important;
	box-shadow: 0 0 5px black;
}
```

![Image](https://cdn.discordapp.com/attachments/540278436170694666/559386104902582284/unknown.png)

#### Completely transparent window

This will make the window transparent, and also makes the element backgrounds darker for visibility's sake.

```
:root {
	--background: transparent;
	--transparency: rgba(0,0,0,.8);
	--transparency-dark: rgba(0,0,0,.85);
	--transparency-darker: rgba(0,0,0,.88);
	--transparency-darker: rgba(0,0,0,.9);
}

html {
	background: transparent !important;
}
```

**NOTE:** Because of the nature of this hack, you might want to use the "increase contrast" hack above.

![Image](https://cdn.discordapp.com/attachments/540278436170694666/559388808681095188/unknown.png)

#### Glass window

If you have both of the previous window mods active at once, it'll create a glass window effect!

![Glass window effect](https://cdn.discordapp.com/attachments/554914810786217995/560023925279555594/unknown.png)

## Help! X element is unthemed/broken/looks odd!
Open an issue.
It'd be preferable if you could tell me what feature it is and how I can get to it. If it's a third-party plugin or a userscript, you'll have to link me to it or give me its PluginRepo name, along with the author's name and version you're using. I've already added support for a few different plugins, and plan on adding as many as I need to.

Please keep in mind that I won't add code if it's redundant. For instance, if a plugin already uses the `changelog modal` code to display a window, I don't have to add code specific to that plugin. I try to fix my code on an app-wide basis before implementing hacks for minor features that rely on it.

## Why is the first release 2.0 and not 1.0?
Because I actually started working on this theme way back in March 2018, but decided against releasing it.
After encouragement from friends, I made my theme available here on GitHub under version number 2.0.

Some working titles include "Insta's Theme", "InstaTheme", and "Complete+". Of things to note about the initial version of the theme, I used backdrop-filter to have blurred backgrounds, the font was Product Sans by Google, and spacing didn't exist until 1.8 (April 25, 2018).

If you're interested in a bit of Discord+ history, [here's a link to the original "about" file](https://www.dropbox.com/s/munfl7c76wwelnh/Insta_theme_about.txt?dl=0) that I used to keep track of changes I made to the theme. It's rough and very historically inaccurate, but then again, Dropbox (which is what I used to share the theme with my friends) doesn't exactly have any version control like GitHub does :P

## I want to contribute to the theme!
That's great to hear!

First of all, make sure you've taken a look at the [design rules](https://github.com/PlusInsta/discord-plus/wiki/Design-goals) and/or went through my code at least once to get a feel for what I do. If you think you've got a general feeling of how my theme is made, I'm open to suggestions! Be it a part you feel is inconsistent, a better solution to a problem, or even a whole new part of the theme for things I haven't added yet, open a pull request and I'll see what I can do.

Contributors are credited on GitHub and in the Source Code theme's description. In the description, they're sorted by contributions, and then alphabetically.

![Contributions](https://cdn.discordapp.com/attachments/560369937084973067/560369951437750302/unknown.png)

## Why's X element missing?!
If you're talking about **your discriminator being gone from the bottom left**, **the gift icon not being in the message bar**, **the "friends online" counter on the top left being invisible**, or **the typing indicator not having text**, those are gone for minimalism's sake. You can see who's typing if you hover over the three dots, you can gift Nitro from Settings, your discriminator is in your profile, and you can see which of your friends are online in the Friends list.

Anything else is likely an issue.

## Can I join your server?
Whether you're joining for support or to hang out, my server is a place for people to chill, discuss stuff and send memes.

**To join, you must read the _[Totally Legit Discord Plus Support Server Terms of Service](https://www.dropbox.com/s/z0exjan7eonbhtk/DiscordPlusTOS.docx)_.**

[here's the link you're looking for](https://bit.ly/DiscordPlusServer).



## Discord should hire you!
Haha...
no.

Seriously though, my thing is more customization. If Discord looked like this by default, there'd be no fun in me even trying!

## Make another theme NOW!!
Discord+ is my life work, but I've made some other themes before.

https://github.com/PlusInsta/youtube-plus/

**YouTube+**, a userstyle for YouTube. Only compatible with the dark theme, and extremely barebones. Will probably break when Google inevitably redesigns the website. **Please note that it is not updated, and might never be updated again.** Feel free to fork it.

## My question isn't listed
If it's something regarding the theme that doesn't fit neither issues or pull requests, and you don't want to join my server, you can tweet at me on [Twitter](https://twitter.com/realPlusInsta) or contact me on Discord directly (@Insta#0041). **Please don't contact me directly if you're not going to ask a question related to the theme.**