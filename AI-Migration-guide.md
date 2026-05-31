For the previous version of this page, [click here](https://github.com/awgil/ffxiv_bossmod/wiki/AI-migration:-advanced).

***

As of 7.5.0.22, legacy AI is gone. However, the existing AI interface has been retained for compatibility.

**You do not have to change anything**. Your setup should continue working as normal. However, if you're curious about the change, feel free to continue reading.

### Details

The AI configuration window and AI server bar item now toggle the built-in `VBM AI` preset, which is part of VBM autorotation.

If you'd like to switch to the VBM autorotation system, first turn on the autorotation window, which is in `Settings -> Autorotation`. Once you enable it, you'll see a window like this:

<img width="502" height="215" alt="image" src="https://github.com/user-attachments/assets/35eb0a4e-b354-4775-a03f-97630e059b4e" />

As of 7.5.0.22, clicking on `AI: On/Off` in the server info bar is equivalent to clicking the `VBM AI` button in this window. You can also use the chat command `/vbm ar toggle VBM AI` to do the same thing.

The `VBM Multibox` preset is also new. Its only responsibility is to tell `VBM AI` which player to stay close to. As before, you can select the target player in the dropdown in the AI configuration window.