# SafeHer – Women's Smart Safety Network
### SRCAS Hackathon 3.0 | Team HerWay

> **How to use this doc:** Each teammate should paste this whole file into their own Claude chat at the start, then ask Claude to help with just their assigned part. This keeps everyone's Claude in sync on the idea, tech choices, and interfaces — even though you're working in separate chats.

---

## 1. Team
- **Team Name:** HerWay
- **Institute:** KPR Institute of Engineering and Technology
- **Gopika V M (24CS071)** – Team Lead → App/Frontend + Integration
- **T. Jayavanthanaa** → Backend & Alerts
- **S. Evangeline Olivia** → AI/Risk Model + Data + Pitch

## 2. Problem Statement
Women across India frequently feel unsafe while traveling alone, particularly at night or in poorly monitored areas. Existing safety apps are largely reactive. SafeHer combines instant emergency response with predictive risk awareness.

## 3. SDGs
SDG 5 (Gender Equality) · SDG 11 (Sustainable Cities) · SDG 16 (Peace, Justice & Strong Institutions)

## 4. Solution Summary
SafeHer lets women trigger an SOS by button or voice command, instantly sharing live GPS location with emergency contacts. An AI-based risk layer analyzes incident patterns, time of day, and location data to generate a live safety heatmap — helping users avoid high-risk areas and giving authorities anonymized hotspot data to improve infrastructure.

## 5. Tech Stack
| Layer | Tool |
|---|---|
| App | React Native |
| Backend | Firebase / Azure Functions |
| Voice trigger | Azure Speech-to-Text |
| Alerts | Twilio / WhatsApp Cloud API |
| Maps/Heatmap | Google Maps / Mapbox |
| Risk model | Rule-based scoring (mock dataset) |

## 6. Solution Flow
```
User triggers SOS (button/voice)
   → App captures GPS location
   → Backend sends SMS/WhatsApp alert + live location to emergency contacts
   → Risk model checks area against heatmap data
   → Safer route/warning shown to user
```

## 7. Work Split & Deliverables

**Gopika (App/Frontend + Integration)**
- React Native project setup + navigation
- Login/signup + emergency contacts screen
- SOS button UI + confirmation state
- Live location map screen
- Wire up backend + AI teammates' APIs into the UI
- Final integration + demo rehearsal

**Jayavanthanaa (Backend & Alerts)**
- Firebase project (Auth, Firestore)
- SOS-trigger API → capture GPS coordinates
- Twilio/WhatsApp integration for SMS alerts + live location link
- Azure Speech-to-Text integration for voice trigger
- Real-time location updates to Firestore

**Evangeline (AI/Risk Model + Data + Pitch)**
- Mock incident dataset (~100–200 points: lat/long, time, category)
- Risk-scoring logic (weighted by location + time of day)
- Google Maps/Mapbox heatmap integration
- Pitch deck content (feasibility, impact slides)
- Backup demo video

## 8. Shared Interface Contract (agree before splitting off!)
So the three of you can build independently without blocking each other, agree on this early:

**SOS trigger payload (Gopika ↔ Jayavanthanaa):**
```json
{
  "user_id": "string",
  "latitude": "number",
  "longitude": "number",
  "timestamp": "ISO 8601 string",
  "trigger_type": "button | voice"
}
```

**Risk score API response (Gopika ↔ Evangeline):**
```json
{
  "latitude": "number",
  "longitude": "number",
  "risk_score": "number (0-1)",
  "risk_level": "low | medium | high"
}
```

## 9. Timeline (24 hrs)
| Hours | Task |
|---|---|
| 0–2 | Repo setup, Firebase project, API keys, agree on interface contracts above |
| 2–6 | Auth + emergency contacts screen |
| 6–10 | SOS → location → SMS alert (end-to-end) |
| 10–14 | Live location sharing map |
| 14–17 | Voice trigger integration |
| 17–20 | Risk heatmap with mock dataset |
| 20–22 | UI polish, error handling, real-device testing |
| 22–24 | Demo rehearsal + backup video |

## 10. Feasibility & Risks
- **Risks:** sourcing reliable incident data; battery/GPS drain from continuous sharing; false alerts from voice trigger
- **Mitigations:** start with public safety survey + crowdsourced data; adaptive location-ping intervals; confirmation buffer before dispatching voice-triggered alerts
