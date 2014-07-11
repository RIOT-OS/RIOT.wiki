1. Check if your code follows the [[Coding Conventions]]. If the code does
   not comply these style rules, your code will not be merged.

2. Create a new branch in your own fork for every new feature or fix.
   Then create the pull request from this branch, once you completed your
   task (feature or fix). Every commit in this branch will be added to the
   pull request. Use [[Labels]] to classify your pull request.

3. The master branch should always be in a working state. The RIOT
   maintainers will create release tags based on this branch, whenever a
   milestone is completed.

4. New features and fixes will always be submitted as pull requests. A pull
   request will be merged if the RIOT maintainers acknowledge the request.
   Before it will get merged, the pull request has to stay open long enough
   to discuss possible issues, but no longer than 30 days. The more extensive
   the changes in the pull request, the more time should be given for
   discussion.

5. Comments on a pull request should be added to the request itself, and
   **not** to the commit.

6. Only RIOT maintainers have commit rights to the main RIOT repository.
    However, even they have to create pull requests to submit their changes. A
    RIOT contributor cannot acknowledge his own pull request. All current RIOT
    maintainers are listed in the wiki.

7. Keep commits to the point, e.g., don't add whitespace/typo fixes to other
   code changes. If changes are layered, layer the patches.

8. Describe the technical detail of the change(s) as specific as possible.

9. When updating a pull request, push the changes as individual commits so the
   reviewers can tell how their comments have been addressed. (I.e. Refrain from
   squashing/amending changes to the pull request immediately.)

   E.g.: "address comment by @UserName - fix license header
          comment URL"

   Once the pull request gets acknowledged, these follow up commits can be squashed
   in a reasonable manner before merging.

10. Closing an issue or pull request must always be accompanied by a comment indicating why it gets closed.

### RIOT maintainers
Current RIOT maintainers are:
* Heiko Will
* Thomas Hillebrandt
* Kaspar Schleiser (https://github.com/kaspar030)
* Stefan Pfeiffer (https://github.com/StefanPfeiffer)
* Stephan Adler
* Oleg Hahm (https://github.com/OlegHahm)
* Martine Lenders (https://github.com/authmillenon)
* Ludwig Ortmann (https://github.com/LudwigOrtmann)
* Thomas Eichinger (https://github.com/ThomasEichinger)
* Christian Mehlis (https://github.com/mehlis)
* Alaeddine Weslati (https://github.com/AlaeddineWeslati)
* Kévin Roussel (https://github.com/rousselk)
* Hauke Petersen (https://github.com/HaukePetersen)
* Martin Landsmann (https://github.com/BytesGalore)
* René Kijewski (https://github.com/Kijewski)