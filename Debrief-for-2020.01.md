# Summary

 - Quite a big release.
 - Testing automation make release testing much easier.
 - Code/Area maintainers make release testing/debugging easier.
 - Lets automate release tests, task force of: old + new + future manager ??
 - Release-manger should be able to reschedule PR's

# feature freeze

- Regarding dates:

   - soft freeze ... didn't seem that important
   - hard freeze on the 1st
   - release on the last day of the month

The line between soft and hard feature freeze is a bit bury. More important to have a lot of time before release to concentrate on bug fixes.

- release manager powers: should have the right to re-schedule PR's:

  - some days before soft feature freeze
  - from soft feature freeze to release

- sprint days are useful
  - there should always be a hack and ack before soft freeze

- step out of the box for reviewing, ask a lot of questions but trust the contributor

# Release testing

In my experience this is the part where the release manage does most of the work. Testing is heavily release-manager based. This is not necessarily bad, test automation have made this easy and when there is an implicit `area` maintainer because:

1. some help with testing
2. they are responsive for debugging

This made release testing easy in the sense that when it didn't work, someone else took care of it, and that is fine (specially when automated that become easy to run).

The issue was with cases were the initial contributor was unresponsive.

**conclusion**: when there is an implicit area maintainer with a **well defined** area release testing goes smoothly.

# Automation is worth it

I expanded on @jia200x test script and although it took some work, it allowed me to do some release-testing
previous to soft feature freeze to test High impact PR's , It made me confident on merging difficult PR's even
if close to the deadline.

We need a common base, lets push [riotnode](https://github.com/RIOT-OS/RIOT/pull/10949), it worked well for me!

# Prep for release

- Take a look at deprecation at the start of the release (I did it too late)

- Requesting High Priority PR's was useful to point to PR's that the community though where interesting but timing wise it didn't work. It could be good to ask people this more often, e.g. monthly basis.

- reiterate on @kbm2a pint "Useful to have previous release managers available for private unicast questions."

# Stale bot

First release with a 'normally' active stale bot: normal amount of PR;s

- 11 [[Stale PRs|Stale-PRs-for-2020.01]] pr's marked as stale during the release cycle
- 18 [[Closed Stale PRs|Closed-Stale-PRs-for-2020.01]] pr's marked as stale and closed during the release cycle
- 01 [[Stale Issues|Stale-Issues-for-2020.01]] issues's marked as stale during the release cycle
- 13 [[Closed Stale Issues|Closed-Stale-Issues-for-2020.01]] issues's marked as stale and closed during the release cycle
