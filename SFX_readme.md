# External Sound Effects (SFX) Discovery and Non-Repetition Rules

## Purpose

Create a suitable soundscape for each video scene without automatically repeating the same sound recording. Use the existing SFX library when a recording genuinely matches the action. When it does not, find and obtain a suitable new sound effect from an external source.

## Required workflow

For every sound-effect requirement:

1. **Identify the sound.** Describe the action and the sound qualities needed (for example: short, heavy punch impact; distant thunder; soft cloth movement).
2. **Check the project library.** Search `assets/sounds/` and the asset manifest for an existing recording that genuinely matches the sound.
3. **Reuse only when appropriate.** Reuse an existing file only when it is a good match for the action, timing, mood, and scene. Do not reuse a sound merely because it is available.
4. **Search externally when needed.** If the library has no suitable recording, search a reputable sound-effects source. Possible sources include:
   - Mixkit: https://mixkit.co/free-sound-effects/
   - Pixabay Sound Effects: https://pixabay.com/sound-effects/
5. **Preview before selecting.** Listen to the candidate and confirm that it fits the scene. Check duration, audio quality, unwanted background noise, and whether editing or looping is practical.
6. **Verify usage rights.** Read the current licence and any asset-specific conditions before using the recording. Confirm that the intended use (including monetized YouTube videos, if applicable) is permitted. Do not assume every asset on a site has identical terms.
7. **Obtain the actual audio file.** Download the selected recording when a direct download is available. Prefer MP3 for convenient use; WAV is also acceptable when available or when higher-quality editing is useful.
8. **Save it in the project.** Store the file under `assets/sounds/` with a descriptive, unique filename, such as `sfx_punch_heavy_01.mp3`.
9. **Register the asset.** Add its details to `config/assets_manifest.json` (or the project's designated asset manifest).
10. **Check for accidental duplication.** Before adding a file, check whether the same recording already exists under another filename.

## Asset manifest fields

Record as many of these fields as the source provides:

- `asset_id`: unique project identifier
- `filename`: local filename
- `category`: e.g. footsteps, impact, ambience, weather, magic
- `description`: what the recording contains
- `source_name`: source website or library
- `source_url`: page where the asset was obtained
- `creator`: creator/uploader, when provided
- `license_name`: licence or usage terms
- `license_url`: link to the applicable licence
- `download_date`: date obtained
- `notes`: attribution requirements, edits made, or restrictions

Do not invent missing creator, licence, or source information. Use `unknown` or leave a field empty when it cannot be verified, and do not use the asset until its usage rights are clear.

## Non-repetition rules

- Do not use one generic impact sound for every punch, fall, collision, or object break.
- Choose sounds according to the material, force, distance, environment, and action.
- Vary recordings when repeated actions would otherwise sound artificial, while keeping a consistent sound identity for recurring objects or characters when that continuity is intentional.
- Do not create artificial variety by changing filenames or making tiny edits to the same recording.
- Reuse is allowed when it is intentionally appropriate, such as a recurring character's signature sound or consistent environmental ambience.
- Avoid excessive layering. Every layer should contribute a distinct, useful sound.

## Important limitations

- Never claim that a file has been downloaded, tested, or added unless that action was actually completed.
- Never fabricate a download URL or bypass a site's download controls.
- Do not use copyrighted or unlicensed recordings without permission.
- If no suitable, legally usable recording can be found, report that clearly and ask for approval before substituting a generated or differently sourced sound.
- Keep a record of the original source and licence even after editing the audio.

## Expected result

For each requested SFX, the production workflow should either:

1. select a suitable existing project audio file and record its reuse; or
2. locate a suitable external asset, verify its licence, obtain the actual audio file, save it in `assets/sounds/`, and register its source and licence in the manifest.

A text prompt or a link to a sound-effects website is not a substitute for the actual audio file when the workflow requires a downloadable MP3.
