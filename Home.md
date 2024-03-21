# Development Process on CC Milo
https://wiki.corp.adobe.com/display/WEBT/Development+Process+on+CC+Milo)

As per the [stage/main process change on milo](https://wiki.corp.adobe.com/display/WP4/MILO+Stage+Process), CC Milo will be adopting a similar process for https://github.com/adobecom/cc and will be documented here : 

"Main" branch will be locked and all the PRs/commits will need to go through "Stage" branch.
[CC Code Owners](https://github.com/orgs/adobecom/teams/cc-code-owners/members) will be merging PR's from stage to main.
 1 approval from CC Code owners is needed to merge to stage branch.
PFB the Flow diagram of the process : 

<img width="1634" alt="Screenshot 2024-03-21 at 6 38 06 PM" src="https://github.com/adobecom/cc/assets/9293441/f0f7c328-8bb4-4b47-9d5c-2203399c598e">

## Pull Request to Main Branch :
When a Pull Request is raised against main the follow must happen:

* The "Ready for Main" label is applied.
* PR will be approved and merged by code owners on the CC branch. 

## CSO Process : 
When there is a CSO Revert the PR on stage branch and then revert the offending PR on the main branch.
After the CSO has been resolved, please follow the below process within next working day : 

* Re-sync stage from main
* Reopen all the PR's on stage