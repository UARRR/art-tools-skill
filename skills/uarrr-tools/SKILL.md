---
name: uarrr-tools
description: Frame and publish comic batches, review contact sheets, mask margin dates and scanner debris, clean scans and watercolors, inspect comic panel detection, review detection warnings, exchange layouts with the browser editor, watch scan folders, correct crops and reading order, and export carousel slides locally with the UARRR CLI for Watercolor Scan and Panels, Please!
---

Check `uarrr --version` first. Use UARRR Tools 1.5.0 or later for slide padding. Earlier workflows require 1.4.0 or later. If missing or outdated, explain that Node.js 22+ is required and offer the official install command `npm install -g https://github.com/UARRR/art-tools-skill/releases/latest/download/uarrr-tools.tgz`. Install only with the user's authorization. Verify the version before processing. Check `uarrr --help` for current options. Use new output paths and keep the original file.

## Paper and color

- Query `uarrr profiles --json` before selecting paper. Match the brand, product and any specified surface or weight against the returned names. Pass the full returned ID to `--paper`, including for watch commands and JSON recipes. Never construct an ID from the name.
- For a brand alone, use the sole matching profile and mention the choice. If several match, list the matching names and IDs and ask which stock before processing. If the requested stock is missing, explain this before substituting. A brand shortcut can match a different stock.
- Presets saved with a paper selection store the full ID. Keep old saved presets intact. Their short IDs retain the original stock. Check the returned `paperId` and `paper` after cleanup. Use automatic detection for unspecified stock.
- Read `uarrr presets --json` for saved recipes and `uarrr settings --json` for controls. Ranges are [min, max, default] in slider units. A paper profile describes the material. A preset can also set color, crop, ratio and naming. Explicit flags win.
- Use `uarrr clean "scan.png" -o "cleaned" --json` for full-resolution cleanup. Inspect faint washes and text. To avoid a second cleanup, use panels on a cleaned PNG.

## Deliver a batch of comics

1. Confirm which originals are in scope. Inspect each scan for paper, captions, dates, debris and the expected number of panels. When relevant finished examples are available alongside the originals, compare margins, ratio and treatment of dates. Keep reference files out of the input list.
2. Use the paper rules above. Use one invocation for consistent automatic calibration. For raw scans run `uarrr publish "Scan 9.png" "Scan 10.png" -o Finished --work Review --json` with fresh paths. This creates local files only. Default comic framing centers the combined artwork at 3:4. Match the desired page with --ratio and --margin. Use --frame full to retain the whole scanner bed. For just a framed page use `uarrr clean scan.png --frame comic`.
3. If the task calls for date-free margins or matching date-free examples, add --exclude-dates. Follow the whiteout checks below. Keep dates and signatures when unsure. Publish saves just the full page for a single detected panel. Verify the original really has one panel before accepting this. If the user wants a separate slide even for single-panel comics, add --always-slides. The panels command always exports individual slides.
4. Check every results entry for errors, counts, warnings and whiteouts. Open every JPEG in the top-level sheets array. Compare each page and slide with the original. Check reading order, framing, faint washes, clipped captions, duplicated ink and unwanted scanner marks. Treat any count mismatch or sheetError as unresolved. Inspect the larger per-page preview and actual PNGs for unclear details.
5. Correct only the affected pages. For layout edits, use the delivered full page with the matching work-folder layout and the browser steps below. Run panels on that full page with the corrected layout, or rerun publish on the original with identical framing and cleanup settings and --layout. Recheck that the page dimensions and artwork alignment match, especially when batch calibration changes. Use fresh output paths. For an updated overview of corrected layouts use --sheet revised.jpg with prepare or panels.
6. Verify exported PNGs, show the overview and report exact counts, output folders, any masks and unresolved issues. Deliver the requested files only. Keep the work folder and original scans separate. State any limitations on visual verification.

## Whiteout checks

- Inspect the original at full resolution near the intended edit. The automatic check looks for an isolated dotted date near the top. It can miss dates or mistake lettering for digits. Review every reported whiteouts box. Check possible-date warnings against the source before acting.
- For confirmed unwanted marks on bare paper, preview the smallest safe rectangle with `uarrr inspect scan.png --clean --frame comic --whiteout '[[100,40,220,60]]' -o check.jpg --json`. Coordinates are integer [left,top,width,height] in oriented source pixels, before cropping or padding. Replace these sample values with measured bounds. Verify the cleaned region and adjacent ink before repeating the flags on export.
- Avoid masking artwork, faint washes, signatures or ambiguous notes. Never reuse a page-specific rectangle across a batch or in a shared preset unless every region was checked. Leave uncertain marks visible and flag them.

## Slide padding

For more or less space around every slide, check `uarrr settings --json` under `slideRanges.padding` (minimum, maximum, default). Use a whole percentage of the shorter slide edge from 0 to 24, default 4. For example, run `uarrr inspect comic.png --padding 8 -o proof.jpg --json`, review the proof, then run `uarrr panels comic.png --layout proof.json -o Slides --json`. Keep the layout’s top-level padding unless asked to change it. An explicit flag overrides the layout, which overrides a preset. Leave individual scale and offsets intact. Automatic framing can still leave white space at 0. Use `--margin` for the full page only.

## Review and export

1. Run `uarrr inspect "comic.png" -o "proof.jpg" --json`. For raw paper add `--clean` and the selected settings. Read each result’s warnings, then open the returned preview. Prioritize the one-based panels listed for edge-ink (possible clipped lettering), shared-ink (repeated marks), small-panel and low-ink. For no-panels, draw outlines manually. Warnings are heuristic. An empty list cannot confirm the artwork is intact. Check every panel, caption and speech bubble against the source, including reading order, ink at shared edges and pale washes.
2. If needed, copy the returned JSON layout and edit its panels array. Coordinates are fractions of the processed image, origin top left. Use at least three [x,y] pairs around each panel, without repeating the first. Reorder entries, remove false detections, add polygons or use `--merge 1,2` for adjacent panels. Scale 100 is automatic framing. Smaller values add room. Offsets x and y are fractions of slide width and height. Positive moves right or down.
3. Inspect changes with `--layout corrected.json` and a fresh output name. Merging encloses the gap too, so check for neighboring ink. Keep source, cleanup, crop and ratio identical. For batches, clean the folder once and inspect the resulting PNGs individually so paper calibration stays consistent.
4. Run `uarrr panels "comic.png" --layout proof.json -o "slides" --json` using the final reviewed layout. For an original inspected with `--clean`, use `prepare` with the same settings instead. For unattended batches use `uarrr prepare ./Scans -o ./Instagram --json`.
5. Check every result for errors even if some pages succeeded. Verify the actual exports before reporting slide counts and paths. If visual inspection is unavailable, state that explicitly.

## Browser corrections

For visual adjustments, give the artist the matching image and layout paths to drop together into https://tools.uarrr.org/panelsplease/. For raw scans clean once first, then inspect the cleaned image. For watch or prepare, pair the returned cleaned file with layout.json. Never pair a cropped layout with the original scan. The artist can adjust panels and export slides in the browser. Browser edits do not update the JSON. For reusable corrections, edit a copy of the layout JSON and pass it to inspect with --layout, then use the checked layout with panels on the same image. Leave --ratio and --padding unset to preserve the saved framing.

## Watch a scanner folder

Only start a persistent watcher when requested. Confirm the target folder from context, check the preset with `uarrr presets --json`, and use a separate output location. Example: `uarrr watch "./Scans" --preset instagram -o "./Slides" --json`. Include --existing only when asked to process the backlog. Watch measures each scan separately. Use an explicit profile for a known stock.

Read JSON Lines until stopped. Wait for ready before reporting that monitoring started. For each result event check results[0].error, then warnings and count. Report affected panels with preview and review paths. A no-panels result has zero slides and needs manual outlines. Do not retry an existing output in place. Keep track of the process and explain how to stop it with Ctrl+C. Wait for stopped on shutdown. A page failure sets exit 1 even if later pages succeeded.
