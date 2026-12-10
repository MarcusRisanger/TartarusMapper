# TartarusMapper

A single-file, offline web app for remapping the **Razer Tartarus v2** on macOS with [Karabiner-Elements](https://karabiner-elements.pqrs.org/). Click a key on a diagram of the device, say what it should become, and export a Karabiner rule file in one click.

I built it because Razer Synapse 4 for Mac didn't recognise my Tartarus v2, and writing Karabiner rules by hand was tedious.

> **This project was vibe coded with Claude.**
> The code, the design and this README were written by [Claude](https://claude.ai) (Anthropic) in a conversation with me. I directed it, tested the result on my own setup and iterated, but I did not write the code by hand. Read it with that in mind.

## Status: works for me, not extensively tested

It has worked for my use case: one Tartarus v2 (VID 5426, PID 555) on one Mac with Karabiner-Elements. I haven't done extensive testing beyond that, and there are no automated tests. I'm sharing it in case it's useful to someone else with the same problem. Expect rough edges, and please check the exported rules before you rely on them.

## How to use it

1. Open `tartarus-remapper.html` in your browser. There is nothing to install, and it works offline.
2. Click a button on the diagram, then either:
   - press a key on your regular keyboard (Cmd, Shift, Opt and Ctrl combinations work, and a modifier pressed on its own binds that modifier), or
   - pick a target from the list. The F13-F20 group is handy because nothing else on a Mac uses those keys.
3. Remapped keys get a mint dot. If two buttons end up with the same target, both are outlined in dashed coral.
4. Export the rule file:
   - **Download JSON**, then move the file into `~/.config/karabiner/assets/complex_modifications/`
   - **Copy "open folder" command** gives you an `open` command to paste into Terminal
   - **Save to Karabiner folder** writes the file there directly (Chrome and Edge only)
5. In Karabiner-Elements, go to **Complex Modifications**, then **Add predefined rule**, and enable **Tartarus v2 remap**.

Your mappings are saved in the browser (`localStorage`), so they are still there next time you open the file.

The app only creates a rule file. It never touches your `karabiner.json`, so you can undo everything by removing the rule in Karabiner.

## Things to know

- **Enable the device in Karabiner.** In Karabiner's Devices tab, the Tartarus appears as several entries. Turn on **Modify events** for them, including the pointing (mouse) device. The scroll wheel push comes from the pointing device, and it did nothing for me until I enabled that.
- **Wheel up and down can't be remapped.** As far as I can tell, Karabiner can show scroll events but has no way to match them in a rule, so those two buttons are shown as unavailable. The wheel push is a normal button press and works.
- **The device is hardcoded.** Rules are limited to VID 5426 / PID 555 (Tartarus v2). Other devices would need those numbers changed in the script.
- **Default key map.** The diagram assumes the stock Tartarus v2 map (1-5, Tab/Q/W/E/R, Caps/A/S/D/F, Shift/Z/X/C, Space, arrows for the D-pad, Left Option for the small button). If yours differs, the exported rules will not match.
- **Layout.** The diagram was drawn from a product photo, so positions are approximate. The small button above the wheel is my best guess at its location.
- **Browser limits.** A web page can't see every key (Fn, media keys and some Cmd combinations are out). For those, pick the target from the list.
- **macOS and Karabiner only.** I haven't tried it with anything else.

## License

Released under the MIT License, so you're free to use, modify and share it. It comes with no warranty, so use it at your own risk.

## Contributing

Issues and pull requests are welcome, but I can't promise quick answers. If you fix something, I'd like to hear about it.
