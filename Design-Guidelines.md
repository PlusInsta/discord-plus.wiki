## Design guidelines for Discord+
_Part of the Website+ theme family_

## Guideline 1: Usability
Though this theme aims to look good across platforms, I highly prioritize making sure everything is still usable. Sometimes, an UI change (like fade animations) can drastically reduce the speed at which someone does something. If that is the case, it'll be adjusted or removed.

![Translucent context menus (Animation)](https://user-images.githubusercontent.com/38794586/39408174-f1256814-4bd2-11e8-8e71-375b4006d2a1.gif)

I want to use this image as an example. The context menu background is **transparent**, yet it's still **usable**, because it **lights up when you hover over it**. Rule #1 is met.

## Guideline 2: Card-based UI
In case you haven't noticed, Discord's main components are always just within reach of each other, despite not being directly connected. I wanted my theme to feel more spacious than regular Discord, with more air to look at the background, yet without removing anything. To accomplish this, I used what Google's design team calls "cards". Except with Theme+, the entire UI is based on cards.

![Card-based UI with 10px margins](https://dl.dropboxusercontent.com/s/loswwxr50xxyo1l/perfectpadding.PNG)

If you look closely, you'll notice there's a good distance between on-screen components, and everything is round and translucent. Personally, I think it looks good, but as with all designs there's always going to be someone who hates it. You can disable the roundness if you want.

## Guideline 3: Easy on the eyes
We all use the dark theme for one distinct reason: It's easy on our eyes. As someone who uses black themes on my phone (shoutout to Swift Black and substratum), I simply can't live without it. However, I think Discord's choice of _grey_ is ultimately boring for a client that touts itself as being for "gamers".

Not to mention, their light theme looks like _absolute trash._

![The awful Discord light theme](https://dl.dropboxusercontent.com/s/weidb6h8a7xjs80/vanilla_light.PNG)
The left panels aren't even light-themed! This is a disaster!

### Light theme: Something That Should Be Usable

I hate light themes. I despise them. This newfound hatred started because of Discord's **horrible** implementation of white.
The text is bad to read, the colors look like you're being blinded by a blitz, the left panel is not even light, and the list of complaints goes on. When I started working on light theme support, I really wanted to make something that's better and more consistent than Discord's own light theme.

![Discord+'s implementation of a light theme](https://dl.dropboxusercontent.com/s/thxdbqi41oprc9k/wiki_lightthemeshouldlookgood.PNG)

A light theme's main purpose is to deliver content in a legible format which doesn't strain your eyes. We've used light-themed websites for years now, but it seems like since dark themes are hip and cool, the industry can just create the most eye-damaging light themes imaginable.
I have one word to say to that: **No.**

Discord+'s Light theme is almost a direct mirror of the Dark theme, but with light colors. In some cases, I did some adjustments to make up for the drastic differences. For instance, text in the Light theme is pitch black to have a bigger contrast against the background. Animations were also exclusive to the Light mode for a while until I figured out how to translate them to a darker environment.


## Guideline 4: Translucent backgrounds
Do I need to explain this one?
Everyone likes translucency. It's on practically all devices, and Apple can't seem to get enough of it. Additionally, Microsoft's been pushing Fluent Design (which makes heavy use of translucency) in Windows 10's latest updates, and Google's own Google Feed redesign features a translucent background with your wallpaper behind it!

To sum it up, translucency's an aesthetic choice that's becoming more and more of a standard as time goes by. This theme is no exception.

![Top left of Discord+'s window on Windows](https://dl.dropboxusercontent.com/s/lh1kit1xyj7nidm/discordplus.PNG)

## Guideline 5: Consistency
Did you read the tagline for the repo and think to yourself: "Material Theme? What the hell is that?"
Well, if you did, I'll sum it up for you: It's what Google called their new cross-platform design. It's sleek and modern, featuring Round Stuff™ and Product Sans™. However, Google's designs weren't always this consistent. A quick Google search (ironically) reveals just how broken their old Material Design was. If it weren't for this reform, I wouldn't have gotten the inspiration to make this theme.

Anyway, to the point: everything should feel the same and look the same, with little to no differences.

## Guideline 6: Spice it up every once in a while
I think designs would be boring if nothing ever changed. Remember when YouTube changed their layout for the millionth time? Remember being part of the crowd who hated it? Well, looking back, you probably got used to the new layout.
The same goes for pretty much every design: if you don't try something new, it'll get boring. The next few examples I'm gonna give are one-off changes that I might have kept or removed from the theme.

### _lowercase italics, occasionally_

Seen in: Certain headers and search boxes

![lowercase italics](https://dl.dropboxusercontent.com/s/q5f239u8k3ucgtq/wiki_lowercaseitalics.PNG)

### Grayscale until hovered over

**This was removed in v2.0.3.**

Last seen: Pinned messages

![colorless](https://dl.dropboxusercontent.com/s/5gs0ryh2yuvvdg2/wiki_colors.PNG)

### Removing text for the sake of minimalism

Seen in: "People are typing" bar

![minimalism](https://dl.dropboxusercontent.com/s/clco8mg6a8m5734/wiki_minimalistic_typing.png)


# Aesthetic and practical
You scrolled all the way down here, so I might as well say it.

All of these design rules boil down to making one clean, usable design. What would be the point of the theme if I just threw on lots of bling and made it feel horribly clunky to use? What if I used a [certain laggy](https://github.com/PlusInsta/discord-plus/commit/5c1070f004a47ebe8f2d05cbc46730b2fec0aa48), [experimental effect](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) that caused your PC to slow down? Or what if it looked horrible but performed well, like a game set to ultra low settings on your grandfather's Intel Pentium II?

Nobody would like that. And I certainly wouldn't like that either.

Thanks for reading, and enjoy the theme!