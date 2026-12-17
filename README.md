# bilingual-site-toolkit

Notes and patterns for building a page that reads the same in English and
Arabic, taken out of the seven live concept sites on the portfolio, all of
which switch between the two languages.

This is not a framework and there is nothing to install. It is the set of
things that went wrong often enough to be worth writing down.

## The one-line version

Set `lang` and `dir` on the document root, write every directional rule as
a logical property, and isolate a run of Latin text inside Arabic **only
when that run contains no Arabic letters**. Most RTL bugs are one of those
three done halfway.

## 1. Direction belongs to the document, not to a stylesheet

```html
<html lang="ar" dir="rtl">
```

Everything else follows from that. A separate "RTL stylesheet" that
mirrors a dozen rules by hand is how a page ends up correct in one place
and wrong in another, because the two files drift.

## 2. Logical properties already flip. Do not flip them again.

This is the single most common mistake, and it is hard to see because the
page looks fine in one language.

```css
/* right */
.card { margin-inline-start: 16px; padding-inline: 20px; border-inline-start: 3px solid; }

/* wrong - flips, then flips back, and lands on the wrong side in Arabic */
.card { margin-inline-start: 16px; }
[dir="rtl"] .card { margin-inline-end: 16px; margin-inline-start: 0; }
```

A `[dir="rtl"]` override on a logical property is almost always a bug. The
property has already done the mirroring. The override undoes it.

The mapping, in full:

| physical | logical |
|---|---|
| `margin-left` / `margin-right` | `margin-inline-start` / `margin-inline-end` |
| `padding-left` / `padding-right` | `padding-inline-start` / `padding-inline-end` |
| `border-left` / `border-right` | `border-inline-start` / `border-inline-end` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `text-align: left` | `text-align: start` |
| `margin-top` / `margin-bottom` | `margin-block-start` / `margin-block-end` |

`justify-items`, `justify-content` and flex direction are already
writing-mode aware. Leave them alone.

## 3. Bidirectional isolation: the rule, and the trap

**The rule.** Inside an Arabic paragraph, a run of Latin text that has no
strong RTL character in it needs isolating, or the Unicode Bidirectional
Algorithm will reorder its parts.

**Why.** In an RTL paragraph, `70 123 456` is not one number. It is three
European-Number runs separated by neutral spaces. The algorithm orders the
*runs* right to left while each run keeps its own digits, so it renders:

```
456 123 70
```

The reader sees a different phone number from the one in the source.

```html
<!-- right -->
<bdi dir="ltr">+961 70 123 456</bdi>
```

**The trap.** Wrapping a value that *does* contain Arabic letters in
`<bdi dir="ltr">` reverses its runs instead of protecting them:

```html
<!-- wrong -->
<bdi dir="ltr">4 تموز 2027</bdi>   <!-- renders: تموز 2027 4 -->

<!-- right - plain text, following the paragraph -->
4 تموز 2027
```

So an Arabic date, or a time with "م" after it, must **not** be isolated.
Isolation is for a run with no strong RTL character in it. Everything else
follows the paragraph.

In practice that means a conditional, not a blanket wrapper:

```js
function part(label, value) {
  return /[؀-ۿ]/.test(value)
    ? label + value                      // has Arabic: leave it alone
    : { label: label, ltr: value };      // no Arabic: isolate it
}
```

A further catch: `dir="ltr"` on an element cannot reach inside an
attribute. A phone number held in a `title`, `aria-label`, `alt` or
`placeholder` is reordered with no element to isolate it. Store those
unspaced (`+96170123456`) and space them only in visible text.

**You cannot test this by reading `textContent`.** It returns the same
string either way. The only honest check measures where the glyphs
actually landed:

```js
// per token: a Range around it, then getBoundingClientRect().x
// sort by x, and compare against the order the run should read in,
// which is the direction of the token's own parent - not of the page.
```

An isolated run reads left to right *inside* an RTL page, so a checker
that sorts by the root `dir` will report a correct page as broken.

## 4. The language switch

Rewrite leaf text only.

```js
var nodes = document.querySelectorAll("[data-en][data-ar]");
```

Putting `data-en` on a container and assigning `textContent` replaces its
children with a string and **deletes the markup inside it on the first
press**. Every element carrying a translation pair must have no element
children.

Two more, learned the hard way:

- `[hidden]` is only a default. Any `display:` rule beats it, so a filter
  that sets `el.hidden = true` hides nothing unless the stylesheet carries
  `[hidden] { display: none !important }`.
- Never hide anything with `left: -9999px`. Under `dir="rtl"` that is a
  position *inside* the page's inline flow and it tears the layout open
  sideways. Use `inset-inline-start: -9999px`, or better, don't.

## 5. Arabic typography is not Latin typography resized

Arabic faces sit taller and need more leading than a Latin face at the
same point size, and Arabic has no italic — a synthesised oblique is a
mistake, not a style.

```css
html[lang="ar"] {
  --f-body: "IBM Plex Sans Arabic", "Noto Sans Arabic", sans-serif;
}
html[lang="ar"] p  { line-height: 1.9 }
html[lang="ar"] h1 { font-size: clamp(36px, 6.4vw, 70px); line-height: 1.34 }
html[lang="ar"] .eyebrow { letter-spacing: 0; text-transform: none }
```

`letter-spacing` on Arabic breaks the joins between letters. `text-transform`
does nothing, because Arabic has no case. Both should be zeroed, not
inherited.

Arabic-Indic numerals (`٠`–`٩`) are class AN and order left to right among
themselves inside an RTL paragraph, so `لوحة ٠٨` reads correctly without
any intervention.

## 6. What is in this repository

- `css/rtl.css` — the production stylesheet from the Toy City build. It is
  698 bytes, which is the point: almost nothing needs an override once the
  rules above are followed.
- `docs/` — the longer notes.

## Where this came from

Seven live sites, all independent concepts built from real Lebanese
businesses' public material, none of them commissioned. The patterns are
real; the client relationships are not claimed.
