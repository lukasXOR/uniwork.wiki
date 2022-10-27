# This wiki contains all information about my song manager (src/song)
Assignment brief - https://github.com/BNU-CO452/Java-Apps/wiki/CW1

**Features**
1. Add song _required_
2. Remove song _required_
3. Print all songs stored _required_
4. Print all songs over given plays _required_
5. Print songs sorted over Name/Artist (alphabetically) or play counts (numerically)

## Menu
The user is greeted with a menu when the program starts. They select their option relative to the number displayed by the option.

![Screenshot 2022-10-26 at 23 20 36](https://user-images.githubusercontent.com/50531317/198149514-6855117b-9ec9-4672-be21-a8a2bdb536bc.png)

If the user enters an invalid input for the main menu (or any of the menus) 

![Screenshot 2022-10-27 at 00 02 24](https://user-images.githubusercontent.com/50531317/198154743-350d32c3-dc80-429b-b169-abb1c0f9416b.png)

It will output an error message which then they have to press enter to try again

![Screenshot 2022-10-27 at 00 00 51](https://user-images.githubusercontent.com/50531317/198154658-a2666f85-bb75-43a5-bb0d-1d2e89cb4868.png)

# Add song
The user can add a song by entering the artist followed by the name and playcount. The separator will be '-'. 

![Screenshot 2022-10-26 at 23 21 20](https://user-images.githubusercontent.com/50531317/198149610-58a6e3ea-8c5f-4da6-8003-d3863d4b4494.png)

If the user enters the wrong format

![Screenshot 2022-10-26 at 23 24 18](https://user-images.githubusercontent.com/50531317/198150063-5bb631d7-05cc-4f22-aa25-32b1efc10b48.png)

It will output an error message and will return to the menu

![Screenshot 2022-10-26 at 23 25 06](https://user-images.githubusercontent.com/50531317/198150135-4ff250b8-885a-4cef-a358-db71e6054b70.png)

If the user enters a valid format

![Screenshot 2022-10-26 at 23 25 58](https://user-images.githubusercontent.com/50531317/198150227-29e9660b-0cb2-4731-9a6c-a28d82061684.png)

The song is added

![Screenshot 2022-10-26 at 23 26 30](https://user-images.githubusercontent.com/50531317/198151904-28836d8a-5b1f-4cda-8200-3ff29af14053.png)

# Remove song

The user can remove song by its ID, Name or Artist

![Screenshot 2022-10-26 at 23 28 17](https://user-images.githubusercontent.com/50531317/198150593-a929abf0-14de-45b4-be48-1660233c45da.png)

If the user enters invalid inputs or inputs that cannot be found it will output error messages
with the option to try again

![Screenshot 2022-10-26 at 23 29 35](https://user-images.githubusercontent.com/50531317/198150710-c5088c64-555c-48b3-9006-4d07c285d2d4.png)
![Screenshot 2022-10-26 at 23 33 18](https://user-images.githubusercontent.com/50531317/198151245-95ff193b-5951-4dc6-824c-4b3d113e2aa2.png)
![Screenshot 2022-10-26 at 23 33 10](https://user-images.githubusercontent.com/50531317/198151247-88db9fe2-a852-4f96-86a1-0530247c31fb.png)

Otherwise if the inputs are valid and songs are found then they are removed... 

_If the user removes a song by its artist and there are multiple songs by that artist then all of them are removed_

![Screenshot 2022-10-26 at 23 36 40](https://user-images.githubusercontent.com/50531317/198151661-ab24b535-ba7c-4cc9-9cb2-be35966707ec.png)

# View song

The user can view songs sorted by the time added or by its name, artist or playcount.

![Screenshot 2022-10-26 at 23 40 41](https://user-images.githubusercontent.com/50531317/198152335-ca7b59e0-9af6-4ddc-95f3-e5cf8ef49e3e.png)

## Time added

![Screenshot 2022-10-26 at 23 43 10](https://user-images.githubusercontent.com/50531317/198152612-8fc99c0b-097e-419f-ac4a-e58bcf924e27.png)

## Name

![Screenshot 2022-10-26 at 23 44 50](https://user-images.githubusercontent.com/50531317/198152730-3b214d0c-4887-4d51-916d-1dc37f059db4.png)

## Artist

![Screenshot 2022-10-26 at 23 45 26](https://user-images.githubusercontent.com/50531317/198152745-29373e32-456e-4e9e-bf85-5e1a44b2b8a7.png)

## Playcount

The user can view the playcount in order or over/under a given amount of plays

![Screenshot 2022-10-26 at 23 46 37](https://user-images.githubusercontent.com/50531317/198152860-f0091dd2-cc74-405f-a104-ee43a5f6ce20.png)

### In order

![Screenshot 2022-10-26 at 23 48 07](https://user-images.githubusercontent.com/50531317/198153024-577b2f3e-269c-4f99-924a-2004084560cb.png)

### Over/Under

They can specify whether they want to display an amount over or under by using the '<', '>' signs.

![Screenshot 2022-10-26 at 23 50 27](https://user-images.githubusercontent.com/50531317/198153350-133a73a1-2a9b-4567-873b-e676300e1a8d.png)

### Over n plays

For eg. over 3,000,000,000 plays...

![Screenshot 2022-10-26 at 23 55 14](https://user-images.githubusercontent.com/50531317/198153943-f516f92b-2bed-4549-ba92-83207a8c2fc9.png)

Will output all songs over 3,000,000,000 plays

![Screenshot 2022-10-26 at 23 56 36](https://user-images.githubusercontent.com/50531317/198154078-1aaac1eb-ce7b-4406-bbd8-3d20ddecf4fc.png)

If no songs are found it will output an error message

![Screenshot 2022-10-26 at 23 57 31](https://user-images.githubusercontent.com/50531317/198154195-f9fc0cc6-c842-46af-8153-05ff000ce206.png)
