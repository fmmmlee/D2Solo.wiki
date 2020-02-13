## Q&A
#### How does this work?
D2Solo blocks matchmaking in Destiny 2 by blocking certain networking ports the game uses to connect you with other players.

#### [[What is this tool for? | Potential Uses]]

#### Haven't I seen something like this before?
Maybe! I got the idea from this script in a [Reddit post](https://www.reddit.com/r/DestinyTheGame/comments/edn97u/pc_how_to_load_into_edz_by_yourself/) that does the same thing. I found I was using it often enough that I figured it would be worth writing an application to have quicker access to toggle matchmaking.

#### Why does this require administrator permissions?
To block the matchmaking ports, D2Solo creates firewall rules that block incoming and outgoing traffic through them; Windows requires administrator permissions to do this for security reasons. If you're not comfortable with handing over admin, you can do the same thing as this program with the script linked above (still requires administrator permissions, but easier to see what's going on).





## Installation

Make sure your system meets the [[requirements|Requirements]].

Steps:
- Download the [latest stable release](https://github.com/fmmmlee/D2Solo/releases)
- Extract the zip file to any location you like
- Run "D2Solo.exe"
- Hide and show the window using ```Ctrl+F10```. You can make the window smaller using the button to the left of the red close button.

I recommend hiding the window during gameplay, as otherwise it's possible to have your cursor move into it while moving the camera, which can trip you up.
