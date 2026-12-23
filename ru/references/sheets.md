# Листы «на вырезку»

Персонаж рисуется не одной картинкой, а листами, которые потом режутся на слои. Промпты к генератору пиши
по-английски: так точнее. Общие правила для всех листов, впиши их в каждый промпт:

- фон везде ровный пурпурный `#FF00FF`, и между прядями тоже; на персонаже нет ни пурпурного, ни розового (иначе он
  прорежется дырами);
- одинаковая рамка во всех клетках: бюст уже клетки, оба плеча и верх обеих рук целиком внутри, по бокам пустое
  поле не меньше 10 %, режет только нижний край;
- **строго анфас**: голова и тело не повёрнуты, нос ровно между глазами, оба уха видны одинаково, плечи на одном
  уровне. Повёрнутую голову нельзя поворачивать на шее, она будет выглядеть сломанной;
- никакого текста, логотипов, свечения, теней на фоне; плоская заливка, одна ступень тени.

**Лист слоёв** (3 клетки в ряд):

```
A character sheet drawn for cutting into layers. Flat pure magenta background #FF00FF everywhere,
including the gaps between strands of hair; nothing on the character is magenta or pink.
Three equal cells in one row, the same framing in each:
1. {CHARACTER: who, age, face, hair, clothes, colours with hex}, complete, calm face, mouth closed.
2. The same person with ALL the hair removed: a plain bald scalp, ears visible, everything else identical to cell 1.
3. ONLY the hair, as one piece like a wig, the same size and place as in cell 1, nothing else.
Strictly straight on: head and body not turned at all, the nose exactly between the eyes, both ears equally
visible, shoulders level. Both shoulders and the tops of both arms whole inside the cell, a magenta gap of at
least 10% at the left and right; only the bottom edge cuts the bust. Proportions: {NUMBERS FROM THE SILHOUETTE}.
Style: {STYLE BIBLE}. No loose strands by the face or the ears.
Image 1: {who it is}. Image 2: the style sample, use it only for how things are drawn. Image 3: the proportions.
Avoid: text, logos, glow, shadows on the background, three-quarter view, cropped arms.
```

То, что сидит в волосах (очки на лбу, заколка), идёт в слой волос. Очки на глазах и серьги остаются на лысой голове.
Ничего не засовывай за ухо: оно окажется на шве между головой и волосами.

**Главный урок после этого листа:** генератор, которого дважды попросили нарисовать одно лицо, рисует двух разных людей. Поэтому
рты, глаза и выражения теперь делаем не листами, а правкой одного участка лысого кадра: вырежи квадрат вокруг рта, попроси
изменить только рот, верни ответ на место по масштабу и сдвигу и оставь от него только зону рта с мягким краем. Вне зоны
кадр остаётся прежним до пикселя. Не совпало вне зоны: модель перерисовала картинку, повтори. Порядок, слова для
каждого рта и проверки: `../../references/pictures.md`. Листы ниже оставлены как старый способ для пробы стиля.

**Лист выражений**, лысый (3×2). Референс 1: лысая клетка, обрезанная квадратом вокруг фигуры (высокая клетка с
полями слабый референс). Ещё раз опиши словами всю внешность: генератор теряет то, что есть только на картинке.

```
Six faces of this exact bald person from image 1, a 3x2 grid, the same framing, the same face shape,
skin {SKIN HEX sampled from image 1}, keep {MARKS: a mole, clean-shaven}. {FULL LOOK AGAIN}.
1 calm, mouth closed. 2 talking, mouth open mid-word. 3 blink: eyes shut, else exactly like 1.
4 happy. 5 cross or hurt. 6 their own look: {OWN, e.g. a wink, a look down, eyes shut in thought}.
{SAME BACKGROUND, FRAMING, STRAIGHT-ON AND STYLE RULES}
```

**Лист ртов** (3×2), если персонаж говорит. Референс 1: спокойное лицо из листа выражений. Формы по таблице ртов
Престона Блэра:

```
Six mouths of this exact person for lip sync, a 3x2 grid, the calm face from image 1, only the mouth changes:
1 pressed (M, B, P). 2 slightly parted (most consonants). 3 wide with teeth (E, I). 4 open (A).
5 round (O). 6 small and pushed forward (OO, W). Same lips colour, same style. {BACKGROUND AND STYLE RULES}
```

Голый промпт «mouth chart» нарисует другого человека в другом стиле. Пиши его с библией стиля.

**Проверка каждого листа** до нарезки: один и тот же человек во всех клетках, одежда и цвета на месте, руки не
обрезаны, голова не повёрнута, лицо той же ширины, что на образце. Положи лист рядом с образцом в одном масштабе.
Если лицо уплыло, сделай один повтор с более строгим референсом. Уплыло снова: рисуй персонажа заново с первого
листа. Латать уплывшее лицо бесполезно.
