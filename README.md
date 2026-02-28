# Niyantrana SOS

A tactical operations Next.js application designed to display unit movements, incidents, and a strategic HUD. Built with the latest Next.js `app` directory and TypeScript.

## Getting Started

### Install Dependencies

```bash
npm install
# or
# yarn install
# or
# pnpm install
```

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The app will hot‑reload as you change source files.

### Building for Production

```bash
npm run build
npm start
```

## Project Structure

```
├── app/                 # Next.js application routes and layouts
│   ├── globals.css      # Global stylesheet
│   ├── layout.tsx       # Root layout with providers
│   ├── page.tsx         # Home/dashboard page
│   └── tactical/
│       └── page.tsx     # Tactical view route
├── components/          # Reusable React components
│   ├── HUD/
│   │   ├── HUDLayout.tsx    # Heads-up display layout
│   │   └── UnitSidebar.tsx  # Sidebar for unit details
│   └── Map/
│       ├── MapEngine.tsx    # Map rendering engine
│       └── TacticalMap.tsx  # Tactical map component
├── hooks/               # Custom React hooks
│   ├── useIncidents.ts   # Fetch and manage incident data
│   └── useUnitMovement.ts# Track and animate unit movement
├── lib/                 # Shared libraries and configuration
│   └── firebaseConfig.ts # Firebase initialization
├── public/              # Static assets (images, icons, etc.)
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

### Important Files

- `app/layout.tsx` – sets up providers and common layout for all pages.
- `app/page.tsx` – main dashboard rendered at `/`.
- `app/tactical/page.tsx` – tactical mode view at `/tactical`.
- `hooks/useIncidents.ts` and `hooks/useUnitMovement.ts` – reusable logic for API polling and unit animations.
- `lib/firebaseConfig.ts` – exports a configured Firebase app used across hooks.

## Development Notes

- The app leverages React Server Components provided by Next.js.
- Styling is primarily handled through the global stylesheet and component‑level CSS modules as needed.
- Firebase is used for real‑time data; ensure correct `NEXT_PUBLIC_` environment variables are set.

## Deployment

This project is compatible with [Vercel](https://vercel.com) and can be deployed directly via the Next.js integration. Ensure environment variables are configured in the deployment settings.

For more details on Next.js deployment, refer to the [Next.js docs](https://nextjs.org/docs/app/building-your-application/deploying).
