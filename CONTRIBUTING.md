# Contributing

Keep each topic branch focused. Include a reproducible synthetic fixture, expected and actual results, and exact test commands. Do not include private data, secrets, or unlicensed assets. Add a regression test for changes in behavior. Disclose material AI assistance and review the diff yourself before submitting.

## Where to contribute

For active development, use the [GPT Image Game Assets contributor guide](https://github.com/Harrison0223-svg/gpt-image-game-assets/blob/main/CONTRIBUTING.md) and submit changes to that repository. Use this repository for changes specific to this snapshot, such as correcting its documentation or example links.

## Offline checks

With Python and Pillow installed, run from the repository root:

    python gpt-image-2d-assets/scripts/test_asset_tools.py
    python gpt-image-2d-assets/scripts/test_motion_review.py

Preserve source pixel data. Automated checks complement visual review; they do not certify animation quality.
