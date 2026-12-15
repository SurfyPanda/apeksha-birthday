# Happy Birthday, Apeksha 🌝

A small interactive birthday world. One HTML file, no dependencies, works offline.
Just open `index.html` in a browser (double-click it).

## The path through it

1. **The envelope** — press and hold the wax seal until it cracks.
2. **The letter** — a typed note, a live counter of days alive, and a scratch card
   under the foil.
3. **The cake** — blow the candles out with your actual breath (microphone),
   or tap them. Confetti and the birthday song when the last flame dies; it
   keeps playing quietly through the rest of the visit.
4. **The play room** — four optional toys:
   - 🎈 pop the balloons to build a sentence
   - 🎁 six gift boxes (your coupon, memory, promise…)
   - 🕯️ write a wish and release a lantern (it is remembered next visit)
   - 📸 the photo polaroids
5. **The finale** — fireworks, her name made of particles, and a card you can
   save as a PNG.

Extras: tap the moon five times, press `Esc` to skip ahead, the speaker button
mutes everything. Progress is stored in `localStorage`, so a second visit says
"welcome back".

## Making it yours

Everything personal is in one block at the top of the `<script>` in `index.html`:

```js
const CFG = {
  name: 'Apeksha',
  birthday: '2008-12-15',   // ← her real birth date, this drives the day counter
  letter: [...],            // the typed paragraphs
  scratch: '...',           // the message under the foil
  balloons: [...],          // one word per balloon
  gifts: [...],             // the six boxes
  captions: [...]           // polaroid captions, in order
};
```

Also editable: the finale copy and the footer line, both plain HTML near the
bottom of the file.

## Photos

Photos live in `photos/` and are listed in `photos/list.js`:

```js
window.PHOTOS = ['1.jpg', '2.jpg'];
```

Drop your own images in that folder and list the filenames. If `list.js` is
empty, the page falls back to looking for `photos/1.jpg`, `2.jpg`, … in order.
Portrait images look best; the frame crops to 2:3.

## The music

`happy-birthday.mp3` sits next to `index.html` and plays when the
last candle goes out. Keep the two files together when you send them — there is
no synthesised tune anymore, so if the MP3 is missing there is no song (the
rest of the page still works). The 🔊 button mutes the song too.

The song is “Happy Happy Happy Birthday” by Rodger Raino (2013), from the
New Happy Birthday Song Contest, used under CC BY 3.0:
http://creativecommons.org/licenses/by/3.0/

## Notes

- Microphone access is optional. If it is blocked, the candles are tappable.
- Respects `prefers-reduced-motion`: fireworks, confetti and the particle name
  are toned down.
- Sound effects are synthesised with the Web Audio API. The only audio file
  is `happy-birthday.mp3`.
