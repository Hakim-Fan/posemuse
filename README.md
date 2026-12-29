# 🎭 PoseMuse (姿颜社) - Official Support & Documentation Center

<p align="center">
  <strong>An Offline-First AI Character Reference Library & 3-in-1 Synthesis Studio for Mobile Creators</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20Android-7E22CE?logo=apple&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Data%20Privacy-Zero%20Telemetry-blue" alt="Privacy">
  <img src="https://img.shields.io/badge/Local%20Library-5%2C176%20Assets-DB2777" alt="Library">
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

### 🖼️ 5,176 Curated Offline Reference Library
- **Three Curated Libraries**: **1,498** synthetic AI-generated portrait & hairstyle references (non-existent virtual personas), **2,643** outfit sets (realistic seasonal fashion, formal party wear, anime styles, and Chinese historical costumes), and **1,035** pose images (384 groups).
- **Multi-Angle & Depth Support**: Seamlessly switch between up to 5 pose angles, 3D mannequin vs. Depth Map views, and multi-view outfit angles right from the gallery or studio.
- **Instant Masonry Discovery**: Full-bleed dark-mode waterfall cards with one-tap slot picking, favorites, and fast local keyword filtering.

### 🎨 3-in-1 AI Synthesis Studio (BYOK)
- **Three-Slot Composition**: Combine Portrait + Costume + Pose plus optional custom extra references (backgrounds or accessories) from your album, camera, or HTTPS links.
- **12 Style Presets & Prompt Control**: Auto-assembled structured prompts with 12 style presets, full-screen manual prompt editing, and optional 3-in-1 stitched collage sheet attachment.
- **Direct Multi-Provider Connection**: Bring your own API keys to connect directly over HTTPS to **Google Gemini**, **OpenAI GPT Image**, **Alibaba Cloud Qwen**, **Volcengine Doubao**, or compatible custom endpoints—no intermediate proxy servers.

### 🌳 Visual Version Lineage Tree
- **Branch & Iterate**: Spawn new variations from any generated work (changing pose, outfit, or style) while keeping parent-child diff tags automatically recorded.
- **Interactive Tree & Comparison**: Inspect the full evolution graph, switch sibling nodes, and verify differences with slider or side-by-side comparison views.

### 🔒 Zero Telemetry, On-Device Content Safety & Private Workspace
- **Strictly Private Local Workspace**: No user accounts, public gallery, or user-to-user feed. All generated artworks remain strictly inside your local device sandbox (and optional private encrypted iCloud backup) and can never be viewed by other users.
- **On-Device Content Filtering & Real-Person Safeguards**: Custom prompts, refinement notes, and user-uploaded photos undergo on-device text/image safety screening before generation. Uploaded photos containing a detected face require explicit portrait consent confirmation (confirming adult subject & permission), while upstream AI providers' default safety guardrails remain fully enabled.
- **In-App Reporting & Instant Action**: Any generated work or built-in template can be reported in-app with immediate local deletion or hiding and a confirmation ticket ID.
- **Hardware-Backed Key Storage**: API keys are stored locally using platform secure storage (iOS Keychain / Android EncryptedSharedPreferences & KeyStore).

### 💎 In-App Purchases (One-Time Non-Consumable Unlocks)
- **Free Tier**: Includes 2,169 foundational portrait, outfit (including all 57 Chinese historical outfits), and pose references plus full BYOK studio and version tree features.
- **Custom Photo Upload** (`pose_muse_custom_upload`): Unlocks custom reference imports from photo library, camera, or HTTPS URLs.
- **Curated Style Pack** (`pose_muse_pack_low`): Unlocks 1,546 expanded fashion & pose references and includes Custom Photo Upload.
- **Advanced Artistic Pack** (`pose_muse_pack_medium`): Unlocks all 1,461 advanced glamour fashion, formal wear, and artistic figure pose references and includes all lower tiers. Exact regional pricing is displayed live via the App Store.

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
<summary><strong>Q3: How does PoseMuse ensure content safety and protect real individuals?</strong></summary>
<p>All built-in templates are curated offline assets free of sexually explicit or intimate contact content, and all built-in portraits are synthetic AI-generated virtual personas. Before generation, custom prompts, refinement notes, and user-uploaded photos are screened on-device; uploaded photos with detected faces require explicit portrait consent confirmation, while third-party AI providers' default safety filters remain enabled. Creations are strictly private on-device and cannot be viewed by other users, and any image or template can be reported and immediately hidden/deleted.</p>
</details>

---

## 📄 Privacy Policy

- Read the full bilingual Privacy Policy: <a href="posemuse_privacy_policy.html" target="_blank" rel="noopener noreferrer">Privacy Policy (English / 简体中文)</a>

---

<p align="center">
  Crafted by the <strong>PoseMuse Team</strong> • Thank you for your support and feedback
</p>
