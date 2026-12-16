# SURVEY-FORM
Share how you organize your code editor, terminal workflow, and daily practice sessions.
# DevSetup & Coding Flow Survey

A semantic, accessible HTML survey form created for the **Build a Survey Form** lab. It collects developer workflow preferences—including primary coding environment, focused coding windows, debugging habits, and open-ended workflow notes—with built-in HTML5 form validation.

## Overview

This project focuses on clean form structure, proper label-to-input associations, and native browser validation without relying on external frameworks or JavaScript.

### Key Features
- **Required Field & Email Validation:** Uses `type="email"` and `required` attributes on key inputs so invalid formatting or missing required fields trigger native HTML5 validation messages on submit.
- **Numeric Range Input:** Includes a `number` input (`min` and `max` bounds) for years of coding experience.
- **Structured Choice Controls:**
  - Dropdown (`<select>`) for selecting a primary coding environment.
  - Grouped radio buttons (`<input type="radio">`) sharing a `name` attribute to select a preferred coding window.
  - Multi-select checkboxes (`<input type="checkbox">`) with explicit `value` attributes for debugging and shipping habits.
- **Multi-Line Feedback Box:** Includes a `<textarea>` sized with `rows` and `cols` for workflow tips and additional notes.

## Project Structure

```text
.
├── index.html    # Main survey markup and HTML5 validation attributes
└── README.md     # Project documentation
