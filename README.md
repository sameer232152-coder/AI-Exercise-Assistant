# AI Exercise Assistant

A student team project exploring an AI-assisted fitness experience. The goal is to help users understand exercise movement through camera-based posture analysis and clear feedback.

> **Development status:** This repository currently contains a React 19 + Vite frontend workspace under `app/` and project documentation. The computer-vision pipeline, exercise counter, and real-time posture feedback are project goals; they should be marked as implemented only when the corresponding working modules are added and tested.

## Project goals

- Explore camera-based exercise assistance.
- Study human pose estimation and body-landmark tracking.
- Design a workflow for analysing movement and exercise form.
- Provide understandable feedback and repetition tracking when the analysis modules are implemented.

## Planned user journey

```text
User opens the application
        |
        v
Camera / video input
        |
        v
Pose and landmark detection
        |
        v
Movement and joint-angle analysis
        |
        v
Exercise-state evaluation
        |
        v
Feedback and progress summary
```

## Current technology in the repository

| Area | Technology | Status |
|---|---|---|
| Frontend workspace | React 19, React DOM | Present in `app/package.json` |
| Frontend tooling | Vite 8, @vitejs/plugin-react | Present in `app/package.json` |
| Linting | Oxlint | Present in `app/package.json` |
| Pose estimation | To be selected / integrated | Planned |
| Camera and CV processing | To be selected / integrated | Planned |
| Backend and database | Not confirmed in current source tree | Not claimed |

## Run the current frontend workspace

Requirements: Node.js and npm.

```bash
git clone https://github.com/sameer232152-coder/AI-Exercise-Assistant.git
cd AI-Exercise-Assistant/app
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Repository structure

```text
AI-Exercise-Assistant/
├── AGENTS.md
├── README.md
└── app/
    ├── package.json
    ├── index.html
    ├── src/
    ├── public/
    └── vite.config.js
```

## Planned development milestones

- [ ] Document the exercise-assistance use cases and safety boundaries.
- [ ] Select and integrate a pose-estimation solution.
- [ ] Add camera permission and video-input handling.
- [ ] Implement and test movement metrics for one exercise.
- [ ] Add feedback states and repetition logic.
- [ ] Add automated tests and sample demonstrations.
- [ ] Publish verified screenshots and a setup walkthrough.

## Team

| Name | Enrollment number |
|---|---|
| Sameer Pramanik | AJU/232152 |
| Abhishek Das | AJU/232242 |
| Bhima Mukhi | AJU/232159 |
| Rahul Kumar | AJU/232006 |

**Institution:** Arka Jain University, Jamshedpur  
**Programme:** B.Tech, Computer Science and Engineering  
**Project guide:** Prof. Dr. Dilip Kumar

## Safety note

This is an educational software project, not a medical or professional fitness service. Any future exercise guidance should be validated carefully and should not replace advice from a qualified professional.

---

Maintained as part of the team's academic project work.
