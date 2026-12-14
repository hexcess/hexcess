<div align="center">

<a href="https://github.com/hexcess">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=E1251B&center=true&vCenter=true&width=760&lines=hexcess+%2F%2F+k1ngsl4y3r;Reverse+Engineering+%26+Binary+Analysis;Title+Runners+%26+Graphics+Pipelines;Closer+to+the+Metal" alt="Typing SVG" />
</a>

<br/>

<p>
  <a href="https://github.com/hexcess">
    <img src="https://img.shields.io/badge/GitHub-hexcess-181717?style=for-the-badge&logo=github&logoColor=E1251B" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/Night_City-Arasaka-E1251B?style=for-the-badge&logo=cyberdefenders&logoColor=white" alt="Night City" />
</p>

</div>

---

### `> whoami`

```cpp
#include <cstdint>
#include <string_view>

struct Developer {
    std::string_view handle;
    std::string_view domain;
    std::string_view focus[5];
};

constexpr Developer hexcess = {
    .handle = "hexcess",
    .domain = "Low-Level Systems, Reverse Engineering & Title Runners",
    .focus  = {
        "Reverse Engineering & Binary Analysis",
        "Static & Dynamic Binary Recompilation",
        "Graphics Pipelines: D3D12 & Vulkan",
        "Homelab, Infrastructure & Security Research",
        "Game Systems & Server Engineering"
    }
};
```

I work close to the metal: tearing down shipped binaries to map undocumented behavior, lifting
legacy machine code onto native targets, and wiring the graphics and hook layers that make it run.
The rest of the time is game systems, homelab infrastructure, and defensive tooling.

---

### `> Core Focus`

* 🔍 **Reverse Engineering:** Disassembly and decompilation workflows, control-flow reconstruction, structure recovery, and undocumented format analysis.
* 🔄 **Binary Recompilation:** Translating machine code across architectures through static recompilation and intermediate representation lifting.
* ⚙️ **Systems Programming:** Deterministic, zero-overhead C++ and Rust with direct control over memory layout, calling conventions, and hooks.
* 🖥️ **Graphics & Platform Work:** Rendering layers and platform runners on D3D12 and Vulkan.
* 🛡️ **Security & Infrastructure:** Proxmox homelab, containerized services, and security tooling built as MCP servers for agent workflows.

---

### `> Toolchain`

#### **Languages**
<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=E1251B" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Bash-1E1E2E?style=for-the-badge&logo=gnubash&logoColor=E1251B" alt="Bash" />
</p>

#### **Reverse Engineering & Debugging**
<p>
  <img src="https://img.shields.io/badge/Ghidra-E42217?style=for-the-badge&logo=nsa&logoColor=white" alt="Ghidra" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/LLVM-262D3A?style=for-the-badge&logo=llvm&logoColor=white" alt="LLVM" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

#### **Infrastructure & Graphics**
<p>
  <img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Portainer-13BEF9?style=for-the-badge&logo=portainer&logoColor=white" alt="Portainer" />
  <img src="https://img.shields.io/badge/Vulkan-A41E22?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan" />
  <img src="https://img.shields.io/badge/Direct3D_12-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="D3D12" />
</p>

---

### `> Current Work`

* 🧱 **[Blackwall](https://github.com/Blackwall-xs)** - experimental Xbox Series X|S (GDK) title runner for Windows x64: PE loader, XMem, `d3d12_xs` to PC D3D12, RDNA2 to DXIL. C++20 / CMake, GPL-3.0-or-later.
    * [`blackwall-core`](https://github.com/Blackwall-xs/blackwall-core) - the runner
    * [`blackwall-plan-tasks`](https://github.com/Blackwall-xs/blackwall-plan-tasks) - roadmap, ADRs, PR classes and delivery rules
    * [`blackwall-site`](https://github.com/Blackwall-xs/blackwall-site) - project site: status, gates and the technical overview

---

### `> Current Status`

```text
[STATUS] In the lab: reversing, recompiling, and building tooling.
[REPOS]  Blackwall is public: github.com/Blackwall-xs. Personal tooling stays private.
[MODE]   Everything is open source if you can read assembly.
```

---

### `> Telemetry`

<div align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hexcess&theme=github_dark" alt="GitHub Profile Summary" />
</div>

<br/>

<div align="center">
  <sub><i>"Wake up, samurai. We have a binary to reverse."</i></sub>
</div>
