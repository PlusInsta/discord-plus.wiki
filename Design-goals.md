# Design goals of Discord+
_Theme name is subject to change_

## Usability before anything else
Though this theme aims to look good across platforms, I highly prioritize making sure everything is still usable. Sometimes, an UI change (like fade animations) can drastically reduce the speed at which someone does something. If that is the case with a feature, just don't have it.

![Good ol transparent context menus](https://user-images.githubusercontent.com/38794586/39408174-f1256814-4bd2-11e8-8e71-375b4006d2a1.gif)

I want to use this image as an example. The context menu background is **transparent**, yet it's still **usable**, because it **lights up when you hover over it**. Rule #1 is met.

## Separate parts of one user experience
In case you haven't noticed, Discord's three main components are always just within reach of each other, yet still detached. I wanted my theme to feel more spacious than regular Discord, with more air to look at the background, yet without removing anything. To accomplish this, I used padding.

![Padding](https://dl.dropboxusercontent.com/s/loswwxr50xxyo1l/perfectpadding.PNG)

If you look closely, you'll notice there are exactly **ten pixels** between every on-screen element at any given time. Except the scrollbar, which is shamelessly crammed between the member list and the main chat for simplicity.

## Easy on the eyes
We all use the dark theme for one distinct reason: It's easy on our eyes. As someone who uses black themes on my phone (thanks, substratum), I simply can't live without it. However, I think Discord's boring choice of _grey_ is the worst thing they could've chosen as the background.

Not to mention, their light theme looks like _absolute trash._

![Vanilla light theme](https://dl.dropboxusercontent.com/s/weidb6h8a7xjs80/vanilla_light.PNG)
The left panels aren't even light-themed! What the hell!

## Light theme: Something That Should Be Usable

I hate light themes. I despise them. The primary reason being Discord's **horrible** implementation of white.
The text is bad to read, the colors look like you're being blinded by a blitz, the left panel is not even light, and the list goes on. When I started working on light theme support, I really wanted to make something that's better than Discord's own light theme.

![Light themes should look good](https://dl.dropboxusercontent.com/s/thxdbqi41oprc9k/wiki_lightthemeshouldlookgood.PNG)

I'm not going to argue that this is easier on the eyes than Discord's own light theme, rather, I'd say this one is more _usable_ than Discord's own light theme. A light theme's main purpose is to deliver content in a legible format which doesn't strain your eyes. We've used light-themed websites for years now, but it seems like since dark themes are hip and cool, the industry can just ditch light themes entirely.
All I have to say to the industry is: Don't.

## Translucent backgrounds
Do I need to explain this one?
Everyone likes translucency. It's an industry standard. At least, it should be.

I think making most backgrounds transparent rather than colored was a wise choice, not only because it avoids the horrible pain of having illegible text, but because it also allows you to look at a background image as if it were a backdrop at a theater scene. You can see the actors, but you can also see the backdrop. Neither obstruct one another, creating the art-form we know as a play.

![Discord+](https://dl.dropboxusercontent.com/s/lh1kit1xyj7nidm/discordplus.PNG)

Poetry aside, translucent backgrounds actually do help the theme look way better. Rather than having that rigid, solid background, you're looking at soft shades of black and white, some of which even change color as you hover over them. Soft shades of black and white = better legibility = better usability. Rule #1 strikes again.

## C o n s i s t e n c y
Remember reading the tagline for the repo and thinking "Material Design 2? What the hell does he mean by that?"

I agree. This thing is nothing like Material Design 2, spare the font and round corners.

Google's old Material Design was based on, well, materials. Making things feel real. Google has long since abandoned this style of thinking, opting for this round thing they're using now. Though it's undoubtedly a step up in terms of design, [they never stopped being inconsistent.](https://www.xda-developers.com/unstable-material-inconsistency-in-design/)

I'm not alone when I say it's a point of frustration with Google's apps, and I know what it feels like to notice that _one thing_ that doesn't fit in. That's why I use variables anywhere I can; to make sure that if I change something, everything changes with it.

## Liberty to experiment
I don't think designs stay forever. Actually, [history says otherwise.](https://www.xda-developers.com/google-chrome-material-design-2-android-p/) Though that doesn't mean I'm gonna make major changes to my theme, I'm more open to experiment with different parts of the design.

(Note: this rule is a rare exception to rule #6, and to a very small degree, rule #1)

### _lowercase italics, occasionally_
![lowercaseitalics](https://dl.dropboxusercontent.com/s/q5f239u8k3ucgtq/wiki_lowercaseitalics.PNG)

### ~~Sometimes, it's about being colorless until hovered over~~
**This was removed in v2.0.3.**

![colors](https://dl.dropboxusercontent.com/s/5gs0ryh2yuvvdg2/wiki_colors.PNG)


### And sometimes, I just want to be minimalistic
![minimalism](https://dl.dropboxusercontent.com/s/clco8mg6a8m5734/wiki_minimalistic_typing.png)


# Make it look good and feel good
You scrolled all the way down here, so I might as well say it.

All of these design rules, except maybe that last one, combine into the concept of making one clean, usable design. What would be the point of the theme if I just threw on lots of bling and made it feel horribly clunky to use? What if I used a [certain laggy](https://github.com/PlusInsta/discord-plus/commit/5c1070f004a47ebe8f2d05cbc46730b2fec0aa48), [experimental effect](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) that caused your PC to slow down? Or what if it looked horrible but performed well, like a game set to ultra low settings on your grandfather's Intel Pentium III?

Nobody would like that.

And I certainly wouldn't like that, either.