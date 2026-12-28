# Wedding invitation: Ruchita & Piyush, Dipti & Vishal

A wedding website that scrolls down by itself. No build step and nothing to install.

- `index.html`: the whole invitation (design, artwork, animation)
- `ganesh.jpg`: the Ganesha artwork
- `music.mp3`: the background music. To use another song, replace this file and keep the same name

Keep all of these files together in the same place.

## Put it online with GitHub Pages

1. Create a new public repository on GitHub.
2. Choose "uploading an existing file", drag in the files from this folder (not the folder or the zip), then commit.
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", then branch `main` and folder `/ (root)`, and save.
4. After a minute or two the link is `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Change the text

Open `index.html` and search for `const S=[`. Each line there is one scene, with its wording, date, time and length in seconds (`s:`).
The countdown date is on the line starting `const big=`. The calendar link is the `id="cal"` line.
