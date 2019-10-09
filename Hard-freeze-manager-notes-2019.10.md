This page includes notes for management of the hard freeze for [[2019.10|Release:-2019.10]].

# To Do
* Make a 2nd pass on 2019-10-09 at removing PRs that won't get completed. Only bug fix PRs should be left.
* Review @miri64 release PR [#138](https://github.com/RIOT-OS/Release-Specs/pull/138) on IP fragmentation
* Review dump-issues PR
* Be sure to merge #12190.
* Create release branch on 2019-10-10. Run `riot-release-manager feature-freeze yyyy.mm`. This script should create a testing issue in the release specs repository.
* Send message on freeze.
* Send message to maintainer's list asking for help with testing.

# Blog
All times UTC.
## 2019-10-09
### 16:00
Made another pass through open PRs for 2019.10. There are three remaining:
* #12405 gnrc_netif: avoid deprecated as source addresses, don't prefer them!
* #12375 tests: prepare for RIOT-OS/Release-Specs#137
* #12290 pkg/oonf_api: deprecate package

### 12:45
Took a high level look at release specs. Also reviewed release spec PR #138 for IPv6 fragmentation.

### 10:00
Reviewed and approved #12389 to deprecate emb6.

## 2019-10-08
### 10:50
Added the "three pushes and you're out" guideline to the Preparation section of the [[Managing a Release|[draft]-Managing-a-Release]] wiki page.
### 10:00
Started with 65 PRs for release, reduced to 29 by pushing off [[staled milestone PRs|Stale-PRs-for-2019.10]]. These PRs no longer have a milestone by the "three pushes and you're out" guideline.