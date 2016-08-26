# UserMod
This mod implements the classic Buildron user visual and behavior.

<img src="images/UserMod.png" width="320" />

## FAQ

## What do the robots and icons represent ?
Each robots represents an user who committed changes last for a particular build. 
The icon is the avatar from http://www.gravatar.com. To use it, just configure your e-mail on CI server user profile and link the e-mail with your Gravatar account. 
Gravatar and Buildron use cache, so, it take a while to icon be updated.

## Why Buildron is showing just one robot (user) and "?" avatar when connected to TeamCity? 
It's looks like your usernames in the TeamCity are not the same that in your VCS.
Take a look on user administration page at TeamCity and map the VCS's usernames on section "Version Control Username Settings". 

More info at [Managing Version Control Username Settings](http://web.archive.org/web/20151119043817/http://confluence.jetbrains.net/display/TCD7/Managing+your+User+Account#ManagingyourUserAccount-ManagingVersionControlUsernameSettings)