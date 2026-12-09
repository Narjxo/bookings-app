# Palettes by Narj — Appointment Booking App

A responsive appointment booking and scheduling web application for **Palettes by Narj**, built with HTML, CSS, and vanilla JavaScript.

## Live Demo
https://narjxo.github.io/bookings-app/

## Features
- **Service, Date & Time Selection:** Choose a service (Signature Makeup, Soft Glam, Full Glam, Bridal Consultation, or Personal Makeup Lesson), pick a date, and select an available time slot while automatically hiding past times for today and disabling already-booked slots.
- **Client Notes:** Add optional inspiration, preferences, or notes (up to 500 characters) to each appointment.
- **Automatic Calendar Sync:** Once booked, appointments immediately appear in the **Your calendar** section and highlight the booked date on the monthly calendar.
- **Upcoming Appointment Reminders:** Displays the next upcoming appointment in the reminders card and schedules browser notifications 30 minutes beforehand while the page is open.
- **Manage & Cancel Bookings:** View appointments by day, browse months, and cancel bookings when needed, with data saved in browser `localStorage`.

## How to Use
1. Open the live demo link (or open `index.html` in a web browser).
2. Choose a service, enter your name and email, pick a date, and select an available time slot.
3. Add optional notes and click **Confirm appointment**.
4. View your booking in **Your calendar**, and optionally click **Turn on notifications** for reminders while the tab is open.

## Built With
- HTML5
- CSS3 (Grid, Flexbox, custom properties, responsive media queries)
- Vanilla JavaScript (`localStorage` and browser Notifications API)

## Planned Improvements
- **Split Into Modular Files:** Separate styles and scripts into `style.css` and `app.js` for cleaner maintainability.
- **Edit & Reschedule Bookings:** Allow updating notes or rescheduling existing appointments directly from the calendar view.
- **Persistent Reminders & Calendar Export:** Add `.ics` calendar downloads and email/server reminders so alerts work even when the browser tab is closed.
- **Backend API & Database:** Connect a backend service (such as Python/FastAPI) and database so bookings sync across devices instead of relying only on `localStorage`.
