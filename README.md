# Mariam Sayed – personal website

A one-page site in English and German. No build tools, no frameworks: just open `index.html` in a browser to see it.

## Files

- `index.html` – the whole site. Every text exists twice: `<span lang="en">` and `<span lang="de">`. Edit both.
- `style.css` – colours, fonts and layout. Colours are at the top.
- `datenschutz.html` – short privacy note (German, with an English summary).
- `photo.jpg` – your portrait. To change it, replace this file with another square picture of the same name.
- `cv/Mariam_Sayed_CV_EN.pdf` and `cv/Mariam_Sayed_Lebenslauf_DE.pdf` – *add these yourself* (export from Overleaf, ideally a version without phone number and date of birth).

## Put it online with GitHub Pages

1. Create a free account at github.com if you don't have one.
2. Click **New repository**. Name it exactly `YOURUSERNAME.github.io` (with your GitHub username). Set it to **Public**. Create it.
3. On the new repository page, click **uploading an existing file**, drag in all the files and the `cv` folder, then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two, the site is live at `https://YOURUSERNAME.github.io`.

To change something later: open the file on GitHub, click the pencil icon, edit, and commit. The site updates by itself.

## Optional: your own domain

Buy a domain (e.g. `mariamsayed.de`) from any registrar, then in **Settings → Pages → Custom domain** enter it and follow GitHub's DNS instructions. Tick **Enforce HTTPS** once it's available.
