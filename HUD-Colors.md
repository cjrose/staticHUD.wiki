Dislike a certain color in the HUD? Navigate to `staticHUD/_custom/` and open the `colors.res` file with a text editor of your choice (Notepad++, Vim, etc.). Here you can change the color of any of the base HUD colors. Please note, this will NOT change the color of the main menu borders and backgrounds, as those are handled with VTFs and cannot be changed easily with a `.res` file change.

***

Here's a breakdown on each color entry and what it controls:
* **shYellow        ** - Controls scoreboard assist label and MvM wave count color
* **shWhite         ** - Controls the majority of text and any white elements in the HUD
* **shBlack         ** - Controls all black colors in HUD. Includes inventory background color and dropshadow color for ammo
* **shGreen         ** - Controls inventory highlights, button colors
* **shGray          ** - Controls text entries, and meters
* **shRed           ** - Controls deaths label in scoreboard, engineer can't afford label, low health color
* **shLightBlue     ** - Controls the damage label in the scoreboard
* **shHPNormal      ** - Controls the color of the health
* **shHPLow         ** - Controls the low health color
* **shHPOverheal    ** - Controls the color of overheal
