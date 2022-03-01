# installation and setup instructions

do note, once again, that these instructions are all mint-based. you can choose to follow all of the instructions or replace the files with your own from time to time.

## installation (cloning) instructions

firstly, enter the following into your terminal.
`$ git clone https://github.com/felixaniverseesaw/shua-mint/`

## setup instructions

### 1. nordic (theme)
1. enter the following into your terminal.

   `$ cp -r ~/shua-mint/nordic ~/.local/share/themes`
   or
   `$ cp -r ~/shua-mint/nordic ~/usr/share/themes`


   if you have neither `~/.local/share/themes nor ~/usr/share/themes`, use `$ mkdir` to make either one of the directories, then repeat the above instructions.

2. open themes and under the leftmost tab, "themes", change the window borders and controls to "nordic". if you would not like to use the provided desktop image as your desktop background, change the desktop to "nordic" as well.

### 2. inter.ttf (fonts)
inter does not look good on the eyes in monospace mode, so i would _personally_ advise against using it for monospace. 
you should already have a monospace font, so a monospace font has not been provided.

1. open the ttf file under other-files/fonts.

2. install the font by pressing the green button next to the close button.

3. open font selection. you should see a box with five rows under the text "font selection". change the font in "default font", "desktop font", "document font" and "window title font" to "inter regular".

### 3. bloodmoon.jpg (background)
navigate to shua-mint/other-files/images in the file directory. right-click on bloodmoon.jpg and click "set as wallpaper".

### 4. .face (pfp)
note that this is a picrew of my face.

1. enter the following into your terminal.

   `$ cp -r ~/shua-mint/other-files/images/.face ~/`

## with that, you should have finished the installation and implementation. thank you for reading!