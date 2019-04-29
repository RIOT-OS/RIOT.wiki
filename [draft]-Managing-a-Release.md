This is a short guide that helps you to manage a release in RIOT. Note that you also can use the [`riot-release-manager` tool](https://github.com/RIOT-OS/RIOT-release-manager) to do most of what is described here.

# Preparation
A good time to start preparing for the release is the beginning of that month where the release should take place. Keep track of open pull requests and issues, especially of those marked with the Milestone label for the imminent release. This is a good time to clean up the GitHub repository and get rid of outdated, redundant or already fixed pull requests and issues.

Get in contact with the maintainers, discuss ongoing development and generate a **short** and realistic list of wanted features which should be published to the maintainers mailing list, on agreement. It is worth it to ask around for planned holidays to estimate an appropriate timetable. You should announce a date for the feature freeze and the estimated release date on all mailing lists.

During the month of release you should keep track of the development progress, coordinate between pull requests and help to get candidates merged. Shortly before feature freeze you should postpone pull requests that will (obviously) not make it until feature freeze. This SHOULD NOT be commented. 

# Feature Freeze and Testing
When feature freeze emerges there should be at most bugfix pull requests open with a label for this release. Ideally but not mandatorily, these were merged before the first release candidate goes out. 

```bash
riot-release-manager feature-freeze yyyy.mm
```

If you decide to go manual, generate the release branch and git tags in the following way:
- Clone the RIOT repository via ssh: `git clone git@github.com:RIOT-OS/RIOT.git`
- Create a annotated tag that acts as starting point for the next release and a reference point for the `RIOT_VERSION` macro in master: `git tag -m "Development branch towards yyyy.mm release" <yyyy.mm-devel>` where the date should be the date of the **next** release
- And push this tag via `git push origin <yyyy.mm-devel>`
- Checkout a new branch: `git checkout -b <yyyy.mm-branch>` where the date should be the date of the **current* release
- Push this branch to remote: `git push origin <yyyy.mm-branch>:<yyyy.mm-branch>`
(Please note that you need a [PubKey](https://github.com/settings/keys) assigned to your account and obviously you need to be a [RIOT maintainer](https://github.com/orgs/RIOT-OS/teams/maintainers))
- Configure the branch protection of that branch on GitHub at https://github.com/RIOT-OS/RIOT/settings/branches/yyyy.mm-branch (replace `yyyy.mm` with proper release); the following configuration should suffice (note the push rights for Maintainers so you can push the final release commit later!):
![RIOT release branch configuration](release-branch-config.png)
  Note also: even if other status checks or CI servers are activated, only Murdock needs to be activated for required checking
- Next, create a (**lightweight**; so no `-a` parameter, otherwise the version string in master will point to this tag!) tag for the first release candidate: `git tag <yyyy.mm-RC1>`
- And push this tag via `git push origin <yyyy.mm-RC1>`

In the RIOT [Release Specs](https://github.com/RIOT-OS/Release-Specs/issues) repository create a new issue containing checkboxes for all release tests (have a look at closed issues from previous releases). A pointer to the release candidate and the issue for tracking testing efforts should be sent to the mailing lists with a request for help.

In case there are bugfixes that should go into the release, these need to be ported back by also providing a pull request against the release branch (created above). In that case, a new release candidate needs to be tagged, a new issue needs to be created in the [Release Specs repository](https://github.com/RIOT-OS/Release-Specs/issues) and testing starts from the beginning (as described above). The release candidate is ready to release once all tests passed. This can be done with the release manager tool as well:

```bash
riot-release-manager rc yyyy.mm
```

As there are "always" known issues, and deadlines need to be satisfied, it is possible to abstain from backporting and re-testing iteratively, and list the issue as known in the release notes (see below).


# Actual Release
Once a release candidate passed all tests you are ready to create the release notes. Open an etherpad and list new features, major improvements and features as well as known issues as done in [previous releases](https://github.com/RIOT-OS/RIOT/blob/master/release-notes.txt). Make sure the line length is about 90 characters. You should share this pad with other maintainers and give them some time for review. Alternatively you can open a pull request with your notes and discuss there. But the former has proven well so far.

Now the notes need to go into the [release-notes](https://github.com/RIOT-OS/RIOT/blob/master/release-notes.txt) archive and must be appended on RIOT master as well as on the release branch. Both can be done via pull requests.
The list of contributors can be deduced from `git shortlog --no-merges -n -s OLD_RELEASE..RELEASE_BRANCH  | cut -f 2 | sort`  after removing duplicates.

Create a `VERSION` file in the base of the repository with the release version with the following content and do a PR on the release branch.

    RIOT_VERSION = YYYY.MM

We maintain a Release statistic where you should add numbers from the previously created release. To get these numbers in a formatted way, simply execute [`./dist/tools/release-stats/release-stats.sh <old><new>`](https://github.com/RIOT-OS/RIOT/blob/master/dist/tools/release-stats/release-stats.sh) and copy paste the outcome to the table on our [Release statistics](https://github.com/RIOT-OS/RIOT/wiki/release-statistics) wiki page.

Then run the command

```bash
riot-release-manager release yyyy.mm
```

If you want to release manually, tag this release as you did for the release candidate, except that you should sign it (`git tag -s yyyy.mm`). Only tag it `yyyy.mm` this time. Additionally, to assure our users that the release wasn't messed with by third parties it also needs to be [signed with GPG](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work). You might also need to configure your [`gpg.program`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-gpgprogram) if you are using any other command for GPG than `gpg` (e.g. `gpg2` on newer Ubuntu versions). For the signature to be visible in GitHub it is advised that you also [upload your GPG public key to GitHub](https://help.github.com/articles/adding-a-new-gpg-key-to-your-github-account/).

Now that everything is ready, create the release. This can easily be done via GitHubs web interface. In the [RIOT](https://github.com/RIOT-OS/RIOT) repository click on *Releases->Draft a new release*. Assign the tag you previously created and signed, set title `RIOT-<yyyy-mm> and paste the release notes below. Et voilà, that's the release.

Finally, inform all RIOTers about the release via mail on all lists.

# Applications repository

Don't forget to update the submodule in the [applications repository](https://github.com/RIOT-OS/applications) and test if the applications still work.

