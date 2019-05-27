_(If you are starting with a `.wav` file instead of a CD, you can skip to [editing the audio](#edit-the-audio).)_

## Rip the Audio from the CD

- [ ] Put the CD in the computer.
- [ ] Open foobar2000.
- [ ] On the menu, click "File" then "Open audio CD...".
- [ ] Select your CD drive and click "Play".
- [ ] Listen to a bit of the sound to ensure the recording is good.
- [ ] Right-click on the track in the playlist, and select "Convert" then "[default]".
- [ ] Enter a name for the file. _(The author uses the date, in `YYYYMMDD` format.)_
- [ ] Wait as the audio is extracted from the CD.
- [ ] Close the "Converter Output" window.
- [ ] Close the "Audio CD" playlist.
- [ ] Close foobar2000.
- [ ] Eject the CD from the computer.

## Edit the Audio

- [ ] Open Audacity.
- [ ] On the menu, click "File" then "Open...".
- [ ] Locate the `.wav` file and open it.
    - If Audacity prompts you to choose between opening it in place or making a copy, select "Make a Copy" and tell it to remember your choice.
- [ ] Click the heading of the area to the left of the sound waves, and select "Split Stereo to Mono".
- [ ] Click the "x" in the upper left-hand corner of the bottom track to delete the channel.
- [ ] Locate the start of the sermon in the file.
    - Generally speaking, the audio will get noticeably louder between the end of the prayer and the beginning of the sermon. `Ctrl`+`3` zooms out on the display, and `Ctrl`+`1` zooms in; these not only help identify volume changes, they can also be used to zoom in for precise selection.
- [ ] Click at the start of the sermon, and click the Play button (green arrow). If you are satisfied with that being the start, continue; otherwise, continue selecting different starting points until you are satisfied.
- [ ] Holding down the `Shift` key, press the `Home` key. Release both keys, then press the `Del` key. This will delete everything before the start of the sermon.
- [ ] Look for a period of silence of at least 2 seconds; listen to ensure that it is actual silence, and does not have coughing or laughter. When you find it, click and drag to highlight the time of silence, then click the "Effect" menu and select "Noise Reduction...". On the window that pops up, click "Get Noise Profile".
- [ ] Find the "Amen" at the end of the sermon, and click just past it (but before the traditional "will you stand..." section begins.) Hold down the `Shift` key and press `End`, then release both and press `Del`. This will delete everything after the sermon.
- [ ] If there were loud pops, the overall quality of the output will be improved if those are deleted before the remainder of the processing is done. Often, selecting just the pop and deleting it removes the pop without sounding strange.
- [ ] Zoom out so that you can see the entire sermon. _(optional)_
- [ ] Press `Ctrl`+`A` to select all the audio.
- [ ] On the menu, click "Effect" then "Noise Reduction...".
- [ ] Under "Step 2", the default settings should be sufficient. Verify with the settings below, then click "OK", and wait as it applies the noise reduction filter.
    - Noise reduction (dB): 12
    - Sensitivity: 6.00
    - Frequency smoothing (bands): 3
    - Noise: Reduce
- [ ] On the menu, click "File" then "Chains >" then "Apply chain...". Select the "Sermon Processing" chain, and click the "Apply to Current Project" button.
    - If you have not created that chain, see ["Creating the Sermon Processing Chain"](#creating-the-sermon-processing-chain) below.
- [ ] Once the chain has all been applied, look at the audio graph; it should be consistent and smooth, for the most part. If it is, but there is one spot that is significantly higher that the others, that may be a pop that needs to be removed. Listen to it, and if it is, use "Edit" / "Undo" to step back to before the chain was applied. Remove the pop, then reapply the chain.
- [ ] If the audio is not all selected, press `Ctrl`+`A`.
- [ ] On the menu, click "Effect" then "Amplify...". The target peak amplitude is 2.1 dB. If the file is already within ~.4 dB of that, click "Cancel". Otherwise, set "New Peak Amplitude (dB):" to "2.1", check the "Allow clipping" box, click "OK", and wait for it to apply the filter.
    - As the content of the sermon is speech, we can go above 0.0 dB without actually clipping.
- [ ] On the menu, click "File" then "Save Other >" then "Export as MP3".
- [ ] For the file name, use "YYYYMMDD-bayvista-audio.mp3". Ensure the below values are set, then click "Save".
    - Bit Rate Mode: Variable
    - Quality: 7
    - Variable Speed: Fast
- [ ] On the next window that pops up, enter the following information, then click "OK".
    - Artist Name: Danny Nance _(or the name of a guest speaker)_
    - Track Title: _the name of the sermon_
    - Album Title: Bay Vista Baptist Church
    - Track Number: _delete what's there_
- [ ] Close Audacity. (There is no reason to save the project, and this will fill up a hard drive quickly.)

## Tag the MP3 File

- [ ] Open File Explorer and navigate to the folder where the `.mp3` file was saved.
- [ ] Right-click on the file and select "Mp3tag".
- [ ] Click on the file name in the right-hand window.
- [ ] Ensure all the following fields are filled out: _(the ones that are checked below should have come across from the prior step)_
    - [x] Title: _the name of the sermon_
    - [x] Artist: Danny Nance _(or the name of a guest speaker)_
    - [x] Album: Bay Vista Baptist Church
    - [ ] Year: _the current year (ex. 2019)_
    - [ ] Genre: Speech
    - [ ] Comment: Recorded on _date (ex. May 12th, 2019)_ at the Sunday morning service of Bay Vista Baptist Church in Biloxi, MS - find us at https://www.bayvista.org
        - If you processed a previous sermon, you can get the text by opening that file the same way and copying it. When updating dates this way, pay special attention to the ordinal suffix, or you could end up with April 1th, June 9nd, or August 28st.
    - [ ] Album Artist: _make same as "Artist" above_
- [ ] Right-click in the blank square area under the "Discnumber" field, and select "Add Cover...".
- [ ] Navigate to the `/utils` directory of the repository _**(TODO: add this)**_ and select the file `bvbc-logo-square.png`.
- [ ] Click the save icon in the upper left-hand corner of the toolbar, and click "OK" to acknowledge that it did what you told it to do.
- [ ] Close Mp3tag.

## Upload the Tagged MP3 File

- [ ] Open a PowerShell window.
- [ ] If it is not there, copy the `uploadSermon.ps1` script from the `/utils` directory _**(TODO: add this)**_ to the directory where your completed `.mp3` file is.
    - [ ] Execute the command `.\Unblock-File -Path .\uploadSermon.ps1`.
- [ ] Execute the command `.\uploadSermon.ps1 YYYYMMDD-bayvista-audio.mp3` to upload the file to Azure.
    - The main pitfall here is that Azure must have proper authorization credentials stored for this to work. This should be done as part of preparing your machine for this task, but if it was not done, or the credentials expired, those will need to be renewed before the file can be uploaded.

## Conclusion

The podcast episode for the sermon is now in the spot from where it will be served in the feed. Nice job!

## Notes

### Creating the Sermon Processing Chain

The sermon processing chain has 4 steps.
- Normalizes the Audio - This ensures that the remaining steps start from a known state.
- Compresses the Audio - This makes quieter sections louder, and louder sections quieter; with speech, this helps even out changes in tone.
- Bass Boost - This increases the lower frequencies, and gives voices more depth. For people listening with high-quality headphones or good speakers, this really helps.
- Treble Boost - This increases the higher frequencies, and gives voices more clarity. Consonant sounds are nearly all in the higher frequencies.

To create the chain:
- [ ] On the Audacity menu, click "File" then "Chains >" then "Edit Chains...".
- [ ] From the buttons below the left column, click "Add", then enter the name "Sermon Processing".
- [ ] From the buttons below the right column, click "Insert", then select "Normalize". The default settings should be fine, so click "OK" to add the step.
- [ ] Ensure the "- END -" step is highlighted, then click "Insert" again, this time choosing "Compressor".
- [ ] Click "Edit Parameters" and ensure "Ratio" is 2:1. Click "OK" twice to add the step.
- [ ] Ensure the "- END -" step is highlighted, then click "Insert" again, selecting the "Equalization" entry.
- [ ] Click "Edit Parameters" and next to "Select Curve:", select the "Bass Boost" curve. Click "OK" twice to add the step.
- [ ] Ensure the "- END -" step is highlighted, then click "Insert" one more time, choosing "Equalization" again.
- [ ] Click "Edit Parameters" and next to "Select Curve:", select the "Treble Boost" curve. Click "OK" twice to add the step.
- [ ] Review the settings; they should look like the below. If any need to be changed, double-click the step, select "Edit Parameters", and tweak them.
    - Normalize: `ApplyGain="1" Level="0.000000000000" RemoveDcOffset="1" StereoIndependent="0"`
    - Compressor: `AttackTime="0.200000000000" NoiseFloor="-40.000000000000" Normalize="1" Ratio="2.000000000000" ReleaseTime="1.000000000000" Threshold="-12.000000000000" UsePeak="0"`
    - Equalization: `CurveName="Bass Boost" FilterLength="4001" InterpolateLin="0" InterpolationMethod="B-spline"`
    - Equalization: `CurveName="Treble Boost" FilterLength="4001" InterpolateLin="0" InterpolationMethod="B-spline"`
- [ ] Click "OK" on the "Edit Chains" dialog to close it, and answer "Yes" to saving your changes.
