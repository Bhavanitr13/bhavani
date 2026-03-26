# Implementation Plan

## Tasks

- [x] 1 Project scaffold and single-file skeleton
  - [x] 1.1 Create `index.html` with HTML5 boilerplate, Firebase CDN script tags, `<div id="app">` mount point, and a `<!-- SETUP INSTRUCTIONS -->` comment block describing how to add Firebase credentials
  - [x] 1.2 Add all CSS custom properties (color palette, dark mode overrides, typography, spacing scale, breakpoints) inside a `<style>` block
  - [x] 1.3 Add the `<script type="module">` block with top-level bootstrap logic that detects `window.FIREBASE_CONFIG` and selects `DemoAdapter` or `FirebaseAdapter`

- [ ] 2 Data layer — DemoAdapter and sample data
  - [ ] 2.1 Define TypeScript-style JSDoc interfaces for `Complaint`, `SupportResource`, `Helpline`, and `AdminNote` as inline comments
  - [ ] 2.2 Implement `DemoAdapter` class with in-memory arrays seeded with 5 sample complaints (covering all statuses and harassment types), 3 support resources, and helplines for US, UK, and India
  - [ ] 2.3 Implement all `IDataAdapter` methods on `DemoAdapter`: `submitComplaint`, `getComplaintById`, `getAllComplaints`, `updateComplaintStatus`, `uploadEvidence`, `login`, `logout`, `onAuthStateChanged`, `onComplaintUpdated`
  - [ ] 2.4 Implement `FirebaseAdapter` class wrapping the Firebase SDK with the same interface as `DemoAdapter`

- [ ] 3 State management and routing
  - [ ] 3.1 Implement `AppState` with reactive `subscribe`/`dispatch` pattern covering complaints, currentUser, and notifications slices
  - [ ] 3.2 Implement `Router` using `hashchange` events mapping `#/home`, `#/report`, `#/track`, `#/emergency`, `#/resources`, `#/guidance`, and `#/admin` to page render functions

- [ ] 4 Shared UI components
  - [ ] 4.1 Implement `Nav` component: logo, page links, login/logout toggle, notification bell with unread count badge
  - [ ] 4.2 Implement `Modal` component: accessible dialog with focus trap, close on Escape, backdrop click
  - [ ] 4.3 Implement `Toast` component: auto-dismissing notification banner (success, error, info variants)
  - [ ] 4.4 Implement `StatusBadge` component: color-coded pill for Submitted / Under_Review / Resolved
  - [ ] 4.5 Implement `EvidenceUpload` component: drag-and-drop zone + file picker, client-side type/size validation (JPEG, PNG, PDF ≤ 10 MB), preview thumbnails

- [ ] 5 Home page
  - [ ] 5.1 Render hero section with tagline, "Report Incident" CTA (→ `#/report`), and "Track Complaint" CTA (→ `#/track`)
  - [ ] 5.2 Render quick-access cards for Emergency Help and Resources

- [ ] 6 Report Complaint page (3-step form)
  - [ ] 6.1 Implement Step 1: harassment type dropdown (all 7 types), date/time input, description textarea with client-side required validation
  - [ ] 6.2 Implement Step 2: GPS location button (Geolocation API) with manual address fallback, `EvidenceUpload` component integration
  - [ ] 6.3 Implement Step 3: review summary of all entered data, Submit button
  - [ ] 6.4 On successful submit call `adapter.submitComplaint()`, show success `Modal` with generated Complaint_ID and copy-to-clipboard button
  - [ ] 6.5 On submit failure show error `Toast` and keep form data intact

- [ ] 7 Track Complaint page
  - [ ] 7.1 Render Complaint_ID input + "Track" button; on submit call `adapter.getComplaintById()` and display result card with ID, type, date, `StatusBadge`, and admin notes
  - [ ] 7.2 Show "Complaint not found" message when ID returns null
  - [ ] 7.3 While logged in as Authenticated_Reporter, render "My Complaints" list below the search using `AppState.complaints` filtered by `reporterId`

- [ ] 8 Emergency Help page
  - [ ] 8.1 Render full-width SOS button (red, ≥ 44px touch target); on tap expand helpline list for current country
  - [ ] 8.2 Render country selector dropdown; on change update displayed helplines
  - [ ] 8.3 Auto-detect country from Geolocation API where permission is granted; fall back to manual selector
  - [ ] 8.4 Cache helpline data in `localStorage` so it is available offline
  - [ ] 8.5 Render "Send Alert" section: contact input, pre-filled message textarea, "Send via SMS/WhatsApp" link using `sms:` and `https://wa.me/` URI schemes

- [ ] 9 Resources page
  - [ ] 9.1 Render tabbed list (Police / NGOs / Hospitals) of `SupportResource` cards with name, address, tap-to-call phone link, and directions button opening maps URL
  - [ ] 9.2 Implement "Use my location" button to sort resources by proximity using Geolocation API and Haversine distance
  - [ ] 9.3 Implement manual location text input fallback that filters resources by address substring match

- [ ] 10 Support & Guidance page
  - [ ] 10.1 Render accordion sections: Know Your Rights, Steps to Take, Mental Health Resources — all static content, no login required

- [ ] 11 Admin Dashboard
  - [ ] 11.1 Implement admin login gate: render login form at `#/admin`; on successful `adapter.login()` with admin credentials, navigate to dashboard view
  - [ ] 11.2 Render complaints table with columns: Complaint_ID, type, date, location, status (`StatusBadge`), expand toggle
  - [ ] 11.3 Implement filter bar: harassment type dropdown, status dropdown, date-from / date-to inputs; apply all filters simultaneously
  - [ ] 11.4 Implement row expand panel: description, evidence thumbnails/download links, admin notes list, status update dropdown, add-note textarea + save button
  - [ ] 11.5 On status update call `adapter.updateComplaintStatus()`, update `AppState`, and dispatch notification if complaint has a `reporterId`
  - [ ] 11.6 Redirect unauthenticated access to `#/admin` back to the admin login form

- [ ] 12 Notifications
  - [ ] 12.1 Subscribe to `AppState.notifications` in the `Nav` component; increment bell badge count on new notification
  - [ ] 12.2 Show `Toast` within 5 seconds of a status change for the logged-in Reporter's own complaints
  - [ ] 12.3 Queue undelivered notifications in `AppState` and display them on next login

- [ ] 13 Accessibility and responsive layout
  - [ ] 13.1 Verify all interactive elements have `aria-label` or associated `<label>`, minimum 44×44px touch targets, and keyboard focus styles
  - [ ] 13.2 Verify mobile-first layout renders correctly at 320px, 768px, and 1024px viewport widths
  - [ ] 13.3 Verify dark mode styles activate correctly under `prefers-color-scheme: dark`

- [ ] 14 Security hardening
  - [ ] 14.1 Confirm `DemoAdapter.submitComplaint` never writes IP, device ID, or browser fingerprint to the complaint object for anonymous submissions
  - [ ] 14.2 Add inline Firestore security rules reference comment in the setup instructions block
  - [ ] 14.3 Ensure `FirebaseAdapter.logout()` calls `firebase.auth().signOut()` and clears `AppState.currentUser`
