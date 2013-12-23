<table>
    <tr>
        <td>RIOT-OS version</td>
        <td>number of files (1)</td>
        <td>lines of code (w/o docs) (2)</td>
        <td>development time</td>
        <td>commits (3)</td>
        <td>diffstat (4)</td>
    </tr>
    <tr>
        <td>2013.08</td>
        <td>2774</td>
        <td>273791 (42989)</td>
        <td>---</td>
        <td>---</td>
        <td>---</td>
    </tr>
    <tr>
        <td>2013.12</td>
        <td>3071</td>
        <td>315921 (79720)</td>
        <td>120 days</td>
        <td>584</td>
        <td>655 files changed, 59590 insertions(+), 17450 deletions(-)</td>
    </tr>
</table>

1. `find . -type f -not -regex '\./\.git/.*' | wc -l`
2. `find . -type f -not -regex '\./\.git.*' | xargs cat | wc -l; echo "($(find . -name *.[hcS] -not -regex '\./\.git.*' | xargs cat | wc -l))"`
3. `git log --no-merges --pretty=oneline A..B | wc -l`
4. `git diff --shortstat A..B`