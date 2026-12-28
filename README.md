# North star roadmap

An editable north star roadmap for a reliability program: where it should end up, what to fix first, and what each step depends on.

**Live demo:** https://connormesec.github.io/reliability-roadmap/

The sample is a made-up hockey scores service. Phases run left to right, from now to later, much later and the north star. Tracks run top to bottom, and lines show what each item needs first. Select an item to see everything it depends on and everything it unlocks.

## What you can do

- Add, edit, duplicate, reorder and delete items, or drag them to another phase or track
- Connect items and say why one needs the other. The menus leave out choices that would create a loop.
- Rename, recolor, reorder, add and remove phases and tracks
- Search, undo and redo
- Copy the board as JSON and paste it back in later

Changes are saved in your own browser. Nothing is sent anywhere, and other visitors do not see them.

## Run it

Open `index.html`. It is one file of plain HTML, CSS and JavaScript, with no build step and no packages. The only outside request is for the Archivo font.

To change what visitors see first, edit the JSON in the `example` block of `index.html`.
