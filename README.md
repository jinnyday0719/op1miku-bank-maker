<p align="center">
  <img src="media/app-icon.png" width="128" alt="Miku Bank Maker app icon">
</p>

<p align="center">
  <a href="https://github.com/jinnyday0719/op1miku-bank-maker/releases/latest"><img src="https://img.shields.io/github/v/release/jinnyday0719/op1miku-bank-maker?label=release&amp;style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-16877c?style=flat-square" alt="Windows x64">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-personal%20use-blue?style=flat-square" alt="Personal, non-commercial use"></a>
</p>

<h3 align="center">Miku Bank Maker builds custom banks for <a href="https://github.com/jinnyday0719/op1miku">op1miku</a>.</h3>

<p align="center">
  Start with your Hatsune Miku V4X voicebank and choose the syllables, voices and pitch range for each preset.<br>
  Build a <code>MIKU.SCB</code> file to play on your OP-1.
</p>

<p align="center">A Windows app by <a href="https://github.com/jinnyday0719">jinnyday0719</a>.</p>

> [!IMPORTANT]
> **Miku Bank Maker does not include the original Hatsune Miku V4X voice database or a prebuilt voice bank.**
> To build a bank, you must supply your own voice library and have the permissions required to convert it and to use or distribute the resulting bank.

![Miku Bank Maker with the SCALE preset, Original voice and C4+C5 range selected](media/bank-maker-en.png)

### Quick start

1. Download `MikuBankMaker-Windows-x64.zip` from the [latest release](https://github.com/jinnyday0719/op1miku-bank-maker/releases/latest), extract it, then run `MikuBankMaker.exe`.
2. Next to **VoiceDB folder**, choose **Browse…** and select the `VoiceDB` folder from your Hatsune Miku V4X installation.
3. Set **Output folder** to the folder where you want to save your bank.
4. For your first bank, keep the default **SCALE** preset and click **Build MIKU.SCB**. The app saves `MIKU.SCB` in your output folder.

### Customize presets

Click **Add** under **Preset list**, or select an existing preset to edit it. Each preset has its own **Playback mode**, **Voices** and pitch range (`C4`, `C5` or `C4+C5`).

| Playback mode | What to configure |
| --- | --- |
| Scale | Use the built-in solfège syllables assigned to the keys. |
| Fixed | Choose one syllable for all keys. |
| Sequence | Add syllables in the order you want them to repeat. |
| Random | Add the syllables the synth can choose from on each keypress. |

**Dark voice.** To use か (ka), て (te), と (to) or め (me), build the bank with Miku Bank Maker 1.0.1 and update the [Miku synth](https://github.com/jinnyday0719/op1miku/releases/tag/v1.6.1) to 1.6.1 before playing it.

**Playback RAM** estimates the highest memory use across the bank's preset, voice and pitch-range combinations. You can build the bank if the estimate exceeds 5 MB. A combination that needs more memory than the synth can allocate may fail to load on the OP-1.

**Bank size** estimates the size of the finished `MIKU.SCB`. The app warns above 40 MB and still lets you build. Miku TX 1.6.0 can transfer larger banks when the OP-1 has enough free storage. Check the free space on your OP-1 and choose presets, voices, and pitch ranges that fit.

### Edit an existing bank

Click **Load bank…** and select an existing `MIKU.SCB` to load its preset settings. Make your changes, then click **Build MIKU.SCB**. To keep the original file, choose a different **Output folder** before building.

### License

See the [license](LICENSE) for terms of use, warranty and liability.
