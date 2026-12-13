# 🎭 PoseMuse (姿颜社) - Official Support & Documentation Center

<p align="center">
  <strong>An Offline-First AI Character Reference Library & 3-in-1 Synthesis Studio for Mobile Creators</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20Android-7E22CE?logo=apple&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Data%20Privacy-Zero%20Telemetry-blue" alt="Privacy">
  <img src="https://img.shields.io/badge/Local%20Library-6%2C162%2B%20Assets-DB2777" alt="Library">
  <img src="https://img.shields.io/badge/AI-BYOK%20Multi--Provider-orange" alt="AI BYOK">
</p>

<p align="center">
  <a href="README.zh.md">简体中文</a> •
  <a href="README.md">English</a> •
  <a href="posemuse_privacy_policy.html" target="_blank" rel="noopener noreferrer">Privacy Policy</a>
</p>

---

## 📌 Repository Notice

This repository serves as the official **Support Center, Issue Tracker, and Documentation Hub** for **PoseMuse (姿颜社)** (**application source code is not hosted here**).

If you encounter bugs, unexpected crashes, or have feature suggestions, please feel free to open a [GitHub Issue](https://github.com/Hakim-Fan/posemuse/issues).

---

## 📖 About PoseMuse

Creators, illustrators, and AI character designers often need an immediate, cohesive visual reference before generating character artwork—combining **facial/hairstyle identity, outfit silhouette, and multi-angle body pose** without juggling scattered folders or cloud accounts.

**PoseMuse (姿颜社)** is an offline-first mobile character reference library and 3-in-1 AI synthesis studio built with **Zero Telemetry** and **Bring-Your-Own-Key (BYOK)** privacy principles. Browse thousands of curated local references anytime, mix three visual slots in seconds, and iterate cleanly with visual version trees.

---

## ✨ Key Highlights

### 🖼️ 6,162+ Offline Character Reference Library
- **Three Curated Libraries**: **1,499** portrait & hairstyle references, **3,224** outfit sets (realistic fashion, anime, CharaDB, and Shisei Chinese historical costumes), and **1,439** pose items/groups.
- **Multi-Angle & Depth Support**: Seamlessly switch between up to 5 pose angles, 3D mannequin vs. Depth Map views, and multi-view outfit angles right from the gallery or studio.
- **Instant Masonry Discovery**: Full-bleed dark-mode waterfall cards with one-tap slot picking, favorites, and fast local keyword filtering.

### 🎨 3-in-1 AI Synthesis Studio (BYOK)
- **Three-Slot Composition**: Combine Portrait + Costume + Pose plus optional custom extra references (backgrounds or accessories) from your album, camera, or HTTPS links.
- **12 Style Presets & Prompt Control**: Auto-assembled structured prompts with 12 style presets, full-screen manual prompt editing, and optional 3-in-1 stitched collage sheet attachment.
- **Direct Multi-Provider Connection**: Bring your own API keys to connect directly over HTTPS to **Google Gemini**, **OpenAI GPT Image**, **Alibaba Cloud Qwen**, **Volcengine Doubao**, or compatible custom endpoints—no intermediate proxy servers.

### 🌳 Visual Version Lineage Tree
- **Branch & Iterate**: Spawn new variations from any generated work (changing pose, outfit, or style) while keeping parent-child diff tags automatically recorded.
- **Interactive Tree & Comparison**: Inspect the full evolution graph, switch sibling nodes, and verify differences with slider or side-by-side comparison views.

### 🔒 Zero Telemetry & Content Safeguards
- **Hardware-Backed Key Storage**: API keys are stored locally using platform secure storage (iOS Keychain / Android EncryptedSharedPreferences & KeyStore); preferences, favorites, and generation history stay strictly on your device.
- **SFW Safe Mode & 18+ Privacy Blur**: Safe Mode (SFW) is enabled by default to hide sensitive categories, backed by an explicit 18+ age-gate notice and frosted-glass privacy blur overlays (`PrivacyBlurOverlay`) with long-press quick preview.

### 🌙 Smoked Glass UI & Bilingual Experience
- **Dark-First Smoked Glass Aesthetic**: Velvet black surfaces (`#07070A`) layered with smoked glass cards and restrained aurora violet-rose accents.
- **Bilingual Interface**: Native Simplified Chinese (简体中文) and English switching inside System Settings.

---

## 📥 Download & Installation

- **iOS / Android**: Search for **`PoseMuse`** / **`姿颜社`** on supported release channels.

---

## 💡 Feedback & Support Guidelines

We welcome feedback to help improve PoseMuse:

### 1. Bug Reports
Please open a [GitHub Issue](https://github.com/Hakim-Fan/posemuse/issues) with:
- Device model and OS version (e.g., iPhone 15 Pro, iOS 18.2 / Android 15)
- App version and the AI provider/model used (if generation-related)
- Clear reproduction steps and screenshots (**never include private API keys or sensitive personal photos**)

### 2. Feature Requests
If you want new style presets, provider protocol options, or workflow improvements, open an issue describing your creative workflow.

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><strong>Q1: Are my API keys, reference photos, or generated artworks uploaded to your servers?</strong></summary>
<p><strong>No.</strong> PoseMuse has no developer-operated backend or telemetry SDK. Your API keys are encrypted locally on your device, and reference library data/generated images are stored strictly in your local app sandbox.</p>
</details>

<details>
<summary><strong>Q2: How does AI image generation work?</strong></summary>
<p>PoseMuse uses a Bring-Your-Own-Key (BYOK) architecture. When you trigger generation, your device sends your selected reference images, prompt, and generation parameters directly over HTTPS to the third-party AI provider you configured (e.g., Google Gemini, OpenAI, Qwen, or Doubao).</p>
</details>

<details>
<summary><strong>Q3: How do Safe Mode (SFW) and 18+ Privacy Blur work?</strong></summary>
<p>Safe Mode (SFW) is enabled by default to hide 18+ pose and costume categories. After confirming the 18+ age-gate disclaimer in System Settings, restricted cards still default to a frosted privacy blur overlay (press and hold to peek), or you can toggle direct display in System Settings.</p>
</details>

<details>
<summary><strong>Q4: What are the data sources and license terms of the built-in references?</strong></summary>
<p>Built-in portrait, pose, and realistic/anime costume assets originate from public shares by ギア (<code>@giaaibusi</code>, portraits under CC0 1.0), 440 anime outfits from たき AI (<code>@taki_auto</code>) CharaDB (no real-person/minor use or redistribution), and 57 historical Chinese outfits from wquguru / Shisei (CC0). Commercial reselling or redistribution of raw bundled assets is strictly prohibited.</p>
</details>

---

## 📄 Privacy Policy

- Read the full bilingual Privacy Policy: <a href="posemuse_privacy_policy.html" target="_blank" rel="noopener noreferrer">Privacy Policy (English / 简体中文)</a>

---

<p align="center">
  Crafted by the <strong>PoseMuse Team</strong> • Thank you for your support and feedback
</p>
