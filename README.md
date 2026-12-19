# build-live2d

[Agent instructions](SKILL.md) · [Production guides](references/) · [MIT](LICENSE)

An agent skill for building and reviewing Live2D characters from front, side and back views. It covers layered artwork, Cubism rigging, gesture animation and VTube Studio setup.

![Lynn waving, making a heart and saluting](docs/images/lynn.png)

*Lynn · Three poses rendered from the exported model.*

<details>
<summary>Explore all 13 gestures and a close-up of the hands</summary>

![Lynn's 13 gestures with English labels and motion durations](docs/images/gestures.png)

</details>

## Quick start

Clone the repository into your project or a compatible agent's skills directory.

```sh
git clone https://github.com/stvlynn/build-live2d.git
cd build-live2d
python3 scripts/audit.py widths examples/widths.csv seam cap
```

In the synthetic example, frame 3 has the largest deviation from the resting pose. Shoulder seam spacing increases by 3% and sleeve cap spacing by 1.25%.

Give the agent character art you have permission to use and a specific review target.

> Read build-live2d/SKILL.md. Use the turnaround to prepare matching reference poses before rigging. Replay the exported wave motion and show the most pronounced shoulder movement alongside the reference. Report generated images, rendered frames and visually inspected frames separately.

Follow the guides for [art preparation](references/art.md), [rigging](references/rig.md), [cloth appearance](references/cloth.md) and [runtime review](references/release.md).

## Offline checks

Use Python 3 with the standard library. Replace the example paths with your own.

```sh
python3 scripts/audit.py model Avatar/Avatar.model3.json --vts Avatar/Avatar.vtube.json
python3 scripts/audit.py widths examples/widths.csv seam cap --limit 4
python3 scripts/audit.py frames before reference after --count 78 --out compare.html
```

- **model** checks referenced assets and reports missing or duplicate keyboard assignments. Omit the optional VTS argument for a standalone model.
- **widths** reads measured values from CSV. Number frames consecutively from 1 within each gesture. Use a resting first frame or supply two reference widths with `--base 200 240`. Deviations above the percentage limit produce a nonzero exit code.
- **frames** expects three matching directories with equally sized PNGs named 001.png through 078.png in this example. Use a fresh output path. Open the HTML and step with the arrow keys. Keep the image folders at their relative paths.

The scripts do not extract landmarks or render models. Image generation, native authoring and runtime playback require separate tools. Check the exported animation visually and test the target client before reporting success.

## License

[MIT](LICENSE) covers original scripts and documentation. The Lynn character design and preview images are shown for reference and are excluded from the MIT license. No model source files, SDKs or third-party applications are bundled. Referenced research and third-party software retain their own terms. This project is independently maintained.
