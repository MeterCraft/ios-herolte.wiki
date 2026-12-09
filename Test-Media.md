# Test media

The [`media/`](https://github.com/MeterCraft/ios-herolte/tree/herolte/media)
pack is a small, freely licensed set for testing the speaker and the display.
It is not Apple content.

## Serve it over the LAN

```sh
./tools/serve-test-media.sh
# open the printed http://<PC-IP>:8080/ in Safari on the S7
```

The server is `tools/serve_media.py`. It is **not** `python3 -m http.server`:
the stock server does not answer HTTP `Range`, and iOS Safari probes media with
`Range: bytes=0-1`. A `200` reply makes Safari treat a valid AAC file as an
unsupported stream and show "error". The replacement answers
`206 Partial Content`, sets the right MIME types, keeps HTTP/1.1 alive and
disables directory listings.

Quick check from the PC:

```sh
curl -sI -H 'Range: bytes=0-1023' http://127.0.0.1:8080/music/01-true-feelings.m4a
# HTTP/1.1 206 Partial Content
# Content-Range: bytes 0-1023/262799
# Content-Type: audio/mp4
```

## Music

All tracks are **48 kHz** stereo, the rate `HakiosAudio` advertises. The M4A
files are AAC-LC with `+faststart` (the `moov` atom comes before `mdat`, so
playback can start before the file is complete). Each has an MP3 fallback, and
there is a generated 5 s 440 Hz **PCM WAV** that needs no decoder:

| File | Length | Why |
| --- | --- | --- |
| `00-speaker-test.wav` | 5 s | isolate the speaker from the decoders |
| `01-true-feelings.m4a` / `.mp3` | 15 s | short AAC/MP3 check |
| `02-joyeux-anniversaire.m4a` / `.mp3` | 30 s | speech and stereo image |
| `03-gran-vals.m4a` / `.mp3` | 3:02 | long track, seeking and buffering |

If the WAV is silent, the problem is the audio path, not AAC. If the WAV plays
but AAC does not, it is the decoder or the file, not the speaker.

## Photos

The four JPEGs are **baseline** (non-progressive), sRGB, EXIF-stripped and at
most 1400 px on the long side. `photos/thumbs/` holds 700 px versions for the
gallery.

The gallery at `index.html` does **not** navigate to the `.jpg` and does not
navigate at all: tapping a thumbnail opens an overlay inside the same page and
loads the **700 px thumbnail**, the exact size that already renders in the
grid. The 1400 px file is only requested by the explicit "full size" link or
the zoom tap. `viewer.html?p=photos/...` still works for direct links and does
the same thumbnail-first display.

Progressive JPEGs were one crash: Safari on this port died when a photo was
opened as a raw image document. Document navigation plus a 1400 px decode was
the other suspect, so both are avoided now.

## Audio is a separate page

`index.html` contains **no `<audio>` element** on purpose. On 2026-12-08 the
combined page loaded its thumbnails, played nothing, and then would not open a
photo. `mediaserverd` on this port crashes
(`CRASH mediaserverd ... no EAGLContext given`) on every boot, and an audio
element must not be able to take the gallery down with it.

Open `audio.html` for sound. It has one player, starts with the uncompressed
**PCM WAV**, and prints the `MediaError.code` when the player refuses a file.
A silent WAV means the audio device/HAL; a WAV that plays but AAC does not
means the decoder or the file.

### If the player says error 4

On 2026-12-09 all three formats fetched with `206` and the right MIME type, and
`canPlayType` said `maybe`, but the player returned
`error 4: MEDIA_ERR_SRC_NOT_SUPPORTED` even for PCM WAV. The ring showed why:
`mediaserverd` creates a 1024x768 `'420f'` surface for the media element, then
crashes at `pc 0x0` after four `no EAGLContext given` lines. The `<audio>`
element, not the file or the server, kills the media server.

The page therefore has a second path under **WebAudio (no media element)**:
it fetches the file, decodes it with `decodeAudioData`, and plays it through
an `AudioBufferSourceNode`; the **440 Hz tone** button tests the output device
with no file at all. Neither path asks for the media element's video surface.
If WebAudio plays, use it; if the tone is silent too, the audio output itself
is down on that boot.

After heavy Safari use the WebKit processes can be killed with SIGKILL
(jetsam); then no page loads even though Wi-Fi is up. Restart through TWRP
(Reboot → System), not from iOS.

## Diagnostics on the phone

Open `diag.html` and tap **Run**. It reports:

- the user agent and `navigator.onLine`,
- `GET /health`,
- `Range: bytes=0-1` for a thumbnail, the full JPEG, the WAV, the AAC and the
  MP3, with the status, `Content-Range` and `Content-Type`,
- a thumbnail and full-size decode test,
- `canPlayType` for `audio/mp4`, `audio/mpeg`, `audio/wav`, `audio/x-wav`,
- whether Safari can reach the on-device installer on
  `http://127.0.0.1:8081/health` (no-cors, 5 s timeout). The installer logs
  every request, so a success here plus a new `GET /health` line in
  `installer.log` proves that loopback works; a failure means the browser
  never sent the request.

That page distinguishes a server/Range problem from a decode or audio-server
problem without a PC. Photograph or transcribe its output when reporting a
media failure.

## Also in the drop zone

The same files are included in the drop package and land in
`/private/var/herolte/media/`. iOS's Music and Photos apps keep their own
databases (`MediaLibrary.sqlite`, `Photos.sqlite`) and do not import loose
files, so Safari over the LAN remains the reliable path.

## Licenses

Sources, authors and licenses are listed in
[`media/README.md`](https://github.com/MeterCraft/ios-herolte/blob/herolte/media/README.md).
Keep that file accurate if you replace the media, and keep the 48 kHz and
baseline-JPEG properties.
