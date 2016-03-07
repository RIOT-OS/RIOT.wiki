# Continuous Integration Task Force (CITF)

__Members__:

* [Kaspar Schleiser](https://github.com/kaspar030) (_Shepherd_)
* [Sebastian Meiling](https://github.com/smlng)


## Charter

The primary goal of _CITF_ is to improve on the current situation of automated builds and tests for RIOT OS, aka. _continuous integration_. 

## Work Items and Milestones

### WP1
* __W1__ Define mandatory and optional CI requirements
  - due: March 2016
* __W2__ Select and evaluate candidates for a RIOT CI
  - due: April 2016 
* __M1__ Final decision on RIOT CI framework
  - due: May 2016

### WP2
* __W3__ Plan CI hardware and system architecture
  - hardware for CI master and slaves
  - linux distro, e.g. CentOS7, Debian, Ubuntu LTS
  - virtualization? VMs, container 
* __W4__ Setup and deploy RIOT CI framework
* __W5__ Test and evaluate CI implementation
* __M2__ CI ready to replace Travis

***

## W1 - Requirements

Work item 1 defines mandatory and optional requirements, they are listed in the following subsections. To avoid confusion each point _should_ be briefly explained.  

### mandatory
* builds RIOT
* fast and scalable
  - master-slave architecture to scale-out
  - allow for multiple, parallel job exec
* stable and reliable
  - should run 24/7
  - regular updates
* github-integration
  - monitors github for changes
  - i.e., commits, pull request
* user management
  - log into CI with different roles, e.g. admin, user
  - grant rights to view, create, modify, delete jobs
  - grant rights to add, remove CI slaves
* web interface
  - view CI jobs, even without login

### optional

* run tests on real hardware

## W2 - CI candidates

Let's keep an open mind here and list any viable candidate, even if we have valid (but personal) objections on a certain software. For starters and some initial pointers there is an overview on [Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software).

### Overview

- [Buildbot](http://buildbot.net)
- [CruiseControl](http://cruisecontrol.sourceforge.net)
- [Jenkins](https://jenkins-ci.org)
- [Kaspars CI](https://github.com/kaspar030/riot-ci)
- [Strider](https://github.com/Strider-CD/strider)

### Evaluation