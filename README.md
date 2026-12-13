# Online-Rozgaar (Hire-Kar) — Cross-Platform Service Marketplace

A cross-platform service marketplace built with **Flutter (Mobile & Web)** and powered by a **Go & PostgreSQL** backend. The platform connects local service seekers with skilled professionals through competitive open bidding, dual-role account switching, and real-time messaging.

> **Repository Note:** The core production source code is maintained in a private organizational repository for active academic evaluation and team collaboration. This showcase repository highlights the UI/UX design, system architecture.

---

## Key Features

* **Dual-Role Architecture:** Seamless switching between **Service Seeker** and **Service Provider** modes within a single user profile without re-authenticating.
* **Open Competitive Bidding:** Seekers post job requests with budgets and timelines; providers submit competitive proposals and counter-offers.
* **Real-Time Messaging:** Low-latency bidirectional chat powered by **WebSockets** for instant negotiation and file/status updates.
* **Cross-Platform Responsive UI:** Adaptive layouts engineered for both native **Android/iOS** devices and **Web** browsers using custom theming and clean design tokens.
* **Robust State & API Layer:** Predictable state management with **Riverpod**, clean repository pattern for REST API consumption, and structured JSON serialization.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (Mobile & Web)** | Flutter, Dart, Riverpod |
| **Backend & Real-Time** | Go (Gin Framework), Gorilla WebSockets, REST APIs |
| **Database** | PostgreSQL |
| **Tools & Deployment** | Git, GitHub |

---

## Application Screenshots

### Mobile Experience (Android / iOS)

| Authentication | Login/Sign Up |
| :---: | :---: |
| <img src="assets/mobile_auth.jpeg" alt="Mobile Login Screen" width="260"/> | <img src="assets/mobile_auth_2.jpeg" alt="Mobile Sign Up Screen" width="260"/> |

| Profile Tab | Account Page |
| :---: | :---: |
| <img src="assets/mobile_profile.jpeg" alt="Mobile Profile Tab" width="260"/> | <img src="assets/mobile_account.jpeg" alt="Mobile Chat Screen" width="260"/> |

---

### Web Experience (Responsive Desktop View)

#### Login Screen
![Web Dashboard View](assets/web_auth.jpg)

#### Web Home Light
![Web Dashboard View](assets/web_home_light.jpg)

#### Web Home Dark
![Web Dashboard View](assets/web_home_dark.jpg)

#### Sign Up Screen
![Web Bidding View](assets/web_auth_2.jpg)

#### Real-Time Messaging Interface
![Web Chat View](assets/web_chat.jpg)

---

## System Architecture

```text
┌─────────────────────────────┐         ┌──────────────────────────────┐
│   Flutter Client App        │         │   Go (Gin) Backend           │
│   (Android / iOS / Web)     │         │   Microservices              │
│                             │         │                              │
│  ┌───────────────────────┐  │  REST   │  ┌────────────────────────┐  │
│  │  Riverpod Providers   │──┼────────►│  │  Auth & Bidding APIs   │  │
│  └───────────────────────┘  │         │  └───────────┬────────────┘  │
│  ┌───────────────────────┐  │   WS    │  ┌───────────▼────────────┐  │
│  │  WebSocket Service    │◄─┼────────►│  │  WebSocket Chat Hub    │  │
│  └───────────────────────┘  │         │  └───────────┬────────────┘  │
└─────────────────────────────┘         └──────────────┼───────────────┘
                                                       │ SQL
                                        ┌──────────────▼───────────────┐
                                        │     PostgreSQL Database      │
                                        └──────────────────────────────┘
```
#### The App is not completed yet, development is in progress
