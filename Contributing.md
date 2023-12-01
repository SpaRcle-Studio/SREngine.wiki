# Contributing Rules
## Commits
* When you are making a commit you should specify the scope in the title using (*scope*):

    Example: ```(Audio) Implemented Doppler effect.```
* In the commit description you can use several macros:  
```#SR_CI_NONE``` - nothing to build.  
```#SR_CI_DEBUG``` - only debug build.  
```#SR_CI_RELEASE``` - only release build.  
```#SR_CI_ALL``` - both debug + release builds.  
```#SR_CLOSE(issue-number, ...)``` - close the issue(s) on successful build.  
```#SR_CI_LINUX``` - activate only Linux workflow.  
```#SR_CI_WINDOWS``` - activate only Windows workflow.  
  

# Coding Guidelines
* Always initialize
* No size_t
* Macros must not end with ;