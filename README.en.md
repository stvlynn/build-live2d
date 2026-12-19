# build-live2d

[中文](README.md) · [Agent instructions](SKILL.md) · [MIT](LICENSE)

An agent skill for turning front, side and back character sheets into a Live2D production plan, rig and review workflow. The instructions and production notes are in Chinese. Ask your agent to respond in your preferred language.

## Quick start

Clone the repository into your project or a compatible agent's skills directory.

```sh
git clone https://github.com/stvlynn/build-live2d.git
cd build-live2d
python3 scripts/audit.py widths examples/widths.csv seam cap
```

In the synthetic example, frame 3 has the largest deviation from the resting pose. Shoulder seam spacing increases by 3% and sleeve cap spacing by 1.25%.

Give the agent character art you have permission to use and a specific review target.

> Read build-live2d/SKILL.md. Use the turnaround to prepare matching reference poses before rigging. Replay the exported wave motion and show the worst frame alongside the old version and the reference. Report generated images, rendered frames and visually inspected frames separately.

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

[MIT](LICENSE) covers original scripts and documentation. No character assets, SDKs or third-party applications are bundled. Referenced research and third-party software retain their own terms. This project is independently maintained.
