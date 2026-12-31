# PRODUCT.md

## What this is

A Hebrew library of 71 activity "methods" (מתודות)—bare game mechanics that any educational topic can be dressed onto—used by teenage volunteer counselors building activities for adults with mild-to-moderate intellectual disability at a social club.

## Who it is for and where

Teenage counselors (15-18) at Akim Kfar Saba, browsing mostly on phones, comfortable with quick filters and Hebrew text, preparing activities for their weekly sessions.

## The job

Find a method that fits the session's energy level and goal, understand its mechanics, optionally break it down with AI, and save a shortlist to WhatsApp.

## The constraint

- All 71 methods and their data stay.
- The AI breakdown feature (Gemini API via `/.netlify/functions/breakdown`) stays unchanged.
- The camp songs audio player stays.
- The circle questions bank stays.
- The logo stays.
- Hebrew RTL is mandatory.
- Must remain a static site (no build step) unless a strong reason requires one.

## The competition for the first five seconds

A counselor's phone showing WhatsApp groups, TikTok notifications, and homework tabs. The site must feel fun and immediately useful, not like homework itself.

## Not this

- A corporate SaaS dashboard (too sterile, wrong audience).
- A children's game (users are teens, not kids).
- An AI demo with purple gradients and glowing cards (the current state—machine-made).
