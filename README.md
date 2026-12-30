# Aofuverse Studio • Motion with code
Make a five-second title and a lower third. No paid model, account token or voice service required. The renderer is [AndrewFrames](https://github.com/Bndrwe/andrewframes). This independent kit uses its plain-text format.

![Title at two seconds](assets/title.jpg)
![Lower third at two seconds](assets/lower-third.jpg)

## Start in Colab
1. Download this repository as a ZIP. Extract it locally and open **Studio.ipynb** via File → Upload notebook in [Colab](https://colab.research.google.com/).
2. Select a CPU runtime. Run cell 1 to build the pinned renderer. Cell 2 asks for your original ZIP and shows a still. Change the scene selector to try the other file.
3. Run cell 3 only when happy with the layout. Download your MP4 before disconnecting. The notebook uses temporary storage and never mounts Drive.

## Edit the timing
In lessons/title.af change Motion to Focus. The y track moves the headline from 645 to 490 pixels in 0.8 seconds. Change the second time to 1.4 and compare at 0.4 seconds. Leave the final position fixed. Delay the underline if it crosses the text.
In lessons/lower-third.af change the name, keeping align=left. Shorten long names or reduce size until the right edge stays inside the cream panel. Keep the label hidden until the panel opens.

## Coding agent prompt
Read lessons/title.af. Preserve the canvas, frame rate and relative font path. Replace the headline with one five-letter word. Make the entrance settle by 0.65 s. Report the changed lines and run af check. Stop before encoding.

## Troubleshooting
- Missing font → keep assets/ and lessons/ together. The bundled DejaVu font covers English.
- Missing renderer → run cell 1 again after reconnecting. Check network access and Rust installation.
- Blank frame → check the time against opacity keys. Start at 2 seconds.
- Check passes but layout looks wrong → inspect a still at entry, hold and exit. See the upstream AGENTS.md for format details.
- Report problems in Issues with the scene, error and a still. Remove tokens and personal information first.

Original templates and notebook use the MIT license. DejaVu Sans has its own license in assets/FONT-LICENSE. AndrewFrames is obtained separately under its upstream terms.
