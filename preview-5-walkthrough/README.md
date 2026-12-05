# CineUnlock Preview 5 desktop walkthrough

These captures show CineUnlock 0.4.0 Preview 5 on macOS in offline preview mode for the Sony a7S III (ILCE-7SM3), firmware 5.01. Preview 5 is the version pictured here. The project homepage may list a different downloadable preview.

## 1. Select the original firmware

Open **Installation → File** and select the original Sony `BODYDATA.DAT`. The screen lists the features currently selected for the package.

![Installation screen before selecting the original Sony firmware](01-select-firmware.png)

## 2. Verify the source

CineUnlock checks the file’s SHA-256 against the known Sony 5.01 image. When the source is recognized, **Build and verify** becomes available.

![Installation screen showing Sony 5.01 and a confirmed SHA-256](02-verify-source.png)

## 3. See what the builder produces

This annotated result comes from a separate builder run on **synthetic test data**. The builder applied one test change, wrote a separate output file and JSON report, then reread the result and checked section CRCs and the output SHA-256. The source hash stayed the same. The synthetic output is for desktop testing only.

![Synthetic builder test showing separate output, readback and checksum results](03-builder-test.png)

## 4. Compare real firmware files

**Firmware Comparison** compares the original Sony 5.01 image with a previously built CineUnlock image. In this example, both images were recognized by SHA-256 and two checked sections had different CRCs. The comparison can be exported to JSON. Camera installation and startup were outside this walkthrough.

![Firmware Comparison showing the stock Sony 5.01 image and a CineUnlock image](04-firmware-comparison.png)

## Other tabs

| Tab | What it does |
| --- | --- |
| Features | Shows available features and the current package selection. |
| Installation | Guides file selection, camera checks, copying and update. |
| Log | Shows activity and status messages. |
| False Color | Exports S-Log3 monitoring LUTs. |
| Firmware Test Lab | Shows checks for firmware files. |
| Clip Analysis | Compares resolution, frame rate, codec and measured bitrate. |
| Firmware Comparison | Compares image fingerprints and checked section CRCs. |

![Clip Analysis comparing 29.97 fps and 59.94 fps sample clips](05-clip-analysis.png)
