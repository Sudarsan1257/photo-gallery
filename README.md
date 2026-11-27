# JavaScript Interactive Photo Gallery

An interactive photo gallery built with HTML, CSS, and vanilla JavaScript as part of the Coursera **Interactivity with JavaScript** course assignment.

## Live Demo
[View Live Gallery](https://sudarsan1257.github.io/photo-gallery/)

## Features
- **Interactive Preview:** Hovering over any thumbnail updates the main preview container (`#image`) with that photo as the background image and displays its `alt` text.
- **Automatic Reset:** Moving the cursor away from a thumbnail resets the preview container to its default background and placeholder text.

## Project Structure
- `index.html` — Page structure and image elements with `onmouseover` and `onmouseout` event triggers.
- `style.css` — Styling and layout rules for the preview box and gallery thumbnails.
- `script.js` — JavaScript functions (`upDate()` and `undo()`) that dynamically modify the DOM.
- `image1.jpg` & `image2.jpg` — Gallery image assets.

## Running Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Sudarsan1257/photo-gallery.git](https://github.com/Sudarsan1257/photo-gallery.git)
   ```
2. Open `index.html` in a web browser, or run a local server inside the project folder:
   ```bash
   python3 -m http.server 8080
   ```
