# Student Portal — HTML + CSS (only the optional Clarity snippet uses JavaScript)
## Run locally
Double-click `index.html`, or run `python -m http.server 8000` here and open http://localhost:8000
**Demo login:** Student ID `260100001`, password `student123`.
## How it works without JavaScript
- Login: HTML `pattern` validation. Wrong values show a red message + browser tooltip and block the form; correct values show a green message and Login opens the dashboard.
- Logout: goes to the login page with a "logged out" message. (Pages are not truly protected without a backend/JS.)
- Dropdowns = `<details>`; popups (profile, announcements, assignment details) = CSS `:target`; assignment filters = radio buttons + CSS; show/hide password = checkbox + CSS.
- Downloads in `materials/` are placeholder files.
## Microsoft Clarity
Tracking is off. Each page `<head>` has the snippet with an empty ID. To turn it on, create your own Clarity project and put its ID in place of the `""` after `"script",` on every page.

## Accessibility included
Skip link, `<nav>` + `aria-current`, labelled search, table `scope`, text alternatives for the chart/progress bars/ring, visible keyboard focus, darker helper text, dialog roles on popups, and a mobile layout (under 800px).
Not possible without JavaScript: Esc-to-close and focus trapping in popups.
