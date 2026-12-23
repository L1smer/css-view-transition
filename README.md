# CSS view transitions: a product catalog

A small multi-page catalog where every product opens with a different page transition.
Plain HTML and CSS: no JavaScript, no build step, no dependencies.

**Live demo:** https://l1smer.github.io/css-view-transitions/ (after GitHub Pages is enabled, see below)

## Which file does what

| Product | Transition | File |
| --- | --- | --- |
| Lounge chair | Fade, the browser default | none, the rule in `<head>` is enough |
| Pendant lamp | Slide | `transitions/slide.css` |
| Rubber plant | Zoom | `transitions/zoom.css` |
| Alarm clock | Growing circle | `transitions/circle.css` |
| Headphones | Photo morphs into the big one | `transitions/morph.css` |
| Stoneware mug | Photo morphs, then the text rises | `transitions/morph-and-rise.css` |
| Backpack | Broken on purpose: the page has no `@view-transition` rule | none |
| Speaker | Broken on purpose: one name used on two images | `transitions/duplicate-name.css` |

`styles.css` holds only the look of the pages. Nothing in it is about transitions.

## How it works

1. Both pages have `@view-transition { navigation: auto; }` in a `<style>` tag in `<head>`.
2. You click a link. The browser takes a picture of the old page, opens the new one and animates between the two.
3. The CSS of the page you **open** decides how it looks. That's why each product page links its own transition file, and why going back to the catalog is a plain fade.
4. An element with the same `view-transition-name` on both pages is animated separately, from its old place and size to the new ones.

## Three catches

- **Both pages must turn it on.** If one of them doesn't have the rule, the browser just switches pages. Open the backpack to see it.
- **One name, one element per page.** If two elements on a page share a name, the whole transition is skipped. Open the speaker and check the browser console.
- **Respect reduced motion.** The second rule in that `<style>` tag turns transitions off for people who asked for less motion. To test it in Chrome: DevTools → Rendering → "Emulate CSS media feature prefers-reduced-motion".

**Why is the rule in the HTML and not in a `.css` file?** The browser looks for it very early. In my tests Chrome sometimes looked before an external file had loaded, on a slow connection and also when the pages were opened straight from disk. Then the transition didn't run. Inside `<head>` the rule is always there in time.

Transitions also work only between pages of the same origin, and only in Chrome and Edge 126+, Safari 18.2+ and Firefox 162+. Older browsers open the page without an animation.

## Run locally

```
npx serve .
```

or

```
python -m http.server 8000
```

## Publish with GitHub Pages

1. Create a repository named `css-view-transitions` and push this folder to it.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
