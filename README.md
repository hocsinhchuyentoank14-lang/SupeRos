<div align="center">

# SupeROs · Siêu Cấp OS

**Hệ điều hành AI-Native Thuần 100% Rust — Tương thích Nhị phân Nguyên bản Đa nền tảng**  
*A 100% Pure-Rust, AI-Native Operating System with Dual Native ABI & Self-Adapting App Runtime*

[![Language: 100% Pure Rust](https://img.shields.io/badge/Language-100%25%20Pure%20Rust-orange?style=for-the-badge&logo=rust)](#)
[![Dependencies: Zero External Crates](https://img.shields.io/badge/Core%20Dependencies-0%20External%20Crates-blue?style=for-the-badge)](#)
[![Core Legacy C/C++: Zero](https://img.shields.io/badge/Core%20C%2FC%2B%2B-Zero%20Legacy-success?style=for-the-badge)](#)
[![MCP Native: 46 Namespaces / 411 Tools](https://img.shields.io/badge/AI--Native%20MCP-46%20Namespaces%20%C2%B7%20411%20Tools-10A37F?style=for-the-badge)](#)
[![Status: Preview Showcase](https://img.shields.io/badge/Repo%20Status-Overview%20Only%20(No%20Source%20Code%20Yet)-informational?style=for-the-badge)](#)

[🇻🇳 Tiếng Việt](#-tiếng-việt--giới-thiệu-hệ-điều-hành-superos-siêu-cấp-os) · [🇬🇧 English](#-english--introducing-superos-siêu-cấp-os)

</div>

---

> [!NOTE]
> **Thông báo trạng thái kho lưu trữ / Repository Notice:**  
> Kho lưu trữ này hiện đóng vai trò **trang giới thiệu chính thức** về kiến trúc, tính năng và hệ sinh thái của **SupeROs (Siêu Cấp OS)**. **Mã nguồn hiện chưa được công bố/đẩy lên kho lưu trữ này.**  
> *This repository currently serves as the **official overview & showcase** for **SupeROs (Siêu Cấp OS)**. **Source code has not been published here yet.***

---

## 🇻🇳 Tiếng Việt — Giới thiệu Hệ điều hành SupeROs (Siêu Cấp OS)

### 1. Tầm nhìn & Triết lý Thiết kế

**SupeROs** *(còn gọi là **Siêu Cấp OS**)* là một hệ điều hành thế hệ mới được thiết kế và xây dựng theo hướng **Clean-Room 100% thuần Rust** (**không dùng mã C/C++ kế thừa trong nhân và userland lõi, không phụ thuộc crate bên thứ ba ở lõi hệ thống**), tập trung vào 3 đột phá đồng thời:

1. **Tương thích nhị phân nguyên bản (Dual Native ABI Personality):** Hướng tới chạy trực tiếp ứng dụng **Windows (`PE32`/`PE32+`, `.exe`, `.msi`)** và **macOS (`Mach-O`/`Universal2`, `.app`, `.dmg`)** trên cùng kiến trúc CPU (`x86_64` làm chủ lực, kiến trúc HAL sẵn sàng cho `ARM64`) — **không biên dịch lại ứng dụng đích, không cần máy ảo cho tiến trình native, và không giả lập CPU** cho cùng tập lệnh.
2. **Hệ điều hành AI-Native từ tầng Nhân (Schema-First MCP & Code Mode):** Mọi dịch vụ và ứng dụng hệ thống đều khai báo schema duy nhất tại thời điểm biên dịch, tự động phơi bày toàn bộ hệ điều hành qua **Model Context Protocol (MCP)** và **Code Mode (DSL + WebAssembly WIT)** để AI có thể quan sát, tự động hóa và phối hợp đa tác vụ an toàn dưới **4 tầng bảo vệ (`T0–T3`)** và **AI Shadow Branch (Copy-on-Write)**.
3. **Tự thích nghi ứng dụng ("Thích nghi 1 lần — Tự chạy mọi ứng dụng sau"):** Với các hệ sinh thái ứng dụng khác (Android `.apk`/`.xapk`/`.apkm`/`.aab`, Linux `ELF`/`.AppImage`/`.deb`/`.rpm`/`.flatpak`, macOS, hoặc Windows thiếu runtime), động cơ AI tự thích nghi **`superos-adapt`** tự phân tích, cài đặt runtime userspace ký số `Ed25519` trong nhánh cô lập và lưu tri thức để mọi ứng dụng kế tiếp mở mượt như ứng dụng bản địa.

---

### 2. Quy mô Kỹ thuật Nổi bật (Nội bộ Hiện tại)

| Chỉ số kỹ thuật | Quy mô thực tế |
| :--- | :--- |
| **Ngôn ngữ lõi OS** | **100% Pure Rust** (`0` tệp C/C++ lõi · `0` external crates.io trong lõi OS) |
| **Kiến trúc mô-đun** | **80 Rust Crates** (78 workspace crates + 2 bare-metal crates: `superos-boot` UEFI GOP & `superos-kernel-bare`) |
| **Quy mô mã nguồn lõi** | **566 tệp `.rs`** · **~371.000 dòng mã Rust** |
| **An toàn bộ nhớ** | Áp dụng nghiêm `#![forbid(unsafe_code)]` trên toàn bộ crate an toàn; cô lập tuyệt đối `unsafe` kèm kiểm toán `// SAFETY:` ở biên phần cứng/FFI |
| **Chuẩn AI-Native MCP** | **46 Namespaces** · **411 MCP Tools** · **111 MCP Resources** · **5 System Prompts** (sinh tự động, `0` drift) |
| **Kiểm thử & Đặc tả** | **66 Conformance Suites** (`superos-conformance`) · **33 tài liệu Kiến trúc & RFC** |

---

### 3. Kiến trúc Tổng thể

```mermaid
flowchart TD
    subgraph AI["Tầng Điều khiển AI-Native (Pure Rust)"]
        BOSS["SuperBoss v2.0 (Đa AI: Antigravity · Claude · Grok · Muse · Local GGUF/Ollama)"]
        MCP["superos-mcpd (46 Namespaces · 411 Tools) & superos-codemode (DSL + Wasm WIT)"]
        ADAPT["superos-adapt (AI Tự thích nghi APK/Linux/macOS/Win + SuperGMS)"]
    end

    subgraph APPS["Hệ sinh thái Ứng dụng Bản địa & Đa nền tảng"]
        NATIVE["Native Apps: SuperBrowser (Superium) · SuperFiles · SuperOffice · SuperVideo/Audio/CAD · SuperChat · SuperMusic"]
        COMPAT["Native Binaries: Windows PE/NT (.exe) · macOS Mach-O (.app) · Android (.apk) · Linux (ELF/AppImage)"]
    end

    subgraph SERVICES["Dịch vụ Hệ thống Userspace Cô lập (Pure Rust)"]
        UI["superos-compositor (SuperSurface Zero-Copy) & superos-ui (Hybrid Solid Matte)"]
        GPU["superos-gpu (SuperIR: DXBC/DXIL/AIR/SPIR-V · SuperScale) & superos-gaming"]
        FS["SuperFS (CoW Superset + AI Shadow Branch) · SuperDB · superos-net (TLS 1.3 + Zero-Trust Firewall)"]
        SEC["superos-sec (4-Tier Guard T0–T3 · Taint Tracking · superos-authd · Zero-Ban Anti-Cheat Gate)"]
    end

    subgraph KERNEL["Ring 0: Modular Hybrid Kernel & Bare-Metal UEFI (100% Rust)"]
        KCORE["superos-kernel & superos-kernel-bare (MM · Sched · Object/Capability · SuperRing IPC)"]
        SUBSYS["Dual Personality Dispatchers: NT Kernel/Win32 (ntoskrnl · nt-sys-loader · win32k) & XNU/Mach-O"]
        HAL["superos-hal & superos-boot (UEFI GOP · x86_64 Hybrid P+E / AMD X3D · ARM64 Ready · IOMMU · TPM 2.0)"]
    end

    BOSS <--> MCP
    ADAPT <--> MCP
    MCP -->|"4-Tier T0–T3 + Shadow Branch"| SEC
    NATIVE --> UI
    COMPAT --> SUBSYS
    UI --> GPU
    UI --> FS
    SERVICES --> KCORE
    KCORE --> SUBSYS --> HAL
```

---

### 4. Các Trụ cột Công nghệ Cốt lõi

#### Nhân lai Mô-đun, Bare-Metal UEFI & Bảo mật Phần cứng
- **Modular Hybrid Kernel (`superos-kernel` / `superos-kernel-bare`):** Nhân Rust tối giản phụ trách quản lý bộ nhớ, bộ lập lịch tối ưu đa kiến trúc CPU (Intel Hybrid P/E-Core, AMD Zen/X3D CCD Affinity, sẵn sàng ARM64 TSO), hệ đối tượng Capability và cơ chế IPC zero-copy **`SuperRing`**.
- **Bootloader UEFI GOP thuần Rust (`superos-boot.efi`):** Khởi động đồ họa trực tiếp trên UEFI x86_64 và kiến trúc `aarch64`.
- **Tương thích Nhân NT & Bảo vệ Zero-Ban (`RFC-025`):** Kiến trúc `ntoskrnl`, `nt-hal`, `nt-sys-loader`, `ntfs`, `win32k` thuần Rust kết hợp Driver Signature Enforcement (`DSE`), đo đạc phần cứng **TPM 2.0** trung thực và nguyên tắc **Zero-Ban / Zero-Spoof / Zero-Bypass** bảo vệ tuyệt đối tài khoản người chơi game.

#### Lưu trữ `SuperFS` & Cơ chế `AI Shadow Branch`
- **`SuperFS` Copy-on-Write:** Hệ thống tệp hợp nhất siêu tập metadata giữa Windows NT (ACL/SID/ADS) và macOS/POSIX (xattr/clone), hỗ trợ Multi-View (`C:\Users\<u>` ánh xạ đồng bộ `/Users/<u>`) cùng dịch vụ cấu hình hợp nhất (`Registry` + `.plist`).
- **`AI Shadow Branch`:** Mọi tác vụ chỉnh sửa hệ thống do AI đề xuất chạy thử trong nhánh Copy-on-Write 0-copy cô lập; người dùng xem trước **Diff**, xác nhận qua **`superos-authd`** để gộp, hoặc **Rollback sạch 100% dưới 1 giây**.

#### Tầng AI-Native Toàn Hệ thống
- **Schema-First Dual Interface:** Một định nghĩa duy nhất trong `superos-schema` sinh đồng bộ **46 namespaces / 411 MCP tools / 111 resources**, giao diện WebAssembly **WIT** và bảng opcode nhị phân **`SuperRing`**.
- **4-Tier Guard (`T0`–`T3`) & Taint Tracking:** Gắn nhãn `TAINT:UNTRUSTED` với dữ liệu ngoài để chống Prompt Injection; tách biệt rõ thao tác đọc (`T0`) đến hành động hệ thống nhạy cảm bắt buộc người thật duyệt (`T3`).
- **SuperBoss v2.0 (Trung tâm Điều phối Đa AI):** Kết nối đồng thời Cloud API thuần Rust TLS 1.3 (**Claude, Grok, Muse, Gemini, OpenAI, OpenRouter, DeepSeek**), cầu nối Local (**Antigravity Bridge, Ollama, GGUF Forge, LM Studio, Offline Engine 0ms**) và **Universal Custom Channel**. Cho phép phong nóng bất kỳ AI nào làm **`AI Boss`** với 3 cơ chế phối hợp: **Delegate (DAG)**, **Swarm (Song song)** và **Council (Phản biện)**, bảo vệ bằng **`ChaCha20-Poly1305` Vault** và bộ lọc PII/Secret bắt buộc.
- **AI Tự Thích Nghi (`superos-adapt` & `SuperGMS`):** Tự động chẩn đoán và thích nghi ứng dụng Android (kèm tầng **`SuperGMS`** clean-room thuần Rust 2 mức, hỗ trợ `.apk`/`.xapk`/`.apkm`/`.aab`), Linux (`ELF`/`.AppImage`/`.deb`/`.rpm`/`.flatpak`), macOS và Windows thiếu runtime.

#### Giao diện "Siêu Cấp Hybrid Solid Matte" (`superos-ui`)
- Ngôn ngữ thiết kế **100% đục mịn (`alpha == 255`, không trong suốt rối mắt, không viền neon)**, độ tương phản cao, đồng bộ Dark/Light.
- Kết hợp ưu điểm của **macOS Top Menu Bar**, **Windows 11 Fluent Solid Windows & Snap Layouts**, và **Floating Rounded Dock** tối giản.
- Hỗ trợ hiển thị sắc nét **134 ký tự tiếng Việt** ở tầng `no_std` (`superos-text`) kèm bộ gõ **IME Telex/VNI** tích hợp sẵn toàn hệ điều hành.

---

### 5. Hệ sinh thái Ứng dụng Bản địa Thuần Rust

| Nhóm ứng dụng | Các ứng dụng tiêu biểu trong SupeROs |
| :--- | :--- |
| **Trình duyệt Web** | **SuperBrowser** chạy trên nhân **Superium** — bộ nhân trình duyệt chuẩn Chromium viết mới **14 crate thuần Rust** (`superium-blink`, `superium-style`, `superium-layout`, `superium-v8`, `superium-v8-jit`, `superium-wasm`, `superium-viz`, `superium-net`, `superium-mojo`, `superium-media`, `superium-ext`, `superium-devtools-cdp`...) hỗ trợ Site Isolation, Chrome MV3 và AI WebMCP 2.0. |
| **Hệ thống & Quản trị** | **SuperFiles** (3 cột Dual-Pane), **SuperTerminal**, **Task Manager Pro**, **SuperBackup** (Time-Machine CoW Snapshots), **SuperApps** (định dạng `.sapp` ký `Ed25519` + SDK), **SuperInstaller**. |
| **Văn phòng & Năng suất** | **SuperOffice** (tích hợp **Siêu Cấp Office A.i** chuẩn Nghị định 30/2020/NĐ-CP: Word, Excel, PDF & OCR), **SuperNote & SuperCode**, **SuperCalc**, **SuperCalendar** (tích hợp Âm lịch Việt Nam), **SuperPhone**. |
| **Sáng tạo & Đa phương tiện** | **SuperVideo Studio** (NLE đa track), **SuperAudio Studio** & **SuperVST** (DAW đa track + DSP), **SuperCAD Studio** (vẽ kỹ thuật 2D + dựng khối 3D tham số CSG), **SuperPhotos Pro** (chỉnh sửa ảnh không phá hủy), **SuperMusic** (nghe nhạc lossless + EQ 10 băng). |
| **AI & Giao tiếp** | **SuperBoss v2.0** (điều phối đa AI), **SuperCopilot** (`Ctrl+Space`, offline-first), **SuperVoice** (điều khiển giọng nói xuyên ứng dụng), **SuperWorkflow** (tự động hóa liên ứng dụng), **SuperChat** (trung tâm chat đa nền tảng có AI). |

---

### 6. Minh bạch Giới hạn Kỹ thuật

SupeROs công bố rõ các ranh giới kỹ thuật nhằm đảm bảo an toàn hệ thống và bảo vệ người dùng:
- **Không bypass / không spoof:** Tuyệt đối không tích hợp bất kỳ cơ chế giả mạo chữ ký hệ điều hành, giả mạo TPM/PCR hay vượt mặt Anti-Cheat; các Anti-Cheat đòi chữ ký `ntoskrnl.exe` độc quyền của Microsoft được chặn an toàn khi online để tránh rủi ro khóa tài khoản/HWID.
- **Không giả lập DRM phần cứng độc quyền:** Các luồng DRM phần cứng đòi khóa TEE chứng thực độc quyền (Widevine L1, FairPlay phần cứng, PlayReady SL3000) nằm ngoài phạm vi tương thích cục bộ.
- **Tương thích cùng ISA:** Thực thi trực tiếp không giả lập CPU yêu cầu nhị phân ứng dụng khớp tập lệnh CPU vật lý (`x86_64` trên PC Intel/AMD; `ARM64` trên thiết bị ARM64).

---
---

## 🇬🇧 English — Introducing SupeROs (Siêu Cấp OS)

### 1. Vision & Core Philosophy

**SupeROs** *(also known as **Siêu Cấp OS**)* is a next-generation operating system built from scratch using a **Clean-Room 100% Pure-Rust architecture** (**zero legacy C/C++ in the OS kernel & core userland, zero external crates.io dependencies in core crates**), uniting three foundational pillars:

1. **Dual Native ABI Compatibility:** Engineered to execute **Windows (`PE32`/`PE32+`, `.exe`, `.msi`)** and **macOS (`Mach-O`/`Universal2`, `.app`, `.dmg`)** binaries directly on matching CPU architectures (`x86_64` primary, `ARM64`-ready HAL) — **without recompiling target apps, without VM overhead for native processes, and without CPU emulation** for same-ISA binaries.
2. **AI-Native Operating System from the Ground Up:** Every OS subsystem and built-in app exposes a single compile-time schema that automatically generates a system-wide **Model Context Protocol (MCP)** bus and **Code Mode (DSL + WebAssembly WIT)**, secured by a **4-Tier Live Security Guard (`T0–T3`)**, taint tracking, human consent (`superos-authd`), and Copy-on-Write **AI Shadow Branches**.
3. **Self-Adapting Application Runtime ("Adapt Once — Run Everything After"):** Powered by **`superos-adapt`**, unfamiliar packages from **Android** (`.apk`/`.xapk`/`.apkm`/`.aab` with clean-room **`SuperGMS`**), **Linux** (`ELF`/`.AppImage`/`.deb`/`.rpm`/`.flatpak`), **macOS**, or **Windows** missing runtimes are diagnosed in an isolated Shadow Branch, provisioned with `Ed25519`-signed userspace runtimes, and cached globally so every subsequent app launches seamlessly.

---

### 2. Engineering Scale at a Glance

| Metric | Current Internal Baseline |
| :--- | :--- |
| **Core Language** | **100% Pure Rust** (`0` core C/C++ files · `0` external crates.io dependencies in OS core) |
| **Modular Workspace** | **80 Rust Crates** (78 workspace crates + 2 bare-metal crates: `superos-boot` UEFI GOP & `superos-kernel-bare`) |
| **Core Codebase** | **566 `.rs` files** · **~371,000 lines of Rust** |
| **Memory Safety Discipline** | Strict `#![forbid(unsafe_code)]` across safe crate roots; tightly isolated, `// SAFETY:`-audited bare-metal & FFI boundaries |
| **AI-Native Control Plane** | **46 MCP Namespaces** · **411 MCP Tools** · **111 MCP Resources** · **5 System Prompts** (auto-generated, zero drift) |
| **Verification & Specs** | **66 Conformance Suites** (`superos-conformance`) · **33 Architecture & RFC Documents** |

---

### 3. Architectural Highlights

- **Modular Hybrid Kernel & Bare-Metal UEFI (`superos-kernel`, `superos-boot`, `superos-hal`):** Minimal Rust kernel with vendor-aware scheduling (Intel Hybrid P/E-Core, AMD Zen/X3D CCD affinity, ARM64 TSO support), capability-based object model, `SuperRing` zero-copy IPC, IOMMU-isolated userspace drivers, and UEFI GOP graphical boot.
- **Native Windows NT & Zero-Ban Gaming Architecture:** Clean-room `ntoskrnl`, `nt-hal`, `nt-sys-loader`, `ntfs`, and `win32k` crates with strict Driver Signature Enforcement (`DSE`), authentic **TPM 2.0** measured boot reporting, `Locked Game Sandbox`, and a strict **Zero-Ban / Zero-Spoof / Zero-Bypass** policy.
- **`SuperFS` & `AI Shadow Branch`:** Copy-on-Write superset filesystem bridging Windows NT (ACL/SID/ADS) and macOS/POSIX (xattr/clone) semantics with unified multi-view paths (`C:\Users\<u>` ↔ `/Users/<u>`) and zero-copy CoW shadow branches enabling diff preview and **< 1s instant rollback**.
- **SuperBoss v2.0 Multi-AI Orchestrator:** Connects Cloud APIs over pure-Rust TLS 1.3 (**Claude, Grok, Muse, Gemini, OpenAI, OpenRouter, DeepSeek**), Local Bridges/Engines (**Antigravity Bridge, Ollama, GGUF Forge, LM Studio, 0ms Offline Engine**), and **Universal Custom Channels**. Supports hot-swappable **`Set AI Boss`** with **Delegate (DAG)**, **Swarm (Parallel)**, and **Council (Debate)** orchestration secured by a **`ChaCha20-Poly1305` Vault** and mandatory PII redaction.
- **Hybrid Solid Matte Design System (`superos-ui`):** High-contrast, 100% opaque (`alpha == 255`, zero neon) desktop combining a macOS-inspired Top Menu Bar, Windows 11-style Fluent Solid windows & Snap Layouts, a centered Floating Rounded Dock, and native Vietnamese typography & Telex/VNI IME.

---

### 4. Native Pure-Rust Application Suite

- **SuperBrowser (`Superium` Engine):** A 14-crate clean-room, Chromium-class browser engine written in pure Rust (`superium-blink`, `superium-style`, `superium-layout`, `superium-v8`, `superium-v8-jit`, `superium-wasm`, `superium-viz`, `superium-net`, `superium-mojo`, `superium-media`, `superium-ext`, `superium-devtools-cdp`, `superium-content`, `superium-base`) supporting multi-process Site Isolation, Chrome MV3 extensions, and AI WebMCP 2.0.
- **System & Admin:** `SuperFiles` (3-column Dual-Pane), `SuperTerminal`, `Task Manager Pro`, `SuperBackup` (Time-Machine CoW), `SuperApps` (`.sapp` Ed25519 SDK), `SuperInstaller`.
- **Productivity & AI:** `SuperOffice` (with *Siêu Cấp Office A.i* integration), `SuperNote & SuperCode`, `SuperCalc`, `SuperCalendar`, `SuperCopilot` (`Ctrl+Space`, offline-first), `SuperVoice`, `SuperWorkflow`, `SuperChat`, `SuperPhone`.
- **Creative Studios:** `SuperVideo Studio` (multi-track NLE), `SuperAudio Studio` + `SuperVST` (multi-track DAW & DSP), `SuperCAD Studio` (2D drafting + 3D parametric CSG), `SuperPhotos Pro` (non-destructive image editor), `SuperMusic` (lossless player + 10-band EQ).

---

### 5. Roadmap & Release Policy

- **Current Repository Scope:** Official project overview and architecture showcase only (**source code is kept private / unpublished for now**).
- **Upcoming Milestones:** Public technical demos, bare-metal UEFI ISO builds, `.sapp` developer SDK documentation, and release notes will be announced here when ready.

---

<div align="center">

**SupeROs (Siêu Cấp OS)** — Crafted in Pure Rust 🦀  
*Repository maintained by [@hocsinhchuyentoank14-lang](https://github.com/hocsinhchuyentoank14-lang)*

</div>