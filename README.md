# watch-website

Open [index.html](index.html) to view the browser demo.

## Why the carousel arrows do not change slides

[index.html](index.html) has Bootstrap-style carousel controls using `data-slide` and `data-slide-to`, but it does not load a Bootstrap script. [script.js](script.js) is empty. Check that a compatible carousel controller is actually initialized before troubleshooting arrow images or active classes.
