# Story Points

The story points for each issue is simply assigned by the number of the days the assigned developer estimates is going to close this issue. We still discuss each issue between us at the beginning of the sprint to make sure that we understand the length and complexity of each issue. 

Since our sprint are roughly 2 week or 10 days. Therefore, we try to assign the highest point score to be 7 to make if anything comes up (bugs, redesign, test) the dev has enough time correct everything before the end fo the sprint.

# Risk Estimation

When we discuss risk, we look at the risk to break the whole application. However, breaking certain features or pages is still risky and should not be neglected.

The way we estimate risk is on these three points:
1. Will we need to modify existent lines of code/refactor some code? 
2. Is someone else working on a something that might come in conflict with your work?
3. Does the structure of the file or program needs to change to achieve the set goal?

For every feature/bug we look at the work in the current sprint and their priority, to estimate the risk of the each issue.

**LOW**: If an issue has zero or only the first point from the list, we can relatively assume that the risk is **low**. Since our application is separated in component by modifying lines of codes in **ONE** component we can assume it's not going to break other components. 
*_There's some exclusions for example if we change lines of code of shared components or services this is not necessary true_

**MEDIUM**: If an issue has the the first two points from the above list true, we can safely assume there's a risk. However, we do not conceder it as major risk since there's no significant chance to break the whole program from it, but there's a good chance that something might need to be reviewed. Especially, in a situation where two developers will be touching the same files. The risk to break the whole application in this case is present, but mostly because of a possible merge conflict. 
For the reasons above: **IMPORTANT** when working a file that another developer is working on discuss between each to make sure the merge is done correctly. Pair programming is encouraged.

**HIGH**: If the issue has a high risk it usually means there's some sort of restructure. For example, service rewrite or modification/change to the architecture. Another possibility is a lot of different file will be modified in the issue.