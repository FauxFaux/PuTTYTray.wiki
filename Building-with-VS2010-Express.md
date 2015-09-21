# This is outdated.  The VS project files are no-longer shipped, and must be generated, which is quite involved.

## There is a [hard-mode build guide for VS2015](https://github.com/FauxFaux/PuTTYTray/wiki/Building-with-VS2015-Community), which you can use instead.

1. [Download Visual C++ 2010 Express](http://www.microsoft.com/visualstudio/eng/products/visual-studio-2010-express)
![VS 2010 Express download page](https://puttytray.goeswhere.com/g/vsexpress/1-expressdownload.png)

2. Install it.  All of the default options are fine.  It will tick through quite a few steps.
![Visual C++ 2010 installer](https://puttytray.goeswhere.com/g/vsexpress/2-installing.png)

3. Install [Github for Windows](http://windows.github.com/)
![Github for Windows install](https://puttytray.goeswhere.com/g/vsexpress/4-gh-install.png)

4. Clone in Windows from Github.
![Clone in Desktop](https://puttytray.goeswhere.com/g/vsexpress/3-gh-clone-windows.png)

5. Open project directory from Github for Windows.
![open in explorer button in GHFW](https://puttytray.goeswhere.com/g/vsexpress/5-gh-open-in-explorer.png)

6. Double-click `putty.sln`, the PuTTY Microsoft Visual Studio Solution.
![putty.sln in Explorer](https://puttytray.goeswhere.com/g/vsexpress/6-putty-sln.png)

7. Right click "putty" in the tree on the left, and select "Start new instance" from the "Debug" submenu.
![Start new instance for putty](https://puttytray.goeswhere.com/g/vsexpress/7-putty-start-debugging.png)

8. Tada!
![PuTTY running in the debugger](https://puttytray.goeswhere.com/g/vsexpress/8-it-works.png)

9. Use "quick find" (ctrl+f) in "Entire Solution" to search for "Basic options":
![find in files, not quick find, ho ho](https://puttytray.goeswhere.com/g/vsexpress/9-find-files.png)

10. Open the result by double-clicking on it in the Find Results pane
![Find Results](https://puttytray.goeswhere.com/g/vsexpress/10-find-result.png)

11. Change the string however you feel, and run again (as per step 7) to see the result
![the descriptions bar has a "woo!" in it](https://puttytray.goeswhere.com/g/vsexpress/11-woo.png)

13. Commit.
![GHFW commit dialog](https://puttytray.goeswhere.com/g/vsexpress/12-commit.png)

14. Change the whitespace settings so you can see what you're doing.  PuTTY expects you to use a "tab size" of 8, and an "indent size" of 4.  For this reason, it's probably better to set it not to use tabs.
![VS2010 tab settings dialog](https://puttytray.goeswhere.com/g/vsexpress/14-tabsettings.png)