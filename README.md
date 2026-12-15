# How to edit this website

All the text is in `index.html`. Open it here on GitHub, click the pencil icon, change the text, then click **Commit changes**. The site updates a few minutes later.

Change the words between the tags and leave the tags (anything inside `< >`) as they are.

## Add a paper

Copy this, paste it under a line that says `PAPER ... ends`, and fill it in:

```html
<article>
  <h4>Title of the paper</h4>
  <p class="with">with <a href="https://coauthor-website.com">Coauthor Name</a></p>
  <div class="act">
    <details><summary>Abstract</summary>
      <p>Paste the abstract here.</p>
    </details>
    <a href="https://link-to-the-draft">Draft</a>
  </div>
</article>
```

No coauthor: replace that line with `<p class="with">single-authored</p>`. No draft yet: delete the `Draft` line. No abstract: delete from `<div class="act">` to `</div>`.

## Add a degree or position

Copy this into the list under BACKGROUND:

```html
<dt>2026 to present</dt>
<dd><strong>Degree or role, institution</strong>
    Short description</dd>
```

## Change the link to the CV or draft

Search `index.html` for `drive.google.com` and replace the address between the quotation marks. The CV link appears twice: in the menu and under Background.

## Change the photo

Upload a new photo named exactly `portrait.jpg`. A vertical photo works best.

## Change the colour

Open `style.css` and change the code after `--green:` near the top.

## If something breaks

Open the file, click **History**, open the last version that worked, and copy its contents back.
