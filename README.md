# Undangan Wisuda

Static invitation website for wisuda.

## View locally

### Option 1: Open directly
1. Open `index.html` in your browser.
2. This works for quick preview, but some browser features may require a local server.

### Option 2: Run a local static server
From the project folder:

```bash
cd /Users/nazla/Desktop/Undangan-wisuda
python3 -m http.server 8081
```

Then open:

```text
http://127.0.0.1:8081
```

If you want to open it from another device on the same network, find your Mac IP and use:

```bash
ipconfig getifaddr en0
```

Then use the IP address, for example:

```text
http://192.168.100.10:8081
```

## Deploy publicly

### GitHub Pages
1. Create a GitHub repository and push this folder to it.
2. In the repository settings, enable GitHub Pages.
3. Set the source to `main` branch and `/ (root)`.
4. The site will be available at `https://<username>.github.io/<repository>`.

### Optional Node-based deployment
If you want Node.js support, install dependencies first:

```bash
npm install
```

Then run:

```bash
npm start
```

To deploy using `gh-pages` (optional):

```bash
npm run deploy
```

## Notes
- Keep the `Assets/` folder and `index.html` together.
- If you add more files, update the repository and redeploy.
