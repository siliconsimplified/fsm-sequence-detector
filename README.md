# Silicon Simplified — FSM Sequence Detector Designer

This is a static browser app. It does not require Python, a server, a database, or third-party JavaScript libraries.

## Features
- Mealy and Moore sequence detector generation
- Overlapping and non-overlapping detection
- Separate directed arrows for each input transition, including self-loops
- Transition table
- Input-stream simulator with cycle-by-cycle trace
- Binary, one-hot, and Gray state encoding
- Verilog RTL and a simple Verilog testbench generator
- Responsive layout for desktop and mobile

## Test locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `fsm-sequence-detector`.
2. Upload `index.html` and this `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main`, folder `/ (root)`, and save.
6. GitHub will provide a public URL, usually `https://YOUR-USERNAME.github.io/fsm-sequence-detector/`.

## Add it to a free WordPress.com site
The free WordPress.com plan filters JavaScript and iframe tags, so the application cannot be embedded directly as a live interactive app in a Custom HTML block.
After publishing the app:
1. Open the WordPress dashboard.
2. Go to **Pages → Add New** (or edit the page where you want it).
3. Add a heading such as **FSM Sequence Detector Designer**.
4. Add a paragraph describing the tool.
5. Add a **Buttons** block or a normal link with text **Launch Sequence Detector Designer**.
6. Paste the GitHub Pages URL as the link.
7. Publish/update the page and test the link.

## Important
The application is entirely client-side. It does not transmit user-entered patterns or simulation data to a server.
