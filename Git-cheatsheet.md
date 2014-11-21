# Git cheatsheet

## How to checkout the (read-only) git repository

<pre>
git clone git://github.com/RIOT-OS/RIOT.git
</pre>

If you require write access, please contact the RIOT-team via [email](mailto:riot@riot-os.org).

You may additionally want to checkout the platform configuration and initialization code from 
<pre>
git clone git://github.com/RIOT-OS/boards.git
</pre>
or
<pre>
git clone git://github.com/RIOT-OS/thirdparty_boards.git
</pre>

Exemplary projects can be found in the projects repository:
<pre>
git clone git://github.com/RIOT-OS/projects.git
</pre>

## Switch from read-only to read-writable repository

Edit the file @.git/config@ within your local repository and replace
<pre>
    url = git://github.com/RIOT-OS/RIOT.git
</pre>
by
<pre>
   url = git@github.com:RIOT-OS/RIOT.git
</pre>

## How to track a branch

Example for the stable branch:

<pre>
git branch --track stable origin/stable
</pre>

## How to create a release

* (Examples are for release 0.01a)

#### Tag it using git tag:
<pre>
  git tag -s 0.01a
</pre>
#### Export the tag:
<pre>
  git archive --format=tar --prefix=riot-0.01a/ 0.01a | gzip > riot-0.01a.tar.gz
</pre>

## colored diff

To have a colored output for all git projects execute:
```bash
git config --global color.ui auto
```
If you only want a colored output for your current git project, then omit the `--global` attribute.

This also shows whitespace errors in red.

## How to rebase your master on a current RIOT master
To rebase your master, local and remote, on the current RIOT master:
* switch to your master branch, i.e. `git checkout master`
* apply `git pull --rebase https://github.com/RIOT-OS/RIOT.git`, to receive all changes from the RIOT master
* and finally push your local rebased master to your repository, i.e. just `git push`

## How to rebase a branch on the current RIOT master
To rebase your specific branch, local and remote:
* rebase your master, as described above
* switch to the branch you want to perform a rebase, e.g. `git checkout my_cool_branch`
* apply `git rebase master`
  * solve appearing conflicts if happen
* and if everything is done apply `git push -f` to update your repository with the rebased branch  
 _note: if not using the `-f` (force) option, git will complain your local branch diverges with your remote branch, and suggests you to first pull the changes_ (which usually would be **not** what you want)