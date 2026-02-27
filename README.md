# Tauri + Vanilla

This template should help get you started developing with Tauri in vanilla HTML, CSS and Javascript.

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)

## Setup and Running

To run this application, you must first install the necessary system dependencies and the JavaScript packages.

### Linux Prerequisites

If you are on Debian/Ubuntu, you will need to install various system packages such as GTK and WebKit bindings in order for the Rust/Tauri backend to compile properly:

```bash
sudo apt update
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Run the development server**:
   ```bash
   npm run tauri dev
   ```

This command will automatically compile the Rust backend and launch the application's frontend locally. 
Please ensure that you have the [Rust toolchain installed](https://tauri.app/v1/guides/getting-started/prerequisites) before attempting to run it.

## Packaging for Linux

To build a standalone executable and installers for your Linux desktop, simply use the Tauri build command. By default, Tauri will compile both an `AppImage` and a `.deb` package for Debian/Ubuntu-based systems.

1. **Build the application**:
   Ensure you have all dependencies installed as mentioned above, then run:
   ```bash
   npm run tauri build
   ```

2. **Locate the installers**:
   Once the compilation finishes (this may take a few minutes as it creates a highly optimized release build), you can find your packages inside the final target directory:
   - Bundle directory (for `.deb` and `AppImage`): `src-tauri/target/release/bundle/`
   - Raw binary executable: `src-tauri/target/release/basic-tauri-app`
