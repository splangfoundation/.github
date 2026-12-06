# SP Lang Foundation

Welcome to the official GitHub organization for the **SP Programming Language (`splang`)** — a modern, statically typed, natively compiled programming language powered by LLVM.

## Repositories

| Repository | Purpose |
|---|---|
| [**`splang`**](https://github.com/splangfoundation/splang) | Core language toolchain: C++20 compiler (`spc`), ARC/epoll runtime, 24-module stdlib, `spm` package manager, `spls` LSP server, `spd` debugger, formatter, docgen, bindgen, and full test suite |
| [**`installer`**](https://github.com/splangfoundation/installer) | Cross-platform install/uninstall scripts (`install.sh`, `install.ps1`), Windows setup & winget manifests, release packaging scripts |
| [**`vscode-splang`**](https://github.com/splangfoundation/vscode-splang) | Official Visual Studio Code extension (`sp-language-support`), powered by `spls` and `spd` |
| [**`registry`**](https://github.com/splangfoundation/registry) | Official package registry web portal (`registry.splang.shantopaul.com`) and SP-native registry backend service |
| [**`website`**](https://github.com/splangfoundation/website) | Official SP Lang website (`splang.shantopaul.com`) |
| [**`docs`**](https://github.com/splangfoundation/docs) | Language specification, syntax guide, stdlib reference, ADRs, tutorials, and documentation portal (`docs.splang.shantopaul.com`) |
| [**`examples`**](https://github.com/splangfoundation/examples) | 46 numbered SP tutorials, standalone demos, and backend CRUD examples |
| [**`todolist`**](https://github.com/splangfoundation/todolist) | Production full-stack ToDoList reference app (pure SP v4.0.0 backend + Next.js 14 frontend) |
| [**`benchmarks`**](https://github.com/splangfoundation/benchmarks) | Cross-language performance benchmarks (SP vs C/C++/Rust/Java/JS/Python) and backend load benchmarks |
| [**`brand`**](https://github.com/splangfoundation/brand) | Official SP Lang logos, SVG brand kit, and high-resolution assets |

## Architecture & Release Coordination

- **`splangfoundation/splang`** is the canonical version anchor (currently `v4.0.0`). Every compiler release publishes pre-built archives (`spc`, `spm`, `spls`, `spd`, `stdlib/`, `libsp_runtime`).
- **`installer`**, **`vscode-splang`**, **`registry`**, **`examples`**, and **`benchmarks`** consume released `splang` binaries without coupling to C++ compiler internals.
- **Original Monorepo History:** All repositories above were migrated with full per-file git commit history preserved from [`shantopaul/SP-Language`](https://github.com/shantopaul/SP-Language).

## Links

- **Website:** https://splang.shantopaul.com
- **Documentation:** https://docs.splang.shantopaul.com
- **Package Registry:** https://registry.splang.shantopaul.com
