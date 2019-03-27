# List of known issues

This list contains issues that are known, and that might need workarounds to fix.

## Changing tabs in Home resets the Home icon animation
Whenever you change tabs in Home, **the entire page literally resets**. The divs are refreshed, causing the animation to play again. Seems like bad code on Discord's part.

## The Home icon animation doesn't look right most of the time
I've NO idea why this happens. I think it's just Chrome being a wonky piece of s*** as usual. The graphics are embedded with the CSS file, so there's no reason why it shouldn't be loaded at animation start. 

This is what it's _supposed_ to look like.

![Discord+ Animation](https://dl.dropbox.com/s/yg46jz4mpg0avnj/D%2BAnim.gif)