# Contributing Rules
## Commits
* When you are making a commit you should specify scope of the commit using () and indicate CI build with one of the following lines:
#SR_CI_NONE - nothing to build  
#SR_CI_DEBUG - only debug build  
#SR_CI_RELEASE - only release build  
#SR_CI_ALL - debug + release builds
Example:  
(Audio) Implemented doppler effect.  
#SR_CI_DEBUG
* Also you can close an issue with #SR_CLOSE(issue-number, issue-number2 ... issue-numberN)


# Coding Guidelines
* Always initialize
* No size_t
* Macros must not end with ;