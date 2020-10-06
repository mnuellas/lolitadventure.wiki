So uh, the home page goes directly to the game,
it loads images via JS while displaying a loading screen. You can find the main view on welcome.blade.php and on the layout gameScript.blade.php
Don't ask me why it needs a layout, I don't know anymore. Guess past me just wanted to learn how to make a layout.
So the layout contains all the meta, the libs and the loading script.
And welcome.blade contains what left of my spaghetti code.
You can divide it by 5 div :
1. preload (line 70-ish): it preloads images so the user can play with a bad connection as image will only load once and then be stored in cache
2. container: it contains the game's canvas (again, thanks FabricJS's dev)
3. welcomeDiv: contains the tutorial, its HTML will be changed each time the user will click on the button (its my baddest code buddy, you really don't want to see it, I freaking wrote html inside JS's strings... I'm so ashamed by it but it works and I'm too lazy to change it)
4. loader : a div that takes all the screen that distract the user while he is waiting for the game to load. The Loader() function in gameScript serves this purpose by changing the text
5. winDiv : a screen-big div that shows once someone won. Then propose to reload the page or reload the game