# Design Document

## Overview

SafeVoice is a single-page application (SPA) delivered as one self-contained HTML file. All CSS and JavaScript are inlined. The app uses a client-side router to render six pages: Home, Report Complaint, Track Complaint, Emergency Help, Resources, and Admin Dashboard. Firebase Firestore provides persistent storage; Firebase Auth provides optional login. For the single-file demo mode, all backend calls are shimmed with in-memory sample data so the full UI is exercisable without credentials.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Single HTML File                   │
│                                                     │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐ │
│  │  Router  │→ │  Pages   │→ │  UI Components    │ │
│  └──────────┘  └──────────┘  └───────────────────┘ │
│        │                              │             │
│  ┌─────▼──────────────────────────────▼──────────┐  │
│  │              State Store (in-memory)          │  │
│  └─────────────────────┬─────────────────────────┘  │
│                        │                            │
│  ┌─────────────────────▼─────────────────────────┐  │
│  │           Firebase Adapter Layer              │  │
│  │  (real Firebase SDK  OR  demo shim)           │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
         │                          │
   Firestore DB              Firebase Auth
```

### Key Design Decisions

- No build toolchain — vanilla JS ES2020 modules via `<script type="module">`.
- Firebase SDK loaded from CDN (`firebase/app`, `firebase/firestore`, `firebase/auth`, `firebase/storage`).
- A `DemoAdapter` class mirrors the `FirebaseAdapter` interface so the app runs fully offline with sample data.
- Client-side routing via `hashchange` events (`#/home`, `#/report`, `#/track`, `#/emergency`, `#/resources`, `#/admin`).
- All state lives in a single reactive `AppState` object; pages subscribe to state slices.

---

## Component Design

### Router

```
Router
  - routes: Map<string, PageFactory>
  - currentPage: Page | null
  + navigate(hash: string): void
  + init(): void          // binds hashchange, renders initial route
```

### AppState

```
AppState
  - complaints: Complaint[]
  - currentUser: User | null
  - notifications: Notification[]
  - resources: SupportResource[]
  - helplines: Helpline[]
  + subscribe(key, callback): unsubscribe fn
  + dispatch(action): void
```

### FirebaseAdapter / DemoAdapter (shared interface)

```
IDataAdapter
  + submitComplaint(data: ComplaintInput): Promise<{ complaintId: string }>
  + getComplaintById(id: string): Promise<Complaint | null>
  + getAllComplaints(): Promise<Complaint[]>
  + updateComplaintStatus(id, status, note?): Promise<void>
  + uploadEvidence(file: File, complaintId: string): Promise<string>  // returns URL
  + login(email, password): Promise<User>
  + logout(): Promise<void>
  + onAuthStateChanged(cb): unsubscribe fn
  + onComplaintUpdated(id, cb): unsubscribe fn
```

---

## Data Models

### Complaint

```typescript
interface Complaint {
  complaintId: string;          // auto-generated UUID
  harassmentType: HarassmentType;
  description: string;
  dateTime: string;             // ISO 8601
  location: {
    lat?: number;
    lng?: number;
    address: string;
  };
  evidenceUrls: string[];       // storage URLs or data URIs in demo mode
  status: 'Submitted' | 'Under_Review' | 'Resolved';
  notes: AdminNote[];
  reporterId?: string;          // undefined for anonymous
  createdAt: string;            // ISO 8601
  updatedAt: string;
}

type HarassmentType =
  | 'Verbal'
  | 'Physical'
  | 'Online/Cyberbullying'
  | 'Workplace'
  | 'Sexual'
  | 'Stalking'
  | 'Other';

interface AdminNote {
  text: string;
  addedAt: string;
  adminId: string;
}
```

### SupportResource

```typescript
interface SupportResource {
  id: string;
  name: string;
  type: 'Police' | 'NGO' | 'Hospital';
  address: string;
  phone: string;
  lat: number;
  lng: number;
  mapsUrl: string;
}
```

### Helpline

```typescript
interface Helpline {
  country: string;
  countryCode: string;   // ISO 3166-1 alpha-2
  lines: { label: string; number: string }[];
}
```

---

## Page Designs

### Home (`#/home`)

- Hero section with SafeVoice tagline and two primary CTAs: "Report Incident" and "Track Complaint".
- Quick-access cards for Emergency Help and Resources.
- Persistent top nav with logo, page links, and login/logout toggle.

### Report Complaint (`#/report`)

- Multi-step form (3 steps) to reduce cognitive load:
  - Step 1: Harassment type + date/time + description.
  - Step 2: Location (GPS button or manual text input) + Evidence upload (drag-and-drop or file picker).
  - Step 3: Review summary + Submit.
- On submit: calls `adapter.submitComplaint()`, shows Complaint_ID in a success modal with copy-to-clipboard button.
- Client-side validation before each step transition.

### Track Complaint (`#/track`)

- Single input field for Complaint_ID + "Track" button.
- Result card shows: Complaint_ID, harassment type, submission date, current status (color-coded badge), and admin notes (if any).
- Authenticated_Reporters also see a "My Complaints" list below the search.

### Emergency Help (`#/emergency`)

- Full-width SOS button (red, large) at top.
- On tap: expands Helpline list for detected/selected country.
- Country selector dropdown for manual override.
- "Send Alert" section: pre-filled SMS/WhatsApp message composer with contact input.
- Helplines cached in `localStorage` for offline access.

### Resources (`#/resources`)

- Tabbed list: Police | NGOs | Hospitals.
- Each card: name, address, phone (tap-to-call), directions button.
- "Use my location" button to sort by proximity.
- Manual location text input fallback.

### Support & Guidance (`#/guidance`)

- Accordion sections: Know Your Rights, Steps to Take, Mental Health Resources.
- All content static, no login required.

### Admin Dashboard (`#/admin`)

- Protected route — redirects to `#/admin-login` if not authenticated as Admin.
- Table of all complaints with columns: ID, type, date, location, status, actions.
- Filter bar: type dropdown, status dropdown, date range pickers.
- Row expand: shows description, evidence thumbnails/links, admin notes, status update dropdown, add note textarea.
- Status update triggers `adapter.updateComplaintStatus()` and dispatches notification.

---

## Security Design

### Anonymous Reporting

- No cookies, no session storage, no IP logging for anonymous submissions.
- Firestore security rule: anonymous complaint documents have no `reporterId` field; clients cannot query by reporter.

### Firestore Security Rules (reference)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /complaints/{id} {
      allow create: if true;                          // anyone can submit
      allow read: if request.auth != null             // only auth users read
                  && (resource.data.reporterId == request.auth.uid
                      || isAdmin(request.auth.uid));
      allow update: if isAdmin(request.auth.uid);
    }
    match /resources/{id} {
      allow read: if true;
      allow write: if isAdmin(request.auth.uid);
    }
    function isAdmin(uid) {
      return exists(/databases/$(database)/documents/admins/$(uid));
    }
  }
}
```

### Auth Flow

- Firebase Auth email/password for Reporters (optional).
- Admin accounts are pre-provisioned; Admin status checked against a Firestore `admins` collection.
- Session tokens managed by Firebase SDK; SafeVoice calls `logout()` to clear on explicit sign-out.
- `onAuthStateChanged` listener updates `AppState.currentUser` reactively.

### Data Encryption

- Firestore encrypts data at rest by default (Google-managed keys).
- Firebase Storage encrypts files at rest.
- All SDK calls use HTTPS/TLS automatically.

---

## Demo Mode (Single-File Offline)

When `window.FIREBASE_CONFIG` is not set, the app instantiates `DemoAdapter` instead of `FirebaseAdapter`.

`DemoAdapter` seeds `AppState` with:
- 5 sample complaints across all statuses and harassment types.
- 3 support resources (1 police, 1 NGO, 1 hospital).
- Helplines for 3 countries (US, UK, IN).
- A demo admin account (`admin@demo.com` / `demo1234`).

All mutations (submit, status update, add note) operate on the in-memory array and trigger the same reactive state updates as the real adapter.

---

## UI / Styling

- CSS custom properties for the calm color palette:
  ```css
  --color-primary: #5B8DB8;    /* calm blue */
  --color-accent:  #7EC8A4;    /* soft green */
  --color-danger:  #E05C5C;    /* SOS red */
  --color-bg:      #F7F9FC;
  --color-surface: #FFFFFF;
  --color-text:    #2D3748;
  --color-muted:   #718096;
  ```
- Mobile-first breakpoints: base (320px+), md (768px+), lg (1024px+).
- Minimum touch target: 44×44px enforced via `min-height`/`min-width` on all buttons and inputs.
- Dark mode via `@media (prefers-color-scheme: dark)` overriding custom properties.
- All icon-only buttons have `aria-label`; all inputs have associated `<label>`.

---

## Notification Flow

```
Admin updates status
        │
        ▼
adapter.updateComplaintStatus(id, newStatus, note)
        │
        ├─ Firestore write
        │
        └─ Firestore onSnapshot listener (client-side)
                │
                ▼
        AppState.dispatch({ type: 'COMPLAINT_UPDATED', payload })
                │
                ▼
        If currentUser.uid === complaint.reporterId
                │
                ▼
        AppState.notifications.push(notification)
                │
                ▼
        NotificationBell re-renders with count badge
        Toast shown within 5 seconds
```

---

## File Structure (single HTML file sections)

```
index.html
├── <!-- SETUP INSTRUCTIONS (HTML comment) -->
├── <head>  — meta, title, Firebase CDN scripts
├── <style> — all CSS (custom properties, layout, components)
└── <body>
    ├── <div id="app">  — mount point
    └── <script type="module">
        ├── // Sample data (demo mode)
        ├── // DemoAdapter class
        ├── // FirebaseAdapter class
        ├── // AppState
        ├── // Router
        ├── // Page components (Home, Report, Track, Emergency, Resources, Guidance, Admin)
        ├── // UI components (Nav, Modal, Toast, NotificationBell, StatusBadge)
        └── // Bootstrap: detect config → init adapter → init router
```

---

## Correctness Properties

### P1 — Complaint ID uniqueness (invariant)
For all complaints in the store, every `complaintId` is unique: no two complaints share the same ID.

### P2 — Evidence round-trip (round-trip property)
For any file uploaded as Evidence, the bytes retrieved via the stored URL are identical to the bytes of the original file. `retrieve(upload(file)) === file`.

### P3 — Status machine (invariant)
For all complaints, `status` is always one of `['Submitted', 'Under_Review', 'Resolved']` — no other value is ever persisted or displayed.

### P4 — Anonymous complaint has no reporter identity (invariant)
For all complaints submitted without login, `reporterId` is `undefined` and no PII fields exist on the document.

### P5 — Notification delivery idempotence (idempotence)
Applying the same status update twice to a complaint produces exactly one notification to the Reporter, not two.

### P6 — Filter metamorphic property (metamorphic)
Filtering complaints by type T then by status S returns a subset of filtering by type T alone: `filter(type=T, status=S) ⊆ filter(type=T)`.

### P7 — Admin-only write (security invariant)
A Firestore write to update complaint status succeeds if and only if the requesting user is in the `admins` collection; all other write attempts are rejected.
