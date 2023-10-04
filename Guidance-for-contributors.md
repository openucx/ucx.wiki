UCX uses Git for source code management, Azure CI for continuous integration, and Google’s C++ test framework  for unit testing.
Before you make any contributions to the projects, please sign a copy of our CLA https://openucx.org/license/ and email the CLA to `admin at ucfconsortium.org`

## General guidelines ##

1. Follow the [code style](https://github.com/openucx/ucx/blob/master/docs/CodeStyle.md) and [logging style](https://github.com/openucx/ucx/blob/master/docs/LoggingStyle.md).

1. Use [automatic code style checking](https://github.com/openucx/ucx/wiki/Code-style-checking) to format your code.

1. Format the commit message as follows:  
  `MODULE/UNIT1/UNIT2/..: Summary`  
 for example:  
  `UCT/SHM: Fix shared memory deadlock.`

1. Everything should be submitted as a pull request ("PR") from a branch.  
   NO DIRECT PUSH TO MASTER!

1. No PRs over 500 lines of added code.  
   3rd party code can be larger, but has to be in a separate PR

1. API changes have to be in a separate PR, which includes only the minimal set of changes required for making the code compile and tests pass. The implementation of new functionality should be a stub.  
API changes have to be approved by `bbenton`.
API changes should including the motivation of the change and a note if it does/doesn't break ABI/API

1. When both renaming and changing a file, separate the two to different commits.

1. If you need to fix your PR, there are 2 options: amend (replace) your commit, or add new commit with fixes.  
  * Before anyone has posted comments on the PR, it's allowed to amend.  
    Example: Fixing bugs found in automatic tests.
  * If some comments have been posted, the fixes should be in a new commit.  
    Reason: Tracking fixes of code review.

### Git Workflow to Submit a Feature or Bug Fix ###
1. [Fork the project](https://help.github.com/articles/fork-a-repo/) from openucx/ucx to create your copy gituser/ucx

2. Clone the code from gituser/ucx: ```git clone <XXXX>```

3. Create a new branch for your bugfix, feature, or enhancement: ```git branch topic/bugfix_123```
4. Switch your workspace to a newly created branch: ```git checkout topic/bugfix_123```

5. Commit your changes: ``` git commit .```

6. Push the changes in your branch (topic/bugfix_123) to your copy gituser/ucx : ```git push origin topic/bugfix_123```. If the default upstream for the branch is not defined, add <code> -u </code> flag to the push command. The flag sets default upstream for the branch.

7. Submit your change to the openucx/ucx by [opening a pull request](https://help.github.com/articles/using-pull-requests/). After submitting the PR, the code is reviewed by the reviewers/maintainers. Once the 
reviewers and authors reach an agreement, the author requests the maintainer to 
merge the changes.

8. Delete the branch: ```git push origin :topic/bugfix_123```

### Squashing PR with Merge Commits in Git History ###
Let's say we have a PR that conflicts with `master` and we've merged with `master` in order to resolve,
then, we've added a few more commits. 
Now, the PR has been approved and we need to squash our commits, we have some commits coming from the merge we did earlier in our git history making it a non-trivial squash.
The git tree would probably look like this:
```mermaid
  graph TD;
      A-->B;
      Merge_Parent_From_Master-->Merge;
      B-->Merge;
      Merge-->C;
      C-->D;
```

What we want is to have a single commit containing all of our changes as a child of `Merge_Parent_From_Master`:
```mermaid
  graph TD;
      Merge_Parent_From_Master-->id2([A with changes from B,C and D squashed]);
```


1. `git reset --hard <A - first commit in PR>`
1. `git checkout <D - last commit in branch> -- .`
1. `git status # should show all the files that have been modified between your first commit A and last commit D`
1. `git commit --amend # Add the changes to A` 
1. Find the parent of the merge commit, you can use:
`git log --graph --oneline <D - last commit>`
1. `git rebase <parent of the merge commit> # commit A should be the child of the merge commit parent`
1.  resolve conflicts if there are any  and then `git add <files which had conflicts>`
1. `git checkout <D - last commit> -- .`
1. rebase --continue
1. `git log --graph --oneline # should show A as the child of the merge commit`
1. if everything is as it should be, and approved, you can `git push -f`

More details here:
* http://scottchacon.com/2011/08/31/github-flow.html 
* https://github.com/blog/1124-how-we-use-pull-requests-to-build-github 


## Code reviews ##

1. One or more of UCX maintainers has to approve (:+1:) the PR in order to merge it.

1. Before requesting a review, please make sure the automatic tests pass.  
   See the [[UCX Testing Procedure]]

1. PRs which are waiting for review should be marked with the label "Ready for review". It's also advisable to tag the relevant reviewer.

1. PRs which were reviewed and currently waiting for a fix and/or response, are marked with "Waiting for Author Response".

## Reviewers ##

Everybody are welcome to post comments on every PR.
However a final approval should be given by the maintainers.
Also, changes which affect API (especially UCP API) should be coordinated with UCX users and approved by all maintainers.


List of maintainers:
* [shamisp](https://github.com/shamisp)
* [tonycurtis](https://github.com/tonycurtis)
* [yosefe](https://github.com/yosefe)

Primary reviewers per component:
* UCP: [brminich](https://github.com/brminich), [dmitrygx](https://github.com/dmitrygx)
* UCS: [brminich](https://github.com/brminich), [hoopoepg](https://github.com/hoopoepg)
* UCM: [hoopoepg](https://github.com/hoopoepg)
* UCP/wireup: [evgeny-leksikov](https://github.com/evgeny-leksikov), [dmitrygx](https://github.com/dmitrygx)
* UCT/rdmacm: [evgeny-leksikov](https://github.com/evgeny-leksikov)
* UCT/ib: [Artemy-Mellanox](https://github.com/Artemy-Mellanox), [brminich](https://github.com/brminich)
* UCT/shm: [hoopoepg](https://github.com/hoopoepg)
* UCT/tcp: [dmitrygx](https://github.com/dmitrygx)
* Cuda: [Akshay-Venkatesh](https://github.com/Akshay-Venkatesh), [bureddy](https://github.com/bureddy)
* uGNI: [MattBBaker](https://github.com/MattBBaker)
