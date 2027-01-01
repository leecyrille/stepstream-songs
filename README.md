# StepStream songs

Eighteen original songs with steps, by PactoTech. They come with
[StepStream](https://github.com/leecyrille/StepStream), a free dance game, and also work in
StepMania 5, ITGmania and OutFox.

**[Download the song pack](https://github.com/leecyrille/stepstream-songs/releases/download/song-pack/StepStream-Song-Pack.zip)**,
unzip it and put both folders, `StepStream Song Pack` and `StepStream Workout`, in your `Songs` folder.

**The music was made with [Suno](https://suno.com), an AI music generator.**

Every song has five levels from Beginner to Expert, and at least one harder one called Expert+,
rated 9 or 10. In StepMania and ITGmania, Expert is Challenge and Expert+ is Edit. Five songs have a
second Expert+ for very strong players. Their numbers are the game's own estimate, and we're looking for
feedback on steps rated above 10:

| Song | Second Expert+ |
|---|---|
| Boots of the Damned | 11 |
| Fast Dark Socks | 11 |
| Useful Engine | 11 |
| Beowulf's Last Fight | 12 |
| Trial by Arrow | 13 |

| Song | Style | Length |
|---|---|---|
| A Slow Descent Into Footwork | Cinematic breakbeat | 2:31 |
| Backyard Zoomies | Electronic rock, with vocals | 3:18 |
| Beowulf's Last Fight | Drum and bass rock, with vocals | 4:31 |
| Boots of the Damned | Hard techno | 2:11 |
| Fast Dark Socks | Dark synth | 2:32 |
| Just Behind You | Dark trance, with vocals | 2:43 |
| Nothing Happened | Techno, with vocals | 4:25 |
| Objects Underfoot Are Closer | Electronic rock | 2:30 |
| Sinister Steps | Dark synth | 1:45 |
| Sir, Are You OK? | Electronic rock opera, with vocals | 2:57 |
| Soft Shoes, Hard Feelings | Stutter house | 2:10 |
| Still Calling | Electronic rock, with vocals | 3:45 |
| The Colour in the Well | Drum and bass rock, with vocals | 3:30 |
| The Last Watch of the Emma | Dark electro, with vocals | 4:30 |
| The Music of Erich Zann | Dark electro, with vocals | 2:59 |
| The Water's Fine | Slow drum and bass, with vocals | 4:44 |
| Trial by Arrow | Drum and bass | 2:05 |
| Useful Engine | Electronic rock, with vocals | 3:46 |

## Workout versions

The `StepStream Workout` folder has a second version of every song, for exercise. The steps are simple
streams: one foot after the other from start to end, with almost no jumps, no holds and no crossovers, so
the work is in your legs and not in reading the arrows. Each song has four levels, from Medium (6) to Expert+
(9 or 10). The numbers are the game's own estimate.

They use the music in the `StepStream Song Pack` folder, so keep the two folders next to each other.

## You're welcome to use them

Play them, share them, edit them, use them in your videos and your own games, and sell them. You don't
need to ask, just give credit: "PactoTech. Made with Suno." The one thing Suno's terms rule out is using
the music to train AI. The [licence](StepStream%20Song%20Pack/LICENSE.txt) has the details.

## Why they have their own repository

StepStream's code is all MIT, and so are the steps here. The music has its own licence, because
[Suno's terms](https://suno.com/terms) also apply to it. Keeping it apart makes clear which licence covers
what, and keeps the game's repository small.

## Changing the songs

StepStream's release build takes the `StepStream Song Pack` and `StepStream Workout` folders from the main
branch, so what is here goes into the next release. Keep the folder names: players' scores are stored by
them. That is why the folder of Nothing Happened still has the song's first name, The Man Who Didn't Press It. Every song needs a .ssc and a .ogg; a workout version has only a .ssc and a banner, and its `#MUSIC`
leads to the .ogg of the normal version. When a song's offset or tempo changes, change both versions.

Each push to main that changes the songs also makes the song pack download again (`.github/workflows/song-pack.yml`).
The website links to it, so keep the `song-pack` release.

Beowulf's Last Fight brings its own dragon for StepStream's visualizer: three `.milk` files and a `textures` folder, the
same in the normal and the workout version, so change both. The pictures were made with Suno, like the song's.
The Last Watch of the Emma does the same with one file, in which Cthulhu comes up and fights the ship. Its pictures were
painted with FLUX.2 [klein] 4B (Apache 2.0). From the first release after 20261228.2314 the stats make way for it in one player.
`#STEPSTREAMPRESETS` says at which beat each one shows. It needs StepStream 20261228.1826 or newer. Other games skip the tag.

The `#STEPSTREAMLYRICS` tag near the top of a .ssc says whether the song has words (`YES` or `NO`).
StepStream keeps songs with words out of its menu music. Other games skip the tag.
