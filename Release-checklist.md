* Calculate `$VERNUM`
* Create `$VERNUM` folder for putty.exe, pageant.exe, putty.pdb.7z, x64/putty.exe and x64/putty.pdb.7z
 * Build x86: `perl mkfiles & cd windows & clean & build-release $VERNUM`
 * Build x64: `perl mkfiles & cd windows & clean & build-release $VERNUM`

* Test, and check version numbers and file types.
* `sha256sum p* x64/p* | clip`
* `git tag -u779BA9B2 $VERNUM`: `$VERNUM, as released`, + hashes.
* Upload to https://puttytray.goeswhere.com/download/
* Push the tag
* Edit version numbers, including in the JS and the symlink, on the website
* Commit the website
* Push the website
* Upload to github
* Update the release checklist
* Spam!

