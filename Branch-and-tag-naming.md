Discussion:

For as long as possible, I'd like to try and keep master linear (no rebases).  This broke down in the 0.62 series when there was a massive post-release destabilization commit.  I'll think again if this happens.

If there is another point release (p0.62 was a small point release after p0.61) to deal with new issues, I will try and backport them.  Also, being much more aggressive about backporting "safe" looking fixes from trunk (cherry-picking?), to reduce the divergence for next PuTTY release.

Branches:
 * **master**: What I believe will constitute the next stable release of PuTTYTray, atop stable PuTTY.
 * **master-p0.62**: What master looked like when the p0.62-codeline was abandoned.
 * **svn**: A `git-svn` mirror of [PuTTY's trunk](svn://svn.tartarus.org/sgt/putty), updated manually.

All branches are likely to be rebased, so try and base any work off a tag:

Tags:
 * p0.62: Tags of actual PuTTY source releases, checked manually to ensure that they align with SVN.
 * p0.62-t010: Tags of PuTTYTray.  p0.62-t010 indicates the tenth release of PuTTYTray, and that it's based upon PuTTY 0.62.
 * svncheck9096: Manually checked PuTTY SVN against signed daily source drops, at revision 9096.