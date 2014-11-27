This page acts as a hub for all wiki pages which are related to the new proposed test system for RIOT.

* [[Requirements and challenges|RIOT's-new-test-system:-requirements-and-challenges]]
* [[Overview of the proposed architecture|RIOT's-new-test-system:-overview-of-the-proposed-architecture]]
* [[Current test coverage matrix for core and sys modules|RIOT's-new-test-system:-coverage-matrix-for-core-and-sys]]

#FAQ
## Will there be any changes to the unit test system?
**No.** Therefore, we highly encourage you to write unit tests according to [[this|Testing-RIOT]] howto. 

## What will change for me as a developer?
* The new system will introduce means to test code which is currently only tested manually.
* You will be able to test hardware dependent code in our distributed test system. For example: our current system doesn't check whether a code change to a transceiver driver which may make sense on one platform renders it unusable on another platform. The new distributed test system should be able
to detect such defects.
* Hopefully, it will also be a system that performs faster by allowing developers/reviewers to selectively run tests which are most relevant for the code change (e.g.: a comment change doesn't require build tests and a change to an application doesn't require driver tests etc.) 

#Meeting minutes
* [Minutes from the dedicated testing meeting on November 19, 2014](https://github.com/RIOT-OS/RIOT/wiki/Virtual-testing-meeting-on-November-19%2C-2014)

#TODO list
* Architecture -> in detail description of components missing
* Test coverage matrix -> sys modules missing

