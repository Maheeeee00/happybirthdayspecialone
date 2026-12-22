# Birthday heart tree

An interactive birthday page made of `index.html` and a `photos` folder. No build step or dependencies.

## Personalise

Open `index.html`, search for `Personalise here`, and edit:

- `NAME`: your friend's name
- `FROM`: your name, to sign the letter
- `PHOTOS`: the slideshow. Replace `photos/1.jpg` to `photos/6.jpg` with your own, and edit the captions
- `--blur`: how blurred the slideshow is. Set it to `0px` to show the photos clearly
- `WISHES`: the wishes shown when the tree is tapped

The letter text is in the `<section id="letter">` block.

## Deploy on Vercel

1. Push these files to a GitHub repository, with `index.html` and the `photos` folder at the top level.
2. In Vercel, choose Add New > Project and import the repository.
3. Set Framework Preset to Other, leave the build settings empty, and deploy.

## Sample photos

All are CC0 stand-ins. 1, 3, 5 and 6 are from github.com/ivanfonin/cc0-photos; 2 and 4 are from the scikit-image sample data.
