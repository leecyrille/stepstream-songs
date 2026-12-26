# StepStream songs

The StepStream Song Pack that goes into every StepStream download. This repository is private, so the
audio is public only inside the downloads.

The game's release build (`.github/workflows/release.yml` in leecyrille/StepStream) copies the
`StepStream Song Pack` folder from the main branch, using a read-only deploy key. To change steps or add
a song, push it here; the next release takes it. Only put songs here that may go public.

Keep the folder names: players' scores are stored by them. Every song needs a .ssc and a .ogg.
The licence is `packaging/songs/LICENSE.txt` in the game's repository.
