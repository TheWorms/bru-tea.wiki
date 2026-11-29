# <img src="https://github.com/TheWorms/bru-tea/raw/main/docs/icones/synchro.png" width="30" alt=""> Updates

<img src="https://github.com/TheWorms/bru-tea/raw/main/docs/captures/accueil-mise-a-jour.jpg" width="340" align="right" alt="The Update button under the machine's name">

The app looks for a new version each time it opens (in the [releases](https://github.com/TheWorms/bru-tea/releases)).
When there is one, an **Update x.y.z** button shows under the machine's name, on the home screen.

1. Tap it: the app downloads the version and **checks its fingerprint** (the `.sha256` file published with it). A
   different file is discarded.
2. The first time, Android asks you to allow Infusion to install apps, then to confirm.
3. After that, updates install **without a confirmation**.

During a brew, the installation waits until it is over.

<br clear="right">

What changes in each version: [Changelog](Changelog).

The machine's firmware is never updated by Infusion: use the official BRU app.
