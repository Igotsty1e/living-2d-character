# Pictures drawn for cutting

The most expensive lesson: **an image model asked for the same face twice gives two people.** Draw the face once. Every
other mouth, eye and expression is a small change of that one frame.

Rules for every picture, put them into every prompt:

- a flat pure magenta background `#FF00FF`, between strands of hair too; nothing magenta or pink on the character, or it
  is cut out as holes;
- the same framing every time: both shoulders and the tops of both arms inside, at least 10 % of empty space at the
  sides, only the bottom edge cuts the figure;
- **strictly straight on:** head and body not turned, the nose exactly between the eyes, both ears equally visible,
  shoulders level. A turned head looks broken when it leans;
- no text, logos, glow or shadows on the background; flat fills, one step of shadow.

## 1. Three frames: complete, bald, hair alone

```
A character drawn for cutting into layers. Flat pure magenta background #FF00FF everywhere, including the gaps between
strands of hair; nothing on the character is magenta or pink.
{CHARACTER: who, age, the shape of the face, eyes, nose, jaw, lips, hair, clothes, colours with hex}, calm face, mouth
closed. Strictly straight on: head and body not turned at all, the nose exactly between the eyes, both ears equally
visible, shoulders level. Both shoulders and the tops of both arms whole inside the picture, a magenta gap of at least
10% at the left and right; only the bottom edge cuts the figure. Proportions: {NUMBERS}.
Style: {STYLE PARAGRAPH}. No loose strands by the face or the ears.
Image 1 is the style sample: use it only for how things are drawn, the head size and the framing. This is another
person and must not look like image 1's face.
Avoid: text, logos, glow, shadows on the background, three-quarter view, cropped arms.
```

- **One reference picture,** the accepted style sample. Never an older version of the same character: the old drawing
  drags its face and finish back in.
- **Bald:** an edit of the first frame. "The same picture with ALL the hair removed: a plain bald scalp, ears visible,
  everything else identical. Not zoomed in or out: chin, eyes, ears and shoulders at the same height and size." Name the
  colours of the clothes, or they drift.
- **Hair alone:** an edit of the first frame. "ONLY the hair, as one piece like a wig, the same size and place." Lay it
  beside the first frame: models like to make it bigger. If it differs, cut the hair from the first frame by its
  difference from the bald one.

Things that sit in the hair (goggles, a pencil) go with the hair. Glasses on the eyes and earrings stay on the bald
head. Nothing behind an ear: it lands on the seam.

## 2. Mouths, eyes and expressions: change one zone of the bald frame

1. Mark the zones on this character's own frame: the mouth (an oval from under the nostrils to below the lips, with
   room for a smile), the eyes (with lashes, without brows), the brows.
2. Crop a square round the zone, about twice its width, and enlarge it to the generator's size.
3. Ask for one change, in plain words, and say what stays:

```
Change only the mouth. {MOUTH}. The lips keep exactly the same colour as in the picture, not red, not darker. Everything
else stays identical: skin, nose, chin, shading, framing.
```

4. Fit the answer back onto the crop: match scale and shift on what lies **outside** the zone. If the outside does not
   match, the model has redrawn the picture: throw it away and ask again.
5. Lay only the zone into the frame, with a soft edge. Outside it the frame keeps the same pixels.

If your generator takes a mask (the OpenAI Images API does), the same works with a mask over the zone.

The six mouths of speech, after Preston Blair's chart:

| File | Sounds | Words for the prompt |
|---|---|---|
| `mouth-m` | M, B, P | lips pressed, no smile, exactly as wide as now |
| `mouth-c` | most consonants | lips slightly parted, the upper teeth just showing |
| `mouth-e` | E, I | a little wider, the upper teeth showing |
| `mouth-a` | A | a relaxed rounded opening, upper teeth, the tongue below |
| `mouth-o` | O | an open oval |
| `mouth-u` | OO, W | a small pucker, no lines left at the old corners |

Eyes: shut (a curved lash line), half shut, a little down, left, right. Say "the same eyes: size, shape, irises, whites;
do not enlarge". For a glance let the model change only what is inside the eye opening, or the eye grows.

Expressions in steps, one zone at a time: first the mouth, then the eyes, then the brows, each on the result of the step
before. One big zone for the whole face brings a stranger back.

- A glad face: "a natural happy smile, not wide open, only the upper teeth". "A big open smile" gives a grimace.
- A hurt face is symmetrical: both corners down evenly. One corner down reads as an illness.
- Teeth: separate teeth in a warm white. Left alone, the model paints one white band.

## 3. Check every picture before cutting

- the same person, clothes and colours; arms not cropped; head not turned;
- the width of the face and shoulders against the sample, in numbers;
- **both corners of the mouth enlarged three times, next to the calm frame:** a dark tick or a line left from the calm
  mouth will hang in the air when the lips move;
- the eyes no more than 3 % wider than the calm ones; the edge of the zone invisible.
