# note: translation still in progress 아직 번역중
## 포함되는 파일:
* [nordic](https://github.com/EliverLara/Nordic): EliverLara님이 만든 테마입니다.
* other-files/fonts/inter.ttf: 모노스페이스 외의 모두의 주된 서체입니다. [구글서체에 인터(inter)로](https://fonts.google.com/specimen/Inter) 찾을 수 있습니다. 이 저장소에 사용하는 스타일은 regular 400입니다.
* other-files/images/bloodmoon.png: 데스크톱 배경입니다.
* other-files/images/.face: 프로필 사진입니다.
* other-files/images/sample.png: 완제품의 전형입니다. 당신의 완제품이 똑같아 보이지 않을 수도 있는 것을 좀 알아두십시오.

# 설치와 기구 설명

또 다시는, 이 저장소는 시나몬20 이상에 알맞는 것을 알아두십시오. 이하의 설명을 다 따르셔도 되는데 파일을 당신의 파일로 바꾸셔도 됩니다.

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

2. open themes and under the leftmost tab, "themes", change the window borders, controls and desktop to "nordic".

### 2. inter.ttf (fonts)
inter does not look good on the eyes in monospace mode, so i would _personally_ advise against using it for monospace. 
you should already have a monospace font, so a monospace font has not been provided.

1. open the ttf file under other-files/fonts.

2. install the font by pressing the green button next to the close button.

3. open font selection. you should see a box with five rows under the text "font selection". change the font in "default font", "desktop font", "document font" and "window title font" to "inter regular".

### 3. bloodmoon.jpg (background)
1. navigate to shua-mint/other-files/images in the file directory
2. right-click on bloodmoon.jpg 
3. click "set as wallpaper".

### 4. .face (pfp)
note that this is a picrew of my face.

1. enter the following into your terminal.

   `$ cp -r ~/shua-mint/other-files/images/.face ~/`

## with that, you should have finished the installation and implementation. thank you for reading!