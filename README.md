# Campus Study Pods SPA

> COSC 32133 / BECS 32263 — Full-Stack Software Development  
> Lab Sheet 10: Single Page Frontend Basics with React, TypeScript & Bootstrap

A responsive single-page application for browsing and filtering university campus study pods. The application demonstrates React component composition, TypeScript type contracts, state management, props, and Bootstrap 5 styling.

## Screenshots

### Pod Directory

![Campus Study Pods Directory](./screenshots/campus-study-pods-directory.png)

### SPA Guide

![Campus Study Pods SPA Guide](./screenshots/campus-study-pods-guide.png)

### Pod Details Modal

![Campus Study Pods Details Modal](./screenshots/campus-study-pods-modal.png)

## Features

- View all available Solo and Group study pods
- Filter pods using All Pods, Solo Pods, and Group Pods controls
- Switch between Pods Directory and SPA Guide views
- View complete pod details in a Bootstrap modal
- Display pod status using color-coded badges
- Responsive Bootstrap card-grid layout
- Fully typed TypeScript data models and component props

## Technologies

- React 19
- TypeScript
- Vite
- Bootstrap 5
- HTML5 / CSS3
- Oxlint

## Project Structure

```text
study-pod-spa/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── PodCard.tsx
│   │   └── PodDetailModal.tsx
│   ├── data/
│   │   └── pods.ts
│   ├── types/
│   │   └── pod.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── screenshots/
├── index.html
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- Google Chrome or Microsoft Edge

### Installation

```powershell
npm install
```

### Run in Development Mode

```powershell
npm run dev
```

Open the URL shown in the terminal, normally `http://localhost:5173/`.

### Production Build

```powershell
npm run build
npm run preview
```

### Code Validation

```powershell
npm run lint
npm run build
```

## Data Model

The `StudyPod` interface defines the structure of each pod record:

```typescript
export type PodCategory = 'Solo' | 'Group';
export type PodStatus = 'Available' | 'Occupied' | 'Maintenance';

export interface StudyPod {
  id: string;
  name: string;
  floor: string;
  capacity: number;
  category: PodCategory;
  status: PodStatus;
  equipment: string[];
}
```

## SPA Behavior

Navigation and filtering update React state rather than requesting another HTML document. Selecting **View Details** opens a modal populated by the selected `StudyPod` object; selecting **Close** clears the modal state.

