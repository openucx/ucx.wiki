UCX uses Git for source code management, Jenkins for continuous integration, and Google’s C++ test framework  for unit testing.

### The Workflow ###
1. [Fork the project] (https://help.github.com/articles/fork-a-repo/)

2. Clone the code from the newly created fork: ```git clone <XXXX>```

3. Create a new branch for your bugfix, feature, or whatever. Everything is branch: ```git branch topic/bugfix_123``` ( Alternatively, you may fork the main tree and work there. This is really up to user.)

4. Switch your workspace to a newly created branch: ```git checkout topic/bugfix_123```

5. Edit code: ```vim XXXXX.c```

6. Commit your changes: ``` git commit .```

7. Push the code to the '''upstream''' topic/bugfix_123 branch: ```git push origin topic/bugfix_123 ```
If the default upstream for the branch is not defined, you may use add <code> -u </code> flag to the push command. The flag sets default upstream for the branch.

8. [Open pull request] (https://help.github.com/articles/using-pull-requests/)
The UCX developers should review, comment and give :+1: on the code. Once you have a consensus, ask (re-assign the ticket) the '''maintainer''' (ucx github user) to merge your changes.

9. Delete the branch: ```git push origin :topic/bugfix_123```

More details here:
* http://scottchacon.com/2011/08/31/github-flow.html 
* https://github.com/blog/1124-how-we-use-pull-requests-to-build-github 


## General guidelines ##

1. Please follow the [code style](https://github.com/openucx/ucx/blob/master/doc/CodeStyle) and [logging style](https://github.com/openucx/ucx/blob/master/doc/LoggingStyle)

1. Everything should be submitted as a pull request ("PR") from a branch.  
   NO DIRECT PUSH TO MASTER!

1. If you need to fix your PR, there are 2 options: amend (replace) your commit, or add new commit with fixes.  
  * Before anyone has posted comments on the PR, it's allowed to amend.  
    Example: Fixing bugs found in automatic tests.
  * If some comments have been posted, the fixes should be in a new commit.  
    Reason: Replacing the commit discards the comments.

## Code reviews ##

1. One or more of UCX maintainers has to approve (:+1:) the PR in order to merge it.

1. Before requesting a review, please make sure the automatic tests pass.

1. PRs which are waiting for review should be marked with the label "Ready for review". It's also advisable to tag the relevant reviewer.

1. PRs which were reviewed and currently waiting for a fix and/or response, are marked with "Waiting for Author Response".

## Reviewers ##

Everybody are welcome to post comments on every PR.
However a final approval should be given by the maintainers.
Also, changes which affect API (especially UCP API) should be coordinated with UCX users.

List of maintainers:
* `shamisp` - Pavel Shamis, ARM
* `yosefe` - Yossi Itigin, Mellanox
* `alex-mikheev` - Alex Mikheev, Mellanox
* `alinask` - Alina Sklarevich, Mellanox
* `manjugv` - Manjunath Gorentla Venkata, ORNL
* `MattBBaker` - Mathew Baker, ORNL
* `hppritcha` - Howard Pritchard, LANL

Primary maintainers per component:
* UCP: `yosefe`, `shamisp`.  
  *Note* changes in UCP require an approval from at least 2 organizations.
* UCS, UCT: `yosefe`, `shamisp`
* UCT/ib: `yosefe`, `alex-mikheev`
* UCT/shm: `alinask`, `shamisp`, `manjugv`
* UCT/uGNI: `hppritcha`, `manjugv`, `MattBBaker`