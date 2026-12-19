# Battle Brothers Perk Forge

A website about the perks of [Battle Brothers](https://store.steampowered.com/app/365360/Battle_Brothers/), for the unmodded game and for mods like Reforged and Hardened.

**Website: <https://darxo.github.io/perk-forge/>**

- **Perk Browser**: every perk with its full in-game description and nested tooltips. Search, filters, and a view of all perk trees
- **Tier List Maker**: rank perks by drag & drop, add notes, share a list as a link, a JSON file or a PNG image
- **Perk Tree Planner**: plan a brother's perk tree from perk groups and single perks, unlock perks, and see which groups the build depends on. Share it as a link, a JSON file or a PNG image
- **Compare**: 2 or 3 datasets side by side, e.g. two versions of a mod, or Reforged next to Hardened. Differences are highlighted and can be listed as text

Each dataset is one mod setup at one version, exported from the running game, so the texts are exactly what the game shows. A short mod hash (e.g. `36ae226d`) tells apart datasets of the same version but other mod combinations.

## Privacy

The site collects nothing: no telemetry, no analytics, no cookies, no accounts and no requests to third parties. It loads only its own files.

- Your tier lists, perk trees and settings stay in your browser's local storage, on your device
- Share links keep the list or perk tree after the `#`, a part of the link that browsers never send to the server
- The host, GitHub Pages, keeps standard server logs like any web host (see [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement))

## This repository

This is the deployed website: a copy of the website source plus all published datasets in `data/`. It is served by GitHub Pages. The website files are copied here from the source repository; changes to them belong there.

The source code (the in-game export mod, the data builder and the website) is in [perk-forge-tools](https://github.com/Darxo/perk-forge-tools). Issues and suggestions about the website belong there; requests about datasets (a new or updated dataset, errors in the data) belong in this repository's issues.

## License

Perk Forge's code (the mod, the Python scripts and the website) is licensed under the [Zero-Money License](LICENSE.md): CC BY-NC-SA 4.0 with additional terms. You may copy, change and share it with credit and under the same license, but not earn money with it: no sales, no ads, no paid access and no donations, also for changed versions and copies of the website. Videos, streams, guides, articles and images made with or about Perk Forge may be monetized.

Perk texts, icons and other game content in the datasets are not covered; see Credits.

## Credits

Battle Brothers © Overhype Studios. Perk texts and icons in `data/` belong to Overhype Studios and to the authors of the respective mods. This is a fan project, not affiliated with Overhype Studios.
