# KPN – Interactive SWOT (GitHub Pages)

A single-file, interactive SWOT analysis for KPN. Built with plain HTML/CSS/JS – no external libraries.

## Quick Deploy (GitHub Pages)
1. Create a new GitHub repository (e.g., `kpn-swot`).
2. Upload **index.html** to the root of the repository and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.  
   - **Branch:** `main` (or `master`)  
   - **Folder:** `/ (root)`
4. Click **Save**. After a minute, your site goes live at:  
   `https://<your-username>.github.io/<your-repo>/`
5. Use that URL to embed in Miro via an iframe or link.

## Notes
- All interactivity runs in the browser (localStorage is used to save per-item notes).
- To edit the content, modify the labels and `data-detail` attributes inside the HTML.

_Last prepared: 2025-08-11_
