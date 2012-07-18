Branches:
 * **master**: What I believe will constitute the next stable release of PuTTYTray.
 * **svn**: A `git-svn` mirror of [PuTTY's trunk](svn://svn.tartarus.org/sgt/putty), updated manually.
 * **master-next**: A "direct" rebase of **master** on top of **svn**, which won't compile.  A marker for where to copy new commits on master into next.
 * **next**: Work in progress on top of PuTTY's trunk.  Currently necessary as PuTTY has undergone some post-0.62 destabilisation that breaks everything.
 * **futty**: An (un-reviewed) rebase of FuTTY atop **next**.  Patches will be moving out of here into **next**.

All branches are likely to be rebased, so try and base any work off a tag:

Tags:
 * p0.62: Tags of actual PuTTY source releases, checked manually to ensure that they align with SVN.
 * p0.62-t010: Tags of PuTTYTray.  p0.62-t010 indicates the tenth release of PuTTYTray, and that it's based upon PuTTY 0.62.
 * svncheck9096: Manually checked PuTTY SVN against signed daily source drops, at revision 9096.
