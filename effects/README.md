# DG Musify — Effect Loader Pack

## Presets
10 native `.dgmfx.json` image-treatment presets are stored in `effects/presets/`.

## Motion overlays
The companion ZIP contains 8 MP4 overlays (960x540, 24 fps, 5 seconds, silent). They are listed in `effects/effect_pack.json`. The MP4 binaries are not included in this Git commit; use the downloadable ZIP package for those video assets.

## Use
- Import MP4 overlays through Media Library → + Effect.
- Copy preset JSON files into `DG_Musify_Studio/Presets`, restart, select a Video/Effect clip and choose Apply Preset.

Preset files are static image-treatment settings, not animated video effects.


## Live music visualizer effect — Neon Flower Laser

- Native preset: `presets/11_neon_flower_laser.dgmfx.json`
- Integrated into the Web app's Effects quick selector as **Neon Flower Laser**.
- Includes a purple glowing mandala ring, inward-moving neon laser rays, and two rotating purple/gold flowers.
- Flower scale, ring pulse, ray intensity, and particles react to live audio frequency data.
- In the Web app, open the quick effect selector, choose **Neon Flower Laser**, then preview it while an audio clip is playing. Use **＋ Thêm vào FX** to add the effect entry to the FX timeline.
- This is a canvas-rendered live effect; it does not require a separate MP4 overlay.
