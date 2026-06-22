# PilotGo App UI Kit

This kit is a runnable browser example for PilotGo product-like surfaces. It composes modular React/Babel components into one workshop-assistant interface and loads the shared root tokens from `../../colors_and_type.css`.

## Structure

- `index.html` - runnable entry point. Loads React 18, ReactDOM, Babel standalone, shared tokens, each component file, and renders `window.App`.
- `components/App.jsx` - product shell composition.
- `components/Sidebar.jsx` - source-backed sidebar/navigation role inspired by captured `AppShell.tsx` and `ui/sidebar.tsx`.
- `components/AssistantsList.jsx` - call/work queue rail for workshop tasks.
- `components/ChatArea.jsx` - main workspace with transcript, summary, agreement, and estimate context.
- `components/MessageBubble.jsx` - reusable message/comment bubble for customer, workshop, and PilotGo assistant notes.
- `components/InputBar.jsx` - composer/action bar for adding notes and saving next actions.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview or a browser.
2. Use the component files as the starting point for app dashboards, call queues, onboarding shells, or operations workspaces.
3. Keep `../../colors_and_type.css` loaded before any kit-specific CSS.
4. Preserve the black/white/yellow hierarchy, IBM Plex typography, compact side navigation, and practical workshop copy.
5. When adapting for public artifacts, remove technical "AI" wording and describe the concrete workshop action instead.

## Source Basis

The kit is grounded in:

- `context/local-code/pilotgo-www/files/src/components/AppShell.tsx`
- `context/local-code/pilotgo-www/files/src/components/ui/sidebar.tsx`
- `context/local-code/pilotgo-www/files/src/components/ContactForm.tsx`
- `context/local-code/pilotgo-www/files/src/components/home/ComparisonTable.tsx`
- `context/local-code/pilotgo-www/files/src/components/home/AgentFeatureSection.tsx`
- `assets_brand-strategy.md`

The source website is a Vite/React/Tailwind/shadcn project; this kit uses browser-ready JSX for reviewability inside Open Design.

## Design Notes

- Sidebar items are dense and operational, not marketing navigation.
- The assistant queue focuses on calls, bookings, estimates, parts, and after-hours work.
- Yellow marks active state and primary action.
- Violet appears only as a small digital accent in the workspace status marker.
- Cards use modest radius and strong borders; large brand blocks stay square.
