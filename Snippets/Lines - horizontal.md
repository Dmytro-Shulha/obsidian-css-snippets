# Lines - horizontal
```css
/* Horizontal gradient line in Preview as per Obsidianite theme */
.markdown-preview-view hr {
  margin-block-start: 4em;
  margin-block-end: 4em;
}

.markdown-preview-view hr,
div:not(.CodeMirror-activeline)>.HyperMD-hr-bg {
  border: none;
  height: 0;
  border-bottom: 1px solid;
  border-image-slice: 1;
  border-width: 1px;
  border-image-source: linear-gradient(to right,
          transparent,
          var(--base3), /* PB changed from var(--text-accent) */
          transparent);
}

div:not(.CodeMirror-activeline)>.HyperMD-hr-bg {
  top: 50%;
}

.markdown-preview-view hr::after,
div:not(.CodeMirror-activeline)>.HyperMD-hr-bg::after {
  content: '§';
  display: inline-block;
  position: absolute;
  left: 50%;
  transform: translate(-50%, -50%) rotate(60deg);
  transform-origin: 50% 50%;
  padding: 0.5rem;
  color: var(--base3); /* PB changed from var(--text-sub-accent) */
  background-color: var(--base1);
}

/* Setting the gap above and below a hor. line, incl. footnotes ……
/* …… but footnotes can be set separately - see section Footnotes */
div.markdown-preview-section hr {
  margin-block-start: 30px;
  margin-block-end: 40px;
}
```

## Three dots for scene breaks in selected notes

For a chapter with several scenes, add `scene-dots` to the note's `cssclasses` list. Put `***` on its own line with a blank line on each side. In Reading view, each scene break will look like this:

<p align="center">• &nbsp; • &nbsp; •</p>

Copy just the block below into a CSS snippet. Use it on its own. It leaves the Markdown intact and applies to all horizontal rules in the chapter body, regardless of which Markdown marker you used.

```css
@media screen and (forced-colors: none) {
  .markdown-preview-view.scene-dots hr:not(.footnotes *, .internal-embed *, .markdown-embed *, .callout *, blockquote *, li *) {
    width: 3em;
    height: 1em;
    margin: 1.5em auto;
    border: 0;
    padding: 0;
    color: inherit;
    background: radial-gradient(circle, currentColor .15em, transparent .2em)
      left center / 1em 1em repeat-x;
  }

  .markdown-preview-view.scene-dots hr:not(.footnotes *, .internal-embed *, .markdown-embed *, .callout *, blockquote *, li *)::before,
  .markdown-preview-view.scene-dots hr:not(.footnotes *, .internal-embed *, .markdown-embed *, .callout *, blockquote *, li *)::after {
    content: none;
  }
}
```
