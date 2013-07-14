Branches:
 * **master**: What I believe will constitute the next stable release of PuTTYTray, atop stable PuTTY.
 * **svn**: A `git-svn` mirror of [PuTTY's trunk](svn://svn.tartarus.org/sgt/putty), updated manually.
 * **next**: Work in progress on top of PuTTY's trunk.  Currently necessary as PuTTY has undergone some post-0.62 destabilisation that breaks everything.

All branches are likely to be rebased, so try and base any work off a tag:

Tags:
 * p0.62: Tags of actual PuTTY source releases, checked manually to ensure that they align with SVN.
 * p0.62-t010: Tags of PuTTYTray.  p0.62-t010 indicates the tenth release of PuTTYTray, and that it's based upon PuTTY 0.62.
 * svncheck9096: Manually checked PuTTY SVN against signed daily source drops, at revision 9096.
