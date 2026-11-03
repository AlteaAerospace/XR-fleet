# XR Vessels for Orbiter

The XR vessels are a fleet of highly detailed spacecraft for the
[Orbiter](https://github.com/orbitersim/orbiter) space flight simulator: the
XR1 DeltaGlider, XR2 Ravenstar, XR3 Phoenix, XR5 Vanguard and XR7 Ascension.
They are free for personal, non-commercial use.

This is where you get help with them. The XR vessels are closed source, so
this repository holds no source code or downloads.

- **Website and downloads:** [alteaaerospace.com](https://www.alteaaerospace.com).
- **Bug reports:** open an [issue](../../issues).
- **Questions and general talk:** [Discussions](../../discussions).

## Installing

The XR vessels 3.x run only in the official **64-bit Orbiter 2024** release.
They do not work in 32-bit Orbiter, or in builds of the latest Orbiter source
from GitHub.

### 1. Install Orbiter 2024 (64-bit)

1. From the [Orbiter 2024 release page](https://github.com/orbitersim/orbiter/releases/tag/2024),
   download **`Orbiter-x64.zip`**.
2. The 64-bit zip does not include the planet textures (Earth, Moon, Mars and
   the rest). They are in the full package,
   [`Orbiter-2024.zip`](https://cdn.openorbiter.space/orbiter-releases/Orbiter-2024.zip),
   linked from the same release page. Download that too.
3. Before unzipping each zip, right-click it, choose **Properties**, tick
   **Unblock** at the bottom if it's there, and click **OK**. Otherwise
   Windows can block the program files inside.
4. Unzip `Orbiter-x64.zip` into a new, empty folder such as `C:\Orbiter2024-x64`.
   Avoid `C:\Program Files`, where Orbiter can't save its settings.
5. Open `Orbiter-2024.zip` and copy its **`Textures`** folder into your new
   Orbiter folder. When Windows says files already exist, choose
   **Skip these files**; you only need the ones that are missing.
6. Install Microsoft's
   [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-us/download/details.aspx?id=8109)
   if you haven't before. The Direct3D 9 graphics clients need it, even on
   Windows 10 and 11.

### 2. Install the XR vessels

1. Download the zip from [alteaaerospace.com](https://www.alteaaerospace.com)
   and unblock it the same way (Properties, **Unblock**).
2. Unzip it into your Orbiter folder, the one that holds `Orbiter_ng.exe`.
   If Windows asks, choose to replace the files.

### 3. First run

1. Start **`Orbiter_ng.exe`** in your Orbiter folder.
2. In the Launchpad, open the **Video** tab and set **Graphics engine** to
   **XRD3D9Client**. It's recommended, but optional: the XR vessels also run
   on Orbiter's stock D3D9Client.
3. Optional: set up the XR vessels to your liking with **XRConfig**.
   Double-click `XRConfig.exe` in your Orbiter folder, or open it from the
   Launchpad's **Extra** tab ("XR vessels configuration").
4. Pick a scenario and fly. A good start is any of the
   **`1 - Ready for Takeoff to ISS`** scenarios in the XR1 DeltaGlider,
   XR2 Ravenstar, XR3 Phoenix, XR5 Vanguard and XR7 Ascension folders.

The XR programs and plugins are signed by Douglas Beachy. Even so, for a while
after a new release comes out, Microsoft Defender SmartScreen may show "Windows
protected your PC" when you start `XRConfig.exe`. The warning shows Douglas
Beachy as the publisher; click **More info**, then **Run anyway**.

## Documentation

After you install, your Orbiter folder's `Doc` folder holds the
**XR Flight Operations Manual** and the **XR Vessels 3.0 Release Notes**.

## Reporting a bug

First, check that you have the latest version from
[alteaaerospace.com](https://www.alteaaerospace.com). If you define any `[CHEATCODE]` values in a vessel's config file, comment them all
out and test again, because one of them may be causing the problem.

Then open an [issue](../../issues), one bug per issue, with:

- The XR vessel name and version. You can find them in the ship's log file in
  your Orbiter folder, such as `XR5Vanguard.log`.
- The Orbiter version you are using.
- Whether the bug happens in a clean Orbiter installation, with only Orbiter,
  XRSound and the XR vessels installed. A bug that happens there is more likely
  to get fixed, and sooner.
- The exact steps that make it happen. If you can't make it happen again, say
  as closely as you can what you were doing.
- `Orbiter.log` from your Orbiter folder, dragged into the report.
- **A saved scenario from just before the problem happens**, if you can. Press
  CTRL+S in Orbiter to save one; it goes in your Orbiter folder under
  `Scenarios\Quicksave`. Zip the `.scn` file before you drag it in, because
  GitHub won't take it as it is.
- A screenshot if it shows the problem. Paste or drag it straight in.

Opening an issue or posting in Discussions takes a free GitHub account.

## License

See [LICENSE](LICENSE). In short: you may download and use the XR vessels free
of charge for personal, non-commercial use, but please don't re-upload them.
Link to alteaaerospace.com instead. Third-party parts keep their own licenses,
as `LICENSE` explains.

XRD3D9Client, the graphics client included in the download, is released under
the same license as the D3D9Client it is based on, the LGPL, and its source is
provided in full compliance with that license. The complete source for each
version we ship is on the
[XRD3D9Client source downloads page](https://www.alteaaerospace.com/xrd3d9client-source/).
