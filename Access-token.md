## How to generate token

1. Go to [GitHub Personal access tokens page](https://github.com/settings/tokens/new) and click ```generate new token``` button.
2. Enter the token name.
3. Choose **repo** scope checkbox. (**repo:repo_publish** scope is enough if you don't need to access the private repository)
![](https://raw.githubusercontent.com/alianrock/LittleStar/main/images/scope.png)
4. Click generate button at bottom.
5. Copy the token and paste in the ```Setting panel → Access token input``` or ```Token needed tip dialog input```.
6. Done!👏 


## Token generate by user manually use for?

1. Get repository base info
2. Get repository README info
3. Get all star repositories list
4. Star or UnStar repositories in Little Star

If you choose **repo** scope, private repositories are supported. **public_repo** scope only supports public repositories. 

## Privacy & Security

Little Star use two GitHub access tokens:

1. ***Token One***: Token generate by GitHub OAuth when user click "Github Login" at the login panel. This token only use ***user:read scope*** which help user generate account quickly and Little Star also use it to support limited and base features:
    1. Generate user info
    2. Get repositories base info (Public repositories only)
    3. Get repositories README info (Public repositories only)
    4. Get user's star repositories list (Public repositories only)

    We store this token in the serve for base functions. This token has limited scope so user no need to worry about Github account security and can experience Little Star quickly.

2. ***Token Second: *** Token generates by the user manually use ***repo scope*** which can offer user more permission and can release more Little Star feature like:
    1. Support Private or enterprise  repositories
    2. Star(UnStar) repositories in Little Star app

    Little Star uses this token to replace Token One when access GitHub API if this token exist.

    We store this token locally. It can only be accessed by Little Star. We would not upload it to anywhere and only use for access Github API. You can remove it in Setting Panel. Make sure you only input them on trusted computers.

## Q&A
1. "Project not found or GitHub access denied"
This tip happens when:
1. The repository you access is deleted or not found.
2. Token's permission scope is limited. GitHub always return 404 when you don't have permission to access API, check your token scope setting and generate a new one if needed. 

2. "GitHub access token may not config right or need higher permission"
This happen when your GitHub API return "Bad credentials" and it means your token is not right. Delete it or generate new one can help.