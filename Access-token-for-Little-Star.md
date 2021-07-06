## How to generate token

1. Go to [GitHub Personal access tokens page]([https://github.com/settings/tokens](https://github.com/settings/tokens/new)) and click generate new token button.
2. Enter the token name.
3. Choose **repo** *scope checkbox.*
![](https://raw.githubusercontent.com/alianrock/LittleStar/main/images/scope.png)
4. Click generate button in the bottom.
5. Copy the token and paste in the Setting panel → Access token input or tip dialog input.
![](https://raw.githubusercontent.com/alianrock/LittleStar/main/images/token2.png)
![](https://raw.githubusercontent.com/alianrock/LittleStar/main/images/token3.png)
6. Done!👏 


## Token generate by user manually use for?

1. Get private repositories base info
2. Get private repository README info
3. Get private user's repositories list (include private repositories)
4. Star or UnStar repositories in app

## Privacy & Security

LittleStar use 2 GitHub access tokens:

1. ***Token One***: Token generate by GitHub OAuth when use click "Github Login" at the login panel. This token only use ***user:read scope*** which help user generate account quickly and Little Star also use it to support limited and base features:
    1. Generate user info
    2. Get repositories base info (Public repositories only)
    3. Get repositories README info (Public repositories only)
    4. Get user's star repositories list (Public repositories only)

    We store this token in the serve for base functions. This token has limited scope so user no need to worry about Github account security and can experience Little Star quickly.

2. ***Token Second:*** Token generate by user manually use ***repo scope*** which can offer user more permission and can release more Little Star feature like:
    1. Support Private or enterprise  repositories
    2. Star(UnStar) repositories 

    LittleStar use this token to replace Token One when access GitHub API if this token exit.

    We store this token in locally. It can only be accessed by LittleStar. We would not upload it to anywhere and only use for access Github API. You can remove it in Setting Panel. Make sure you only input them on trusted computers.