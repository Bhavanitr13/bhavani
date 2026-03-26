# Requirements Document

## Introduction

SafeVoice is a secure, user-friendly web and mobile application that enables individuals — particularly women, students, and employees — to report harassment incidents safely, easily, and anonymously. The application provides complaint tracking, emergency help, nearby support resources, legal guidance, and an admin panel for managing reports. Security and user privacy are foundational: anonymous users leave no personally identifiable trace, all data is encrypted in transit and at rest, and the interface is calm, accessible, and mobile-first.

## Glossary

- **SafeVoice**: The application described in this document.
- **Reporter**: A person submitting a harassment complaint, either anonymously or as a logged-in user.
- **Anonymous_Reporter**: A Reporter who submits a complaint without creating or using an account.
- **Authenticated_Reporter**: A Reporter who is logged in via Firebase Auth and can track their own complaints.
- **Complaint**: A harassment incident report submitted through SafeVoice, identified by a unique Complaint_ID.
- **Complaint_ID**: A system-generated unique identifier assigned to each Complaint upon submission.
- **Admin**: An authorized user with access to the Admin Panel who can view, filter, and update Complaints.
- **Admin_Panel**: The restricted interface through which Admins manage Complaints.
- **Complaint_Status**: The current state of a Complaint — one of: Submitted, Under_Review, or Resolved.
- **SOS_Button**: The one-tap emergency help control available on the Emergency Help page.
- **Helpline**: A country-specific emergency or support phone number displayed on the Emergency Help page.
- **Support_Resource**: A nearby police station, NGO, or hospital with contact details and directions.
- **Evidence**: An image or file attached to a Complaint by the Reporter as supporting documentation.
- **Firestore**: The Firebase Firestore database used for persistent storage of Complaints and resources.
- **Auth**: Firebase Authentication used for optional Reporter login and Admin authentication.
- **Notification**: An in-app or push message sent to an Authenticated_Reporter when their Complaint_Status changes.

---

## Requirements

### Requirement 1: Anonymous Complaint Submission

**User Story:** As an Anonymous_Reporter, I want to submit a harassment complaint without providing my identity, so that I can report safely without fear of exposure.

#### Acceptance Criteria

1. THE SafeVoice SHALL provide a complaint submission form containing: harassment type (dropdown), description (text), date and time, location (GPS-detected or manually entered), and optional Evidence upload.
2. WHEN an Anonymous_Reporter submits a valid complaint form, THE SafeVoice SHALL store the Complaint in Firestore without recording any personally identifiable information about the Reporter.
3. WHEN a complaint is successfully submitted, THE SafeVoice SHALL generate a unique Complaint_ID and display it to the Reporter.
4. WHEN a complaint is successfully submitted, THE SafeVoice SHALL set the initial Complaint_Status to "Submitted".
5. IF the complaint form is submitted with the description field empty, THEN THE SafeVoice SHALL display a validation error and prevent submission.
6. IF the complaint form is submitted with no harassment type selected, THEN THE SafeVoice SHALL display a validation error and prevent submission.
7. WHEN a Reporter attaches Evidence, THE SafeVoice SHALL accept image files (JPEG, PNG) and document files (PDF) up to 10 MB per file.
8. IF an attached file exceeds 10 MB or is of an unsupported type, THEN THE SafeVoice SHALL display an error message and reject the file without submitting the complaint.
9. THE SafeVoice SHALL transmit all complaint data over HTTPS/TLS.
10. THE SafeVoice SHALL store all complaint data encrypted at rest in Firestore.

---

### Requirement 2: Optional Authenticated Reporting

**User Story:** As an Authenticated_Reporter, I want to log in and submit complaints linked to my account, so that I can track my complaint history and receive status notifications.

#### Acceptance Criteria

1. WHERE Firebase Auth is enabled, THE SafeVoice SHALL allow Reporters to register and log in using email and password.
2. WHEN an Authenticated_Reporter submits a complaint, THE SafeVoice SHALL associate the Complaint with the Reporter's account identifier in Firestore.
3. WHILE a Reporter is logged in, THE SafeVoice SHALL display only that Reporter's own Complaints in the complaint history view.
4. WHEN an Authenticated_Reporter logs out, THE SafeVoice SHALL clear all session data from the browser.

---

### Requirement 3: Complaint Tracking

**User Story:** As a Reporter, I want to track the status of my complaint using a Complaint_ID, so that I know whether my report is being acted upon.

#### Acceptance Criteria

1. THE SafeVoice SHALL provide a complaint tracking interface where a Reporter can enter a Complaint_ID.
2. WHEN a valid Complaint_ID is entered, THE SafeVoice SHALL display the current Complaint_Status and the submission date.
3. IF an entered Complaint_ID does not match any stored Complaint, THEN THE SafeVoice SHALL display a "Complaint not found" message.
4. THE Complaint_Status SHALL be one of exactly three values: Submitted, Under_Review, or Resolved.

---

### Requirement 4: Evidence Round-Trip Integrity

**User Story:** As a Reporter, I want my uploaded evidence to be stored and retrievable without corruption, so that it remains valid for review.

#### Acceptance Criteria

1. WHEN Evidence is uploaded and later retrieved by an Admin, THE SafeVoice SHALL return a file that is byte-for-byte identical to the originally uploaded file (round-trip property).
2. WHEN Evidence is stored, THE SafeVoice SHALL preserve the original file name and MIME type.

---

### Requirement 5: Emergency Help

**User Story:** As a Reporter in immediate danger, I want one-tap access to emergency helplines, so that I can get help quickly.

#### Acceptance Criteria

1. THE SafeVoice SHALL display an SOS_Button on the Emergency Help page that is reachable within one navigation step from the Home page.
2. WHEN the SOS_Button is tapped, THE SafeVoice SHALL display country-specific Helpline numbers relevant to the Reporter's detected or selected country.
3. WHEN a Helpline number is tapped on a mobile device, THE SafeVoice SHALL initiate a phone call to that number using the device's native dialer.
4. THE SafeVoice SHALL display at least one emergency Helpline number for each supported country at all times, including when the device is offline (cached).
5. WHERE the Reporter grants location permission, THE SafeVoice SHALL automatically select the country-specific Helplines matching the Reporter's detected country.
6. THE SafeVoice SHALL provide an option for the Reporter to compose and send a pre-filled alert message to a contact of their choice.

---

### Requirement 6: Nearby Support Resources

**User Story:** As a Reporter, I want to find nearby police stations, NGOs, and hospitals, so that I can access in-person support.

#### Acceptance Criteria

1. THE SafeVoice SHALL display a list of Support_Resources including police stations, NGOs, and hospitals with name, address, phone number, and a directions link.
2. WHERE the Reporter grants location permission, THE SafeVoice SHALL sort Support_Resources by proximity to the Reporter's current location.
3. IF location permission is denied, THEN THE SafeVoice SHALL allow the Reporter to enter a location manually to filter Support_Resources.
4. WHEN a directions link is tapped, THE SafeVoice SHALL open the device's default maps application with the Support_Resource address pre-filled.

---

### Requirement 7: Support and Guidance Content

**User Story:** As a Reporter, I want access to legal rights information and mental health resources, so that I can understand my options and find emotional support.

#### Acceptance Criteria

1. THE SafeVoice SHALL provide a Support & Guidance section containing: legal rights information, step-by-step guidance for handling harassment, and links to mental health resources.
2. THE SafeVoice SHALL present guidance content in plain language without legal jargon.
3. THE SafeVoice SHALL keep guidance content accessible without requiring login.

---

### Requirement 8: Admin Panel

**User Story:** As an Admin, I want to view and manage all submitted complaints, so that I can take action and keep Reporters informed.

#### Acceptance Criteria

1. THE Admin_Panel SHALL be accessible only to authenticated Admins.
2. IF an unauthenticated user attempts to access the Admin_Panel URL, THEN THE SafeVoice SHALL redirect them to the login page.
3. THE Admin_Panel SHALL display all Complaints with columns for Complaint_ID, harassment type, submission date, location, and Complaint_Status.
4. THE Admin_Panel SHALL allow Admins to filter Complaints by harassment type, Complaint_Status, and date range simultaneously.
5. WHEN an Admin updates a Complaint_Status, THE SafeVoice SHALL persist the new status in Firestore within 2 seconds.
6. WHEN an Admin adds a note to a Complaint, THE SafeVoice SHALL store the note in Firestore associated with that Complaint_ID.
7. THE Admin_Panel SHALL display Evidence attachments for each Complaint as downloadable links.

---

### Requirement 9: Notifications

**User Story:** As an Authenticated_Reporter, I want to be notified when my complaint status changes, so that I stay informed without having to check manually.

#### Acceptance Criteria

1. WHEN an Admin updates the Complaint_Status of a Complaint belonging to an Authenticated_Reporter, THE SafeVoice SHALL send a Notification to that Reporter.
2. THE Notification SHALL include the Complaint_ID and the new Complaint_Status.
3. WHILE an Authenticated_Reporter is logged in and viewing the application, THE SafeVoice SHALL display new Notifications within 5 seconds of the status change.
4. IF a Notification cannot be delivered, THEN THE SafeVoice SHALL queue the Notification and deliver it upon the Reporter's next login.

---

### Requirement 10: Security and Privacy

**User Story:** As a Reporter, I want assurance that my data is protected and my anonymity is preserved, so that I can report without risk.

#### Acceptance Criteria

1. THE SafeVoice SHALL not store IP addresses, device identifiers, or browser fingerprints for Anonymous_Reporters.
2. THE SafeVoice SHALL enforce HTTPS/TLS for all client-server communication.
3. THE SafeVoice SHALL store all Complaint data and Evidence using encryption at rest.
4. THE SafeVoice SHALL apply Firestore security rules that prevent any client from reading another Reporter's Complaints without Admin credentials.
5. WHEN a session token expires, THE SafeVoice SHALL require the Reporter to re-authenticate before accessing account-specific data.

---

### Requirement 11: Accessibility and UI

**User Story:** As a Reporter using a mobile device, I want a calm, simple, and accessible interface, so that I can use the application under stress without confusion.

#### Acceptance Criteria

1. THE SafeVoice SHALL render all pages correctly on viewport widths from 320px to 1440px (mobile-first responsive design).
2. THE SafeVoice SHALL use a calm color palette with sufficient contrast ratios for all text and interactive elements.
3. THE SafeVoice SHALL render all interactive controls (buttons, inputs) at a minimum touch target size of 44x44 CSS pixels.
4. THE SafeVoice SHALL provide text labels for all form inputs and icon-only buttons.
5. THE SafeVoice SHALL support keyboard navigation for all interactive elements.

---

### Requirement 12: Single-File Deliverable

**User Story:** As a developer evaluating SafeVoice, I want the full working application delivered as a single HTML file, so that I can run and review it without a build step.

#### Acceptance Criteria

1. THE SafeVoice SHALL be deliverable as a single self-contained HTML file that includes all CSS and JavaScript inline.
2. THE SafeVoice SHALL include inline sample complaint data so that the Admin Panel and tracking features are demonstrable without a live backend.
3. THE SafeVoice SHALL include setup instructions as an HTML comment block at the top of the file describing how to connect Firebase credentials.
4. WHEN opened in a modern browser (Chrome, Firefox, Safari, Edge — latest two versions) without a server, THE SafeVoice SHALL render all pages and demonstrate all core UI flows using the sample data.
