The Bay Vista site is created using several different software packages. Many of these can be obtained by using the utility program [Chocolatey](https://chocolatey.org/), and where there are non-self-updating applications, this is the preferred method, as `choco upgrade all` run regularly will keep these utilities up to date. `choco` commands should be run from an administrative PowerShell prompt (right-click PowerShell icon, select "Run as Administrator"). _(The installation instructions below assume Chocolatey has been installed.)_

## Editing / Managing Content

### Hugo

Hugo generates the Internet-facing website from the source files in the `/site` directory. It can also serve the site from a maintainer's machine, so changes can be reviewed before they are pushed.

**Application Site**: <https://gohugo.io>

**Chocolatey Install**: `choco install hugo`

### Visual Studio Code

Pages for the site and podcast episodes are created in Markdown, and Visual Studio Code ("Code" hereafter) is a great way to edit these files, as well as manage the other files in the repository.

**Application Site**: <https://code.visualstudio.com/>

**Installation**: It is a self-updating program, and as of this writing, download links are clearly present on the application site. The "user install" is fine, and installs Code in such a way that administrative privileges are not required for it to be updated.

### GitHub Desktop

GitHub Desktop provides a graphical way to manage Git-based software repositories. For our purposes, we use it to commit updates to content, and push those to the public site.

**Application Site**: <https://desktop.github.com/>

**Installation**: It is a self-updating program, and the link above has a download link.

## Generating a Podcast Episode

### foobar2000

This is an audio program that also converts among several different types of audio. We use it to rip the audio from the CD recorded during the service to a `.wav` file.

**Application Site**: <http://www.foobar2000.org/>

**Chocolatey Install**: `choco install foobar2000`

### Audacity

Audacity is an open-source audio editing application. We use it, together with the LAME MP3 audio encoding library, to edit the audio and create an `.mp3` file ready for publishing.

**Application Site**: <https://www.audacityteam.org/>

**Chocolatey Install**: `choco install audacity` and `choco install audacity-lame`

### Mp3tag

Mp3tag allows for in-depth editing of the tags associated with an MP3 file. We use it to ensure that each podcast episode has the appropriate information and artwork associated with it, so it looks its best in a variety of players.

**Application Site**: <https://www.mp3tag.de/en/>

**Chocolatey Install**: `choco install mp3tag`

### Azure CLI

The Azure CLI _(Command Line Interface)_ allows people to manage many different aspects of Microsoft's cloud hosting. We use it to upload the completed podcast `.mp3` to the place where it will be served to subscribers.

**Application Site**: <https://docs.microsoft.com/en-us/cli/azure/>

**Installation**: Follow the instructions found at <https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows>. This is also where updates can be downloaded.

**After Installing**:
- Run `az login` to establish credentials via the CLI.
- Update `uploadSermon.ps1` with the storage account currently used for the sermon MP3 files.

### Podcast File Upload Script

There is a script in the `/utils` directory called `uploadSermon.ps1` that uses the Azure CLI to upload the `.mp3` file to its proper location. It must be edited to add an account name and access key. Choose a spot that will serve as the work directory for podcast episodes, and copy it there. You will be given the values to enter in those spots; be sure not to modify the file in the source repository.

Once the file is in place, execute the command `.\Unblock-File -Path .\uploadSermon.ps1` to make it executable.
