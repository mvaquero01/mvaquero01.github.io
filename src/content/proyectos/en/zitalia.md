---
titulo: "Zitalia: AI appointment assistant on WhatsApp"
resumen: "WhatsApp bot for dental and aesthetic clinics that confirms, cancels, reschedules and books appointments in natural language, connected to the clinic's calendar. A start-up project with a partner."
fecha: "2026 · in progress"
portada: /img/proyectos/zitalia-asistente/portada.jpg
tecnologias: [n8n, Claude API, WhatsApp Cloud API, Google Calendar, Docker, Hetzner]
rol: "Co-founder and development"
enlaces:
  web: "https://zitalia.es"
destacado: true
orden: 1
---

## Goal

In small clinics, patients call after closing time or cancel at the last minute, and that empty slot is lost money. Reception spends a lot of time confirming and moving appointments by hand. The goal is for patients to manage their appointments over WhatsApp at any time, without going through reception.

## Process

- Founded together with my partner as an automation agency for clinics.
- The bot runs on **n8n**: it receives WhatsApp messages (Meta's official API), uses the **Claude API** to understand what the patient wants and replies in natural language.
- It is connected to **Google Calendar**: it offers free slots, holds them for a few minutes while the patient chooses and checks the calendar again before confirming.
- Anything it cannot handle, urgent cases or unclear messages go to reception, and it never gives medical advice.
- It runs on a dedicated server (Hetzner, Docker and Caddy with HTTPS), with external monitoring and alerts if anything fails.

## Result

- Confirms, cancels, reschedules and books appointments on WhatsApp.
- Sends the clinic a daily email summary and an instant alert when a slot becomes free.
- Keeps a waiting list per service to fill cancelled slots.
- Never replies twice to the same message, can be paused with a switch, logs everything and handles patients' data requests (GDPR).
