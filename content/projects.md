---
title: "Projects"
description: "Things I've built and shipped: developer tools, robotics, web apps and AI."
date: 2026-12-04
hideMeta: true
ShowBreadCrumbs: false
---

Things I've built, newest and strongest first. Everything has a link: code, a live demo, or both.

---

## Solasaw: SAT prep for Indian students aiming at 1600 *(building now)*
**Next.js 16 · React 19 · Supabase · Claude API** · [Live](https://solasaw.vercel.app)

Self-paced digital SAT prep with lessons for every skill, adaptive practice, and an error log that tells you what to drill next, all planned around Indian board exams. It starts with a free full-length diagnostic. The question bank is screened by an AI pipeline: Claude re-solves every imported question without the answer key, and only questions that pass reach students. I scored 1500 (790 Math) myself, so I'm building the prep I wanted.

---

## Finarc Labs: ERP for GENETCO + Clearlane
**TypeScript · Prisma · Railway · MCP** · [clearlane.eu](https://www.clearlane.eu)

This was engineering work at Finarc Labs on two products:
- **GENETCO ERP:** a production ERP for a client in Oman. I built the CRM pipeline, quotations (money stored as integer baisa) and an **MCP server with OAuth**, so the client's staff can operate the ERP through an LLM.
- **[Clearlane](https://www.clearlane.eu):** EUDR compliance SaaS for EU importers. It turns messy supplier geodata into an EU deforestation-regulation filing that holds up, auto-repairing plot boundaries and flagging spec violations.

---

## lyricvid: Spotify lyric videos from one command
**Python · Chrome DevTools Protocol · rrweb · ffmpeg** · [GitHub](https://github.com/abbas-rz/lyricvid) · [write-up](/posts/2026-12-04-lyricvid/)

![lyricvid demo](https://raw.githubusercontent.com/abbas-rz/lyricvid/main/assets/demo.gif)

Type a song name and get a 1080p lyric video with audio, in the style of the Spicy Lyrics Spotify extension. It doesn't screen-record. It injects a fake clock into Spotify, records the page's **DOM** with rrweb while stepping through the song faster than real time, then replays that recording in parallel headless Chrome tabs straight into ffmpeg (NVENC). Every frame is deterministic, so the output is frame-perfect.

---

## Safe, Not Sorry: autonomous AI pentesting
**JavaScript · LLM agents** · [GitHub](https://github.com/abbas-rz/safe-not-sorry) · [Live site](https://safe-not-sorry.vercel.app)

You point an AI agent at your own app. It does the Recon → Attack → Prove loop a human red-teamer would, landing real SQL-injection and XSS exploits and recording the evidence for each finding. The runner stays on your machine, so it can reach `localhost` and internal apps that a cloud scanner can't.

---

## raaz: end-to-end encrypted space for couples
**TypeScript · React · Cloudflare Workers + Durable Objects · PWA** · [GitHub](https://github.com/abbas-rz/raaz)

Chat, view-once snaps and "where are you?" pings, end-to-end encrypted, with no accounts. You pair with a 6-digit code and an emoji safety check.

---

## Stutra: attendance system used by a real school
**TypeScript · React · Firebase** · [Live](https://stutra.vercel.app) · [GitHub](https://github.com/abbas-rz/Stutra) · [write-up](/posts/2025-07-21-revamping-student-tracking-for-modern-schools/)

I designed, built and deployed it at my school: **22 faculty, 272 students across 10 sections, 26,000+ attendance records** over 8 months. It tracks attendance and activity in real time, with washroom timers, private notes and CSV reports.

---

## IHFC robot toolkit: 🥉 3rd in India, ITU AI for Good 2025
**Python · Pygame · ESP32** · [GitHub](https://github.com/abbas-rz/codelotus)

I led the software and autonomy stack for our team's robot (odometry + PID path following, dynamic path planning) at the ITU IHFC AI for Good national finals, where the team placed third in India. It includes an arena path designer, a pure-pursuit path follower, a live telemetry dashboard and a full physics simulator, so we could test without hardware. I'm Chief AI & Software Engineer at Valley Boys Robotics.

---

## More

- **[AI Career Pathway](https://a-icareer-pathway.vercel.app)**: generates a personalised career pathway with AI.
- **[Spicetify Spotify Downloader](https://github.com/abbas-rz/Spicetify-Spotify-Downloader)** (⭐ 25): turns on Spotify's playlist download button with a Spicetify extension.
- **[SAT Duel Bot](https://github.com/abbas-rz/SAT-Duel-Bot)**: a Discord bot for real-time SAT question duels using official College Board questions, with a live leaderboard.
- **[ImitationReplay](https://github.com/abbas-rz/ImitationReplay)**: records human demonstrations in Gym/Gymnasium and exports research-ready trajectory datasets for imitation learning.
- **[Chemistry Practicals Guide](https://chemistry-practicals-guide.vercel.app)**: a last-minute practical exam guide built for ADHD brains.
- **[MC Server Properties Manager](https://github.com/abbas-rz/MCServerPropertiesManager)**: a GUI for managing Minecraft servers.
- **[Weeknd-GPT](https://github.com/abbas-rz/Weeknd-GPT)**: a language model trained to write lyrics in the style of The Weeknd.

All my code is on [GitHub](https://github.com/abbas-rz).
