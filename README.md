# combative-interactions-animation

**Suggested repository name:** `combative-interactions-animation`
(rename freely — this is just a suggestion)

**Suggested repository description:**
> A self-contained HTML5 canvas animation visualizing the four combative interaction mechanisms in fungal antagonism — hyphal interference, mycoparasitism, competition, and antibiosis — based on Awan & Asiegbu (2021), *Forest Microbiology*, Ch.5.

## What this is

`combative_interactions.html` is a single-file, dependency-free animation (HTML + CSS + vanilla JavaScript, rendered with the Canvas 2D API) that dramatizes four fungal antagonism mechanisms described in the cited source. It runs entirely client-side — no build step, no server, no external libraries.

| Scene | Time range | Mechanism |
|---|---|---|
| Title | 0:00 – 0:05 | Overview / framing |
| Hyphal Interference | 0:05 – 0:30 | *Phlebiopsis gigantea* vs. *Heterobasidion annosum* |
| Mycoparasitism | 0:30 – 0:58 | *Trichoderma* sp. parasitizing a host hypha |
| Competition | 0:58 – 1:23 | *Xylaria hypoxylon* racing for a shared wood substrate |
| Antibiosis | 1:23 – 1:43 | *Diplodia pinea* vs. *Botrytis cinerea*, inhibition at a distance |
| Closing | 1:43 – 1:50 | Summary |

Total runtime: 1 minute 50 seconds, looping continuously when previewed normally.

All illustrations (the dual-fluorescence schematic, hyphal swelling, enzyme diffusion, etc.) are original stylized drawings created for this animation — they are **not** reproductions of any published figure from the source chapter.

## How to view it

Open `combative_interactions.html` in any modern desktop browser (Chrome, Firefox, Safari, Edge). No installation required.

## How to export it as a video

A **"● Record & Auto-Download"** button is built into the page (top-right corner). Clicking it:
1. Restarts the animation from 0:00.
2. Captures the canvas via the `captureStream()` + `MediaRecorder` Web APIs.
3. Plays through the full 1:50 once, then automatically stops recording and downloads the file — no further interaction needed.

The output container/codec (MP4+H.264 vs. WebM+VP9) depends on what the visitor's browser supports; the script detects this at runtime and the downloaded filename's extension always matches the actual format produced. This has not been verified to produce a download in every browser/version — test it once after cloning.

## Source

Awan, H. U. M., & Asiegbu, F. O. (2021). Interspecific interactions within fungal communities associated with wood decay and forest trees. In *Forest Microbiology* (Ch. 5). Elsevier. DOI: [10.1016/B978-0-12-822542-4.00020-6](https://doi.org/10.1016/B978-0-12-822542-4.00020-6)

## Credit

Animation designed by Hafiz Umair Masood Awan.

## License

MIT — see [LICENSE](LICENSE). The animation code is original work; the underlying scientific facts and citations belong to their respective copyright holders (Elsevier / the cited authors) and are referenced, not reproduced.
