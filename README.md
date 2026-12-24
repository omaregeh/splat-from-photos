# Splat from photos

Make a 3D Gaussian splat from photos in Google Colab. No coding and nothing to install on your computer.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/omaregeh/splat-from-photos/blob/main/splat_from_photos.ipynb)

## How to use it

1. Click the **Open in Colab** badge above and sign in with a Google account.
2. Go to *Runtime → Change runtime type*, choose **T4 GPU**, and save.
3. In Step 1, choose a test scene or your own photos.
4. Click *Runtime → Run all*. Colab warns that the notebook comes from GitHub; choose *Run anyway*.
5. Keep the tab open. A `.ply` file downloads at the end.
6. Drag the file into [superspl.at/editor](https://superspl.at/editor) to view it.

Start with the `bonsai` scene on `quick` to check that everything works.

## What you can use

| Choice | What happens |
|---|---|
| Test scene | Downloads one Mip-NeRF 360 scene: bonsai, garden, kitchen, counter, room, bicycle or stump |
| Upload | Pick photos from your computer, or one `.zip` of them |
| Google Drive folder | Reads photos from a folder in your own Drive |

For your own photos, take 40 to 150 with lots of overlap, on one lens, with nothing moving. JPG, PNG, WebP and iPhone HEIC all work.

## Privacy

The notebook runs in your own Google account. Your photos go to your own Colab session, not to this repository or its owner.

## Credits

- **Mip-NeRF 360 dataset:** Barron, Mildenhall, Verbin, Srinivasan & Hedman, *Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields*, CVPR 2022. The photos are downloaded from Google's server and are not stored here. Please credit the authors if you share a splat made from them.
- **3D Gaussian Splatting:** Kerbl et al., SIGGRAPH 2023.
- **Software:** [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio), [gsplat](https://github.com/nerfstudio-project/gsplat), [COLMAP](https://github.com/colmap/colmap), [SuperSplat](https://github.com/playcanvas/supersplat).
- Built with help from Claude (Anthropic).
