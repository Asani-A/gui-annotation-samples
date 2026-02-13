# Task Definition — Ubuntu GUI Navigation Annotation Sample

## Objective

Execute and document a deterministic GUI workflow within an Ubuntu desktop environment involving directory creation and document generation. Capture screenshots and structured action annotations reflecting each step of interaction.

This task demonstrates procedural adherence, UI state observation, and reproducible step logging consistent with dataset annotation workflows.

---

## Environment

Operating System
Ubuntu Desktop

Desktop Environment
KDE Plasma (default configuration)

Applications Used
Files (Dolphin)
LibreOffice Writer

Input Devices
Mouse and keyboard

Working Directory
User Home Directory

---

## Task Procedure

1. Launch Files application and confirm home directory view
2. Create directory named `annotation_test`
3. Enter created directory
4. Launch LibreOffice Writer
5. Enter sample text content
6. Save document as `sample.odt` inside created directory
7. Return to Files and confirm saved document visibility

Screenshots captured immediately after each state transition.

---

## Annotation Methodology

• Each action logged sequentially in structured JSON
• Screenshot filenames mapped directly to annotation steps
• Descriptions reflect observable UI interactions only
• No inferred system state beyond visible confirmation
• Directory paths recorded when relevant
• Step ordering maintained exactly as executed

---

## Expected Final State

`annotation_test/` directory exists in Home
`sample.odt` present inside directory
File visible in GUI listing
Document saved successfully without error dialogs

---

## Observational Notes

No unexpected UI latency or behavioral anomalies observed during execution.
Default GNOME layout allowed direct task completion without configuration changes.
LibreOffice save dialog presented expected navigation path and confirmation behavior.

---

## Reproducibility Notes

Task may be replayed on standard Ubuntu installations with default desktop configuration.
Application launch locations may vary depending on dock or launcher customization but workflow sequence remains identical.

All screenshots and annotations correspond to a single uninterrupted execution run.

