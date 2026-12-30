<a href="https://planiar.teamunit.dev"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/planiar.webp" width="100%" alt="Planiar's landing page above the app, with a PDF lecture and a whiteboard side by side."></a>

# Planiar

A desktop study app for university students, for Windows, macOS and Linux. Slides, a whiteboard, code and deadlines share one window, and an AI assistant reads each student's own course material.

**[Download the latest version](https://github.com/LukiPigna/planiar-releases/releases/latest)** · [planiar.teamunit.dev](https://planiar.teamunit.dev) · [Try the phone companion in demo mode](https://planiar.teamunit.dev/app?demo)

> This repository holds the installers and the auto-update files. The source code is private, and the app is in Spanish.

## What it does

- **One folder per subject**, with its files, exams, tasks and chat.
- **A whiteboard that understands formulas and circuits**, with export to LaTeX and Word.
- **Octave, Python and C** inside the app.
- **An assistant tied to the course.** It answers from the student's PDFs and notes, and builds summaries, practice exams and a study plan.
- **Any AI.** The paid plans include it. On any plan, students can bring their own key or account.

## How it is built

- A native app in Rust and Tauri, with about 10,000 lines of Rust in a multi-crate workspace.
- AI use is metered by a server-side proxy that checks the plan and consumes quota atomically.
- Subscriptions run on Mercado Pago, with a webhook verified by signature.
- End-to-end tests run headless against a mocked Tauri bridge.
- More than 70 public releases, with signed installers and auto-update.

**Stack:** Rust, Tauri v2, JavaScript, Next.js 16, Supabase, Mercado Pago and Playwright.

## En español

Planiar es la app de la cursada, para Windows, Mac y Linux. Bajá la última versión desde [Releases](https://github.com/LukiPigna/planiar-releases/releases/latest) o empezá en [planiar.teamunit.dev](https://planiar.teamunit.dev).

Made by [Lucas Pignataro](https://github.com/LukiPigna).
