# ⬡ GITHUB·XR: GitHub 3D Universe

![GitHub XR Preview](./screenshot.webp)

GITHUB·XR is an immersive 3D visualization tool that transforms GitHub profiles and repositories into an interactive cosmic experience. Using Three.js and the WebXR API, it allows users to explore the "universe" of a developer's work in breathtaking detail.

## ✨ Features

- **Multi-Dimensional Views**:
  - ◉ **Galaxy**: Repositories arranged in sprawling spiral arms around the user hub.
  - ◎ **Solar**: A planetary system where top repositories orbit the user like planets.
  - ⬡ **Network**: A clustered view grouping repositories by their primary programming language.
  - ⏱ **Timeline**: A chronological stream of repository updates, visualized as a cosmic path.
- **Immersive XR**: Full support for VR and AR via WebXR, allowing you to literally step inside a GitHub profile.
- **Real-time Data**: Powered by the GitHub API to fetch live profile stats, repository details, and contributor information.
- **Interactive Exploration**: Click on "stars" to dive into repository details and view contributors.

## 🚀 Getting Started

Since this is a single-file application, getting it running is simple:

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/github-webxr-vis.git
   ```
2. Open `index.html` in any modern web browser (Chrome, Edge, or Firefox recommended).
3. Enter a GitHub username or `owner/repo` in the search bar and hit **SCAN**.

## 🛠 Tech Stack

- **Three.js**: For the 3D rendering engine and cosmic effects.
- **WebXR API**: For immersive Virtual and Augmented Reality experiences.
- **GitHub REST API**: For fetching real-time developer data.
- **CSS3/HTML5**: For the futuristic, cyberpunk-inspired HUD.

## 🎮 Controls

- **Rotate**: Left-click and drag to orbit the camera.
- **Zoom**: Use the mouse wheel to zoom in and out.
- **Select**: Click on a repository node to view its details.
- **XR Mode**: Click **ENTER XR** to start a VR/AR session (requires compatible hardware).

## 📜 License

MIT License
