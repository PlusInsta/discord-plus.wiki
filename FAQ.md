## In what ways can I customize the theme?
There are several variables at the top of the theme file:
### Background
`--dplus-background`

The background image that comes by default was made by me, but you can change it to anything you'd like as long as you have an URL or hex value. Simply copy the link to an image or find the hex value for the color you want, and paste it.

Have an image on your computer that you want to use? I recommend using [Imgur](https://imgur.com) to upload it, then paste the URL into your theme. You can also convert the image to [base64](https://www.base64encode.org) and [use it as an URL](https://css-tricks.com/data-uris/), but I don't recommend that if you're a beginner. **Please keep in mind that base64 images cause a lot of clutter and can decrease the loading speed of the theme.**

If you want to try this now, but don't have any images, you can copy the link to this [image of cardboard](http://designpackagingandtapes.co.za/wp-content/uploads/2015/09/cardboard.jpg) and paste it.

![Cardboard background](https://dl.dropboxusercontent.com/s/vl9p63jxyv0cvpz/wiki_cardboard.png)

¯\\\_(ツ)\_/¯ whatever floats your boat, i guess.

### Accent Color
`--dplus-accent-color`

By default, the theme comes with an accent color that matches the background. But, if you had, say, a [Razer](https://www.dropbox.com/s/kabkzyas3q4iley/wiki_razer.png?dl=0) [background](http://www.legitreviews.com/wp-content/uploads/2016/07/Denial-esports-professional-gaming-razer-logo-2.jpg), you'd obviously want the accent color to be green. With this option, you can change the accent color to anything you'd like.

If you need help on setting the value, try [Google's color picker](https://www.google.com/search?&q=rgb+color+picker).

### The Fonts
`--dplus-font-display`
`--dplus-font-text`
`--dplus-font-names`

Every person has their own favorite font. Maybe you like Roboto? Perhaps Verdana is more your thing. Or maybe your favorite font is Comic Sans! Either way, you can use any fonts as long as they're installed on your device.

As of [November 1 2018](https://github.com/PlusInsta/discord-plus/commit/e5df96801bb5b9fa952a66414b3132c4f647c60f), you can set fonts for three different types of text:

Display (UI), text (messages), and names (usernames, titles, headers, etc.) The default fonts included with the theme were picked by me for legibility and style, but you can set them to anything you'd like. You can even set them all to the same font, if you can't think of (or don't want) anything else.

### Roundness
`--dplus-ui-radius`
`--dplus-avatar-radius`
`--dplus-server-radius`

These variables are self-explanatory if you know what a circle is. My theme rounds a lot of things: corners, profile pictures, images, you name it. But maybe you hate rounded corners. Maybe you'd rather just look at squares. Or maybe it's just a bit too round for your tastes. Well now you have the option to change the roundness of the ui, avatars, and servers individually.

...oh yeah, and if you set the value to 50%, [this madness happens](https://www.dropbox.com/s/h8iypbjp5iuduwd/wiki_truechaos.png?dl=0).

### Background colors
> Not to be confused with the background, "background colors" are the 'backdrops' that separate Discord's elements from the theme's 'wallpaper'.

`--dplus-bg-dark-1` `--dplus-bg-dark-2` `--dplus-bg-dark-3` `--dplus-bg-dark-4`

`--dplus-bg-light-1` `--dplus-bg-light-2` `--dplus-bg-light-3` `--dplus-bg-light-4`

**IMPORTANT:**
Unlike the previous variables, these are _not meant_ to be freely customizable. They are on a scale of **weakest to strongest**, from 1 to 4. The purpose of their inclusion is almost exclusively for accessibility purposes, in case you don't like how bad the contrast is by default, or if you want a color instead of black/white.

Variables 1 through 4 are used rather haphazardly in the code, according to how dark or light I want something to be. In other words, **there's no rules to how these colors are used**. So unless you like inconsistency, I strongly recommend changing the hue and lightness on the scale of strongest to weakest, rather than trying to make one element green, the other red, etc. because it's not intended to be used like that. 

## Can I customize the code locally?
Sure you can! Just drop CSS at the bottom of the file and it'll take precedence over my theme. If necessary, use `!important`.

Below are some cool hacks made by yours truly that can be pasted into the theme.

**NOTE:** For these to work, Enable Transparency must be on in BandagedBD settings, then completely restart Discord.

#### Rounded window

```css
html {
	background-color: transparent !important;
	margin: 5px;
}

.da-appMount {
	border-radius: var(--dplus-ui-radius);
	height: calc(100vh - 10px) !important;
	width: calc(100vw - 10px) !important;
	box-shadow: 0 0 5px black;
}
```

![Image](https://cdn.discordapp.com/attachments/540278436170694666/559386104902582284/unknown.png)

#### Completely transparent window

This will make the window transparent. You may want to make your background colors darker.

```css
:root { --background: transparent;}

html { background: transparent !important; }
```

![Image](https://cdn.discordapp.com/attachments/540278436170694666/559388808681095188/unknown.png)

#### Glass window

If you have both of the previous window mods active at once, it'll create a glass window effect!

![Glass window effect](https://cdn.discordapp.com/attachments/554914810786217995/560023925279555594/unknown.png)

(Note that opening DevTools/Inspect Element will make the background opaque and white, and you'll have to restart Discord to get transparency back.)

## Help! X element is unthemed/broken/looks odd!
Open an issue.
It'd be preferable if you could tell me what feature it is and how I can get to it. If it's a third-party plugin or a userscript, you'll have to link me to it or give me its PluginRepo name, along with the author's name and version you're using. I've already added support for a few different plugins, and plan on adding as many as I need to.

Please keep in mind that I won't add code if it's redundant. For instance, if a plugin already uses the `changelog modal` code to display a window, I don't have to add code specific to that plugin. I try to fix my code on an app-wide basis before implementing hacks for other things that rely on it.

## Why is the theme called Discord+?
I felt like it was a good way to pay tribute to Google+, a social network that I used long ago. Being that this theme was inspired by Material, a design language by Google, the least I could do is call it that.

## Why is the first release 2.0 and not 1.0?
Because I actually started working on this theme way back in March 2018, but decided against releasing it.
After encouragement from friends, I made my theme available here on GitHub under version number 2.0.

Some working titles include "Insta's Theme", "InstaTheme", and "Complete+". Of things to note about the initial version of the theme, I used backdrop-filter to have blurred backgrounds, the font was Product Sans by Google, and the 10px margins didn't exist until 1.8 (April 25, 2018).

If you're interested in a bit of Discord+ history, [here's a link to the original "about" file](https://www.dropbox.com/s/munfl7c76wwelnh/Insta_theme_about.txt?dl=0) that I used to keep track of changes I made to the theme. It's rough and very historically inaccurate, but then again, Dropbox (which is what I used to share the theme with my friends) doesn't exactly have any version control like GitHub does :P

## I want to contribute to the theme!
That's great to hear! If you need instructions on how to get through my code, check out the [enclosed instruction book](https://github.com/PlusInsta/discord-plus/wiki/Contributing).

Contributors are credited on GitHub.

![Contributions](https://cdn.discordapp.com/attachments/560369937084973067/560369951437750302/unknown.png)

## Why's X element missing?!
If you're talking about the gift icon not being in the message bar or the "friends online" counter on the top left being invisible, those are gone because I feel like they're plain unnecessary. You can gift Nitro from Settings, and you can see which of your friends are online in the Friends list.

Anything else is likely an issue.

## Can I join your server?
Whether you're joining for support or to hang out, my server is a place for people to chill, discuss stuff and send memes.

**To join, you must read the _[Totally Legit Discord Plus Support Server Terms of Service](https://www.dropbox.com/s/z0exjan7eonbhtk/DiscordPlusTOS.docx)_.**

[Here's the link you're looking for](https://bit.ly/DiscordPlusServer).

## Discord should hire you!
Haha...
no.

Seriously though, my thing is more customization. If Discord looked like this by default, there'd be no fun in me even trying!

## Make another theme NOW!!
Discord+ is my magnum opus, but I've played around with CSS before.

**[YouTube+](https://github.com/PlusInsta/youtube-plus/)**, a userstyle for YouTube that I've abandoned due to loss of interest. Only compatible with the dark theme, and extremely barebones. Will probably break when Google inevitably redesigns the website. **Please note that it is not updated, and might never be updated again.** Feel free to fork it if you want.

I also worked on "Twitter+" at some point, long before the redesign... But in a grave mistake, I uninstalled Stylish (which had just been revealed to contain extensive tracking) before copying the CSS for it elsewhere. I lost the code permanently, and never felt like working on another theme again.

I now only work on Discord+. Maybe someday, possibly after Discord is gone, I'll find another web-based platform I like and make a theme for it.

## My question isn't listed
If it's something regarding the theme that doesn't fit neither issues or pull requests, and you can't (or don't want to) join my server, you can contact me on Discord directly. My tag is @Insta#0001.

**Please don't contact me directly if you're not going to ask a question related to the theme.**