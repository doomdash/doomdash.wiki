- **Electron**
There is multiple reasons for this choice:
  - I am familiar with ts/react stack
  - Frontend tech will provide broad capabilities for building engaging cross-platform UI.
Due to electron's main drawback with very large package size (200mb +) I thought about *Tauri*, but:
  - Tauri requires Rust for backend. And it will be super difficult to implement backend functionality if built-in plugins will be not enough (and they will). While keeping TS everywhere will empover contributors commit to both frontend and backend simultaneously.
  - Tauri may broke after OS will update it's webview. I believe that electron app is more time-proof: node and chrome encapsulated in it and it will work for long without updates. SSGL launcher is good example - it's working for 6 years without updates, just use old chrome under the hood.
  - I worked with tauri and it is not very mature. Simple problems may require a lot of time to solve, because built-in plugins are usually not enough

- **Electron-builder**
I considered `electron-forge` and tried it for building a prototype, however few issues arose:
  - It can't build to `.appimage`
  - It do not have easy way to ad-hoc sign macos app
  - It can't package app to portable single .exe for windows
Electron-builder claims to solve this issues, so i think it will be the choice

- **React**
I'm familiar with it and it is mature popular framework. Supported by most tools.

- **Motion**
For react animations I guess it's the most popular solution. It has pretty simple API which will allow easily prototype animations without low level css writing.
