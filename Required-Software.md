The Bay Vista site is created using several different software packages. Many of these can be obtained by using the utility program [Chocolatey](https://chocolatey.org/), and where there are non-self-updating applications, this is the preferred method, as `choco upgrade all` run regularly will keep these utilities up to date. `choco` commands should be run from an administrative PowerShell prompt (right-click PowerShell icon, select "Run as Administrator"). _(The installation instructions below assume Chocolatey has been installed.)_

## Editing Content

### Hugo

Hugo generates the Internet-facing website from the source files in the `/site` directory. It can also serve the site from a maintainer's machine, so changes can be reviewed before they are pushed.

**Application Site**: <https://gohugo.io>

**Chocolatey Install**: `choco install hugo`

### Visual Studio Code

Pages for the site and podcast episodes are created in Markdown, and Visual Studio Code ("Code" hereafter) is a great way to edit these files, as well as manage the other files in the repository.

**Application Site**: <https://code.visualstudio.com/>

**Installation**: It is a self-updating program, and as of this writing, download links are clearly present on the application site. The "user install" is fine, and installs Code in such a way that administrative privileges are not required for it to be updated.
