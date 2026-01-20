Todo:

- See git commits for what files were changed.

- Testing this in C:\Users\Josh\Documents\GitHub\work\test-pdfjs-pagebookmark-viewer\custom_viewer\

- think ctrl-f is being trapped

-I think removing annotations stuff broke the toc links. it also broke the form fields in md letters but not sure if that's important.

-There is a lot more that can be removed

-Try minifying

    terser pdf.mjs -o pdf.mjs --compress --mangle

    terser pdf.worker.mjs -o pdf.worker.mjs --compress --mangle

  - Works well, about 50% reduction. Interested to see what gzip could do

- I edited the locale file, but it reverted? spread labels should be "1-page" and "2-page"

- css & html could be minified
- not sure if fonts folder is required
- wasm license files could be deleted
- iccs folder not needed? not needed
- cmaps folder not needed? only if PDFs are using special characters and asian fonts
- images could be pruned.  Can embed svgs in html or otherwise bundle?
  - https://chatgpt.com/c/696abeb0-e6ec-8329-9b3d-b1ca126d449b
- probably should keep fonts folder
