# Student Course Registration Form

A responsive and accessible student course registration web application built with semantic HTML5 and CSS3 as part of the Web Programming (COM 329) coursework at Istanbul Aydın University.

## Features

- **Semantic Form Structure:** Organized with `<fieldset>` and `<legend>` elements (`Student details`, `Course selection`, `Study mode`, `Interests`) and explicit `<label for="...">` associations.
- **Client-Side HTML5 Validation:**
  - `required` checks for mandatory fields (`Full name`, `Student number`, `Email`, `Department`, `Course`, `Semester`, `Study mode`, and confirmation checkbox).
  - `pattern="[0-9]{9}"` with `inputmode="numeric"` for strict 9-digit student ID validation.
  - `minlength="3"` and `maxlength="200"` length constraints.
  - Built-in `type="email"` and `type="tel"` input types.
- **Responsive Layout:** Two-column CSS Grid (`.two-col`) on desktop screens that adapts cleanly to a single-column layout below `600px`.
- **Accessibility & UX:** Helper text linked via `aria-describedby`, clear keyboard navigation outlines with `:focus-visible`, and post-interaction validation feedback with `:user-invalid`.
- **GET Submission Workflow:** Submits validated form data via query parameters to a static confirmation page (`received.html`).

## Project Structure

```text
student-course-registration/
├── index.html      # Landing page and navigation
├── register.html   # Main course registration form
├── received.html   # Static confirmation page for GET submission
└── styles.css      # Responsive layout, form styling, and validation states
