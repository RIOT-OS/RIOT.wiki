# guidelines for reviewing Pull Requests (__DRAFT__)

## General

- PR's are supposed to be small. If you're missing a feature, but the PR is useful as is, the feature should go into another PR.
- Don't do "while you're at it, you could also change X". It is hard enough to get a PR merged. Either something needs to be done for a PR to make sense, or it can wait. Best is to just open another PR yourself and do the change.
- Acknowledge explanations given to your comments. "What is this line for?" "blah blah" "ok"

## Check the CI!

Usually, thorough testing of a PR includes local compiling / testing. But as our nice CI does the compiling for us, that can save a lot of time. Still, merging a PR should include taking a look at the CI's output for all but the most trivial PR's, especially if e.g., an application is new, or a Makefile was changed. Check if the application is (still) compiled, and compiled for the right boards.

## CI green doesn't mean merge!

Even if the CI's output is OK, we don't necessarily want the PR's change, for numerous reasons:

- code size
- memory usage
- complexity
- portability
- maintainability
- code duplication
- license
- general architecture

The main lesson to learn is that we're not working to get the CI to pass, but to build the most awesome OS. The CI is just one of many tools. It can do a lot of dumb, static checking, but it is still us as developers who have to make the higher-level checking.