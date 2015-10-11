Feel free to share things that aren’t strictly related to VimFx but that you think many VimFx users might be interested in here!

## Navigate apps with vim like keys Autohotkey & Caps Lock

I found this cool script for Autohotkey:  
__[Geeky vim-like text navigation everywhere in Windows](http://pavelchikulaev.wordpress.com/2012/04/02/geeky-vim-like-text-navigation-everywhere-in-windows/)__ _by Pavel Chikulaev_

__Usage example:__  
Enter some url in Firefox and then select item from dropdown menu of suggestions by pressing `Caps Lock` and using `j` and `k` to navigate. Pretty cool stuff! And it works everywhere.  
Say, you are editing text in vim or in any editor you like and instead of going to `Insert mode` you just press `Caps Lock` to make small movement and continue editing.  
I can use it even in Firefox by typing this text.

I hope it will be helpful to someone.  
_TheGreenhabi_

P.S. To make script conform to vim's `hjkl` you need to edit it, but it's very easy.
You need to change this lines

    HotKey, *h, MyPgUp,  %enable%
    HotKey, *i, MyUp,    %enable%
    HotKey, *j, MyLeft,  %enable%
    HotKey, *k, MyDown,  %enable%
    
to

    HotKey, *h, MyLeft,  %enable%
    HotKey, *i, MyEmpty, %enable%
    HotKey, *j, MyDown,  %enable%
    HotKey, *k, MyUp,    %enable%