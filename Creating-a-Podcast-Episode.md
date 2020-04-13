If you have not [created an audio file](./Creating-Podcast-Audio) yet, start there first.

# Creating the Episode File

If you are not performing these steps on Sunday, see [below](#notes) for an important note.

- [ ] Open a PowerShell window.
- [ ] `cd` to the location of the `/site` directory on your computer.
- [ ] Enter `hugo new podcast/YYYY/the-title-of-the-message.md` _(where YYYY is the full year, and the latter part is the title of the message in all lower-case, with dashes instead of spaces)_.
- [ ] Open Visual Studio Code, and the project. (From the existing PowerShell window, typing `code .` will open that directory.)
- [ ] Locate the file created by the `hugo` command above; for this example, it is located in `content/podcast/YYYY` and should be named `the-title-of-the-message.md`.
- [ ] Double-click the file to open it.
- [ ] Ensure that the title came across properly. If it looks good, you can skip the rest of this and move to the next one.
    - [ ] If the title has punctuation, you can enter it there; if the title has a colon in it, you'll need to enclose the entire title in `"` characters. (See `2014/dragnet-just-the-facts.md` for an example.)
    - [ ] If you have changed the title, consider adding a `slug:` entry; that specifies what the URL will actually be. (See `2019/a-visit-from-paul.md` for an example of when that may be useful.)
- [ ] Fill out the `length:` and `duration:` fields under the `episode:` heading.
    - From Windows Explorer, right-click the generated podcast `.mp3` file and select "Properties".
    - From the "Size" line _(**not** "Size on disk")_, enter the number into the `length:` field, excluding commas. (ex. "Size: 15.5 MB (16,268,951 bytes)" should be written `16268951`.)
    - Click the "Details" tab of the properties window, and look for the "Length" field under the "Media" heading. Use this value to fill in the `duration:` field, keeping the quotes around the value.
    - Click "OK" on the properties window to close it.
- [ ] Enter the reference passage for the sermon beside the `passage:` field (ex. `Genesis 1:1-4`). _(This is free-form text; see `2019/a-visit-from-paul.md` for an example where something other than an actual passage is entered.)_
- [ ] Add external resources for the message (under the `resources:` heading). _(Note that these only affect the display of the page on the site, so they do not have to filled out to publish the podcast episode.)_
    - [ ] If there is a YouTube playlist of songs to accompany the message, add the playlist ID in the `playlist:` entry. _(A blank entry is part of the default template.)_
    - [ ] If there is a sermon video, put the YouTube video ID in a `sermon_video:` entry.
    - [ ] If there is a full-service video, put the YouTube video ID in a `service_video:` entry.
    - [ ] If there are none of the above, delete the `resources:` block.
- [ ] Below the dashes, write a two to three sentence summary of the sermon. This appears on the website and in the RSS feed, so check it to ensure it is grammatically correct, free from spelling errors, etc. The text area has full Markdown support.
- [ ] Save the file.

# Verifying the Change

- [ ] From that same PowerShell window (that should still be in the `/site` directory), enter `hugo server -F`. (uppercase F)
- [ ] Open a browser and navigate to `http://localhost:1313`.
- [ ] The sermon should show on the home page under the "Our Latest Message" section.
- [ ] Click the link to go to the episode page. Ensure that the URL is what you want it to be, and that the audio file appears (it should show the duration). Also, take the time to read through the summary with fresh eyes.
    - If you need to make changes, you can go back to Code, make the changes, and save the file. The browser should refresh and display the changes you just made.
- [ ] Once you are satisfied, go back to the PowerShell window and press `Ctrl`+`C` to stop the Hugo server.

# Committing the Change

- [ ] Open GitHub Desktop.
- [ ] Ensure only the file is checked. _(If you have other changes pending, see the second [note below](#notes).)_
- [ ] Below the list of changed files, in the first box (the smaller one), enter the date of the message in military form (ex. 12 May 2019). This will make it easy to identify the commit where a particular service's sermon came into the repository.
- [ ] Click the "Commit to master" button at the bottom of that column.
- [ ] In the toolbar, the third item over should now say "Push origin". Pressing this button will send the change to GitHub, where an automated process will make the change live on the site.

# Conclusion

In the case of the podcast, if this process is done on Sunday, it will not yet show. (The `-F` on the Hugo serve command tells it to also generate future posts.) There is a scheduled build of the site that happens just after 7am on Monday mornings, and when this job completes, the site will look as it did during the "verify" step.

# Notes

1. This is designed to be run on a Sunday, targeting a Monday 7am post time. If you are not doing this on Sunday, you may need to adjust the dates generated by `hugo new`.
2. It's best to only change one thing at one time. While you can have other content changes on your computer that you are not ready to make live on the site, it's best to do this process from a clean sandbox. If you know that, and are confident that you are good to commit just the podcast episode file, go for it.

