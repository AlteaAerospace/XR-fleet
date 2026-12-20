![XR Fleet — all five XR vessels flying in formation above Earth](images/xr-fleet.png)

# XR Fleet for OrbiterXR 2027

Welcome! This is the support site for the XR1 DeltaGlider,
XR2 Ravenstar, XR3 Phoenix, XR5 Vanguard, and XR7 Ascension.

- **[Ask a question](https://github.com/AlteaAerospace/XR-fleet/discussions/categories/q-a)** if you need help installing or flying an XR vessel.
- **[Report a bug](https://github.com/AlteaAerospace/XR-fleet/issues)** if something isn't working as expected.
- **[Join the discussion](https://github.com/AlteaAerospace/XR-fleet/discussions/1)** to meet other pilots, share a flight, or suggest an improvement.
- **[Visit Altea Aerospace](https://www.alteaaerospace.com/)** for public downloads and documentation.

## Installing the XR Fleet 3.0 open beta

**XR Fleet 3.0 Beta 8** is the first public beta. It's open to everyone.

Run **XR Fleet Setup** to install or update the fleet. Beta 8 requires
**64-bit OrbiterXR 2027 Beta 2**. If you're starting from scratch, Setup
installs OrbiterXR, XRSound, and all five ships for you.

### Choose your installation folder

Close OrbiterXR if it's running. Start **XR Fleet Setup** and follow the
prompts until you reach **Choose the Orbiter folder**.

- **New installation** — Choose an empty folder you can write to, such as
  `C:\OrbiterXR`, and select **Install OrbiterXR 2027 here**. Setup downloads
  OrbiterXR and the standard planetary textures. If you already fly Orbiter
  2016 or 2024, use a separate folder so you can keep flying both versions.
- **Already running OrbiterXR 2027 Beta 2** — Select the folder containing
  `Orbiter.exe`. Leave **Reinstall OrbiterXR 2027** unchecked to install or
  update just the XR Fleet.
- **Upgrading from the official OrbiterXR 2027 Beta 1** — Select your existing
  folder and choose **Upgrade OrbiterXR to Beta 2**. Setup preserves your
  settings and saved scenarios by default.

Follow the prompts to finish the installation. If Setup asks to install the
Microsoft DirectX 9 runtime, allow it to do so. High-resolution textures and
scenery are optional. You can fly with the standard textures.

## Your first flight

Open **XR Scenario Manager** (`XRScenarioManager.exe`) in your OrbiterXR
folder. For a first flight, open **XR1 DeltaGlider** and choose
**1 - Ready for Takeoff to ISS**. If you prefer the OrbiterXR Launchpad,
start `Orbiter.exe` in the same folder.

Run **XRConfig** (`XRConfig.exe`) to customize your ships. You'll find the
**XR Flight Operations Manual** and **XR Fleet 3.0 Release Notes** in the
`Doc` folder.

## Reporting a bug

Check the [existing issues](https://github.com/AlteaAerospace/XR-fleet/issues)
first. If you're unsure whether you've found a bug, feel free to ask in
[Q&A](https://github.com/AlteaAerospace/XR-fleet/discussions/categories/q-a).

Please [open a separate issue](https://github.com/AlteaAerospace/XR-fleet/issues/new)
for each bug. Include as much of the following as you can.

- Which ship you're flying and the versions of XR Fleet and OrbiterXR you're
  using. For older releases, include the XR vessel and Orbiter versions.
- What you did, what you expected, and what happened instead. If you can't
  reproduce it, tell me what you were doing just before it happened.
- Any other add-ons or custom settings that might be relevant. If you've
  tried a clean installation, let me know whether it happens there, too.
- `Orbiter.log` and the ship's log, such as `XR5Vanguard.log`, from your
  simulator folder. Check your files for personal information before posting.
- **A saved scenario from just before the problem**, if you have one.
  Press **Ctrl+S** in flight to make a quicksave. Look in
  `Scenarios\Quicksave`, zip the `.scn` file, and attach the ZIP to the issue.
- A screenshot or short video if it helps show the problem.

You'll need a free GitHub account to post an issue or join a discussion.

## License

The XR vessels are closed source and free for personal, non-commercial use.
Please link to [Altea Aerospace](https://www.alteaaerospace.com/) instead of
re-uploading them. See [LICENSE](LICENSE) for details.

Third-party components keep their own licenses. The XRD3D9Client graphics
client is licensed under the LGPL. The XR Fleet beta includes its matching
source ZIP alongside the client DLL in `Modules\Plugin`.
