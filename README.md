# ChatGPT Memory Highlights

**Live Prototype:** https://tiny-valkyrie-7d0a57.netlify.app/

## What It Is
Memory Highlights is the memory layer ChatGPT never had. For professionals who rely on ChatGPT daily for career, financial, and personal advice, it automatically saves your best insights and resurfaces them the moment you need them again — so you never have to start from scratch.

## The Problem
ChatGPT holds years of valuable thinking for its 800M+ users. But every insight, framework, and decision disappears into an undifferentiated list the moment a conversation ends. Users rebuild the same frameworks from scratch, re-ask the same questions, and lose work they spent real effort producing.

## How It Works
- **Detection Agent** — evaluates every assistant response and flags the ones worth saving (confidence ≥ 0.75) with a sparkle bookmark
- **Retrieval Agent** — runs on every new prompt and surfaces a relevant past Highlight before the assistant replies
- **Highlights Feed** — searchable library on the home screen and sidebar, organized by category: Work, Career, Finance, Personal, Health
- **Annotation layer** — add personal notes to any Highlight and navigate back to the original conversation

## Built With
- React (via CDN) + Tailwind CSS
- Anthropic API (claude-sonnet-4-20250514) for Detection and Retrieval Agents
- Deployed on Netlify

## Course
UCLA Anderson MGMT 275 — Product Management in Tech Companies: Delivery
Spring 2026
