# Basic Electron Vue

A minimal Electron + Vue 3 application that displays "Hello World".

## Prerequisites

- Node.js 18+
- npm

## Setup

```bash
npm install
```

## Development

```bash
npm run dev
```

Builds the Vue app and launches Electron.

## Building for Different Operating Systems

### Local Builds

Build outputs are placed in the `release/` folder.

| Command | Platform | Output |
|---------|----------|--------|
| `npm run dist:linux` | Linux | AppImage + `.deb` |
| `npm run dist:win` | Windows | NSIS installer + portable `.exe` |
| `npm run dist:mac` | macOS | `.dmg` + `.zip` |
| `npm run dist` | Current OS | All targets for your platform |

**Platform requirements:**

- **Linux:** Works directly. Produces `Basic Electron Vue-1.0.0.AppImage` and `basic-electron-vue_1.0.0_amd64.deb`.
- **Windows:** Run on Windows, or on Linux with Wine installed (`wine` + `wine32`).
- **macOS:** Must run on a Mac (Intel or Apple Silicon).

### Building Windows on Linux

To build Windows installers from Linux, install Wine with 32-bit support:

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install wine wine32
```

Then run:

```bash
npm run dist:win
```

### GitHub Actions (Recommended)

The easiest way to build for all platforms is via GitHub Actions. Push to `main` or trigger the workflow manually from the **Actions** tab.

#### When the workflow runs

The workflow is triggered when:

1. You **push** to the `main` or `master` branch
2. You run it **manually** from the Actions tab (workflow_dispatch)

#### Step-by-step workflow

The workflow runs **three parallel jobs** (one per platform). Each job uses a fresh runner with the matching OS.

| Step | What happens |
|------|--------------|
| **1. Checkout** | `actions/checkout@v4` clones your repository into the runner |
| **2. Setup Node.js** | `actions/setup-node@v4` installs Node.js 20 and restores the npm cache |
| **3. Install dependencies** | `npm ci` installs dependencies from `package-lock.json` (fast, deterministic) |
| **4. Build Vue app** | `npm run build` runs Vite and outputs the app to `dist/` |
| **5. Build Electron app** | `electron-builder --linux`, `--win`, or `--mac` packages the app for that platform |
| **6. Upload artifacts** | Build outputs are uploaded as downloadable artifacts |

#### Build outputs per platform

| Platform | Runner | Artifacts |
|----------|--------|-----------|
| **Linux** | `ubuntu-latest` | `linux-build`: AppImage + `.deb` |
| **Windows** | `windows-latest` | `windows-build`: NSIS installer + portable `.exe` |
| **macOS** | `macos-latest` | `macos-build`: `.dmg` + `.zip` |

#### How to download the builds

1. Go to your repo on GitHub → **Actions** tab
2. Click the latest workflow run (or the one you triggered)
3. Scroll to the **Artifacts** section at the bottom
4. Download `linux-build`, `windows-build`, or `macos-build` as needed

## Project Structure

```
├── electron/          # Electron main process
│   ├── main.js
│   └── preload.js
├── src/               # Vue 3 app
│   ├── App.vue
│   └── main.js
├── index.html
├── vite.config.js
└── package.json
```

## License

MIT
