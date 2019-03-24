## Design guidelines for Discord+
_— I'm not good at naming themes —_

## Guideline 1: Usability
Though this theme aims to look good across platforms, I highly prioritize making sure everything is still usable. Sometimes, an UI change (like fade animations) can drastically reduce the speed at which someone does something. If that is the case, it'll be adjusted or removed.

![Translucent context menus (Animation)](https://user-images.githubusercontent.com/38794586/39408174-f1256814-4bd2-11e8-8e71-375b4006d2a1.gif)

I want to use this image as an example. The context menu background is **transparent**, yet it's still **usable**, because it **lights up when you hover over it**. Rule #1 is met.

## Guideline 1.1: Contrast
Have you ever tried taking a photo in the dark with your phone, only to realize you can't see a damn thing? Likewise, have you tried taking a photo of the sun? In both cases, you'll notice you can't see anything, even if you have a lot of light.

This theme aims to maintain a contrast between dark and light, making neither one or the other overblown. This is technically a sub-rule of rule #1, since it affects usability and legibility of text. The priority is to make things visible no matter what background or accent color you're using.

Text shadows and box shadows are used to give elements more contrast. Starting with the typing indicator, any element that is above a colored background must have a text shadow applied to it. This goes for unread badges and 

## Guideline 2: Card-based UI
In case you haven't noticed, Discord's main components are always just within reach of each other, despite not being directly connected. I wanted my theme to feel more spacious than regular Discord, with more air to look at the background, yet without removing anything. To accomplish this, I used what Google's design team likes to call "cards". Except with Discord+, the entire UI is based on cards.

![Card-based UI with 10px margins](https://dl.dropboxusercontent.com/s/loswwxr50xxyo1l/perfectpadding.PNG)

If you look closely, you'll notice there's a good distance between on-screen components, and everything is round and translucent. There's 10 pixels between everything, and 10 pixels between the border of the window and Discord app itself. Personally, I think it looks good, but as with all designs there's always going to be someone who hates it. You can at least disable the roundness if you want.

Once BetterDiscord v2 rolls out, I'll work on adding a `--spacing` variable that can control this. However, it will be a slider, with the maximum value being 15 pixels and the lowest being 0 pixels. This is to avoid unintentional side effects.

## Guideline 3: Easy on the eyes
We all use the dark theme for one distinct reason: It's easy on our eyes. As someone who uses black themes on my phone (shoutout to Swift Black and substratum), I simply can't live without it. However, I think Discord's choice of _grey_ is ultimately boring for a client that touts itself as being for "gamers", on top of their chosen shade of grey being annoyingly light.

My theme works by darkening the background behind elements, so you can see the background while still being able to read text, all while not straining your eyes.

## Guideline 4: Translucent backgrounds
Do I need to explain this one?
A lot of people like translucency. It's on practically all devices, and Apple can't seem to get enough of it, what with their blurred backdrops and smooth gradients. Additionally, Microsoft's been pushing Fluent Design (which makes heavy use of translucency) in Windows 10's latest updates, and Google's own Google Feed redesign features a translucent background with your wallpaper behind it!

To sum it up, translucency's an aesthetic choice that's becoming more and more of a standard as time goes by. This theme is no exception.

![Top left of Discord+'s window on Windows](https://dl.dropboxusercontent.com/s/lh1kit1xyj7nidm/discordplus.PNG)

## Guideline 5: Consistency
Did you read the tagline and think to yourself: "Material Theme? What's that?"
Well, I'll sum it up for you: It's what Google called their new cross-platform design. It's sleek and modern, featuring Round Stuff™. If it weren't for this reform, I wouldn't have gotten the inspiration to make this theme.

While my theme is nothing like Material Design _at all_, I was inspired by updates to the Google App on Android, as well as Google Keep, both which use card-based designs. I'm trying to aim for a high level of consistency, within a margin of error to accommodate for unique features.

## Make things unique
I think designs would be boring if nothing ever changed. Remember when YouTube changed their layout for the millionth time? Remember being part of the crowd who hated it? Well, looking back, you probably got used to the new layout.
The same goes for pretty much every design: if you don't try something new, it'll get boring. The next few examples I'm gonna give are one-off changes that I might have kept or removed from the theme.

These are all gimmicks that I threw in there without much thought. Here's a list of those I can remember:

### _lowercase italics_

**This is now a key element.**

It can be seen in certain headers. 

![lowercase italics](https://dl.dropboxusercontent.com/s/q5f239u8k3ucgtq/wiki_lowercaseitalics.PNG)

### Removing text for minimalism's sake

Examples: Typing indicator, Online Friends counter, Gift Nitro button in message bar

**As of [February 19, 2019](https://github.com/PlusInsta/discord-plus/commit/d9b9a14b9b02e95abc2c5b008d07de5c7792fc69), you can hover over the indicator to see who's typing.**

![minimalism](https://dl.dropboxusercontent.com/s/clco8mg6a8m5734/wiki_minimalistic_typing.png)

### Grayscale until hovered over

**This was removed in v2.0.3.**

Last seen on: Pinned messages

![colorless](https://dl.dropboxusercontent.com/s/5gs0ryh2yuvvdg2/wiki_colors.PNG)

# The bottom line: Aesthetic & practical
You scrolled all the way down here, so I might as well say it.

All of these design rules boil down to making one clean, usable design. What would be the point of the theme if I just threw on lots of bling and made it feel horribly clunky to use? What if I used a [certain laggy](https://github.com/PlusInsta/discord-plus/commit/5c1070f004a47ebe8f2d05cbc46730b2fec0aa48), [experimental effect](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) that caused your PC to slow down? Or what if it looked horrible but performed well, like a game set to ultra low settings on your grandfather's Intel Pentium II?

Nobody would like that. And I certainly wouldn't like that either.

Thanks for reading, and enjoy the theme! If you have any more questions, feel free to check the [FAQ](https://github.com/PlusInsta/discord-plus/wiki/FAQ).