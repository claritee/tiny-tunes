# Tiny Tunes

A music-making web app for children aged 4 to 6: tap animals or a xylophone, loop drum beats, record and play back.

The whole app is `index.html`. There is nothing to install or build, and the sounds are made in the browser. The app makes no requests to other websites: the font (Baloo 2, licence in `OFL.txt`) is inside the file.

## Run it on your computer

    python3 -m http.server 8000 --bind 127.0.0.1

Then open http://localhost:8000.

## Host it on GitHub Pages

Put these files at the top of a repository, then go to Settings > Pages, choose "Deploy from a branch", and pick `main` and `/ (root)`.

A Pages site can normally be opened by anyone who has its address, even when the repository is private.
