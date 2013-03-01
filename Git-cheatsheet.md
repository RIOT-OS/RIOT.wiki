# Git cheatsheet

## How to checkout the (read-only) git repository

<pre>
git clone http://ukleos.org/git/ukleos
</pre>

If you require write access, please contact the RIOT-team via email.

## Switch from read-only to read-writable repository

Edit the file @.git/config@ within your local repository and replace
<pre>
    url = http://ukleos.org/git/ukleos
</pre>
by
<pre>
   url = ssh://<USER>@ukleos.org:2222/home/git/ukleos
</pre>

## How to track a branch

Example for the stable branch:

<pre>
git branch --track stable origin/stable
</pre>

## How to create a release

* (Examples are for release 0.01a)

# Tag it using git tag:
<pre>
  git tag -s 0.01a
</pre>
# Export the tag:
<pre>
  git archive --format=tar --prefix=ukleos-0.01a/ 0.01a | gzip > ukleos-0.01a.tar.gz
</pre>