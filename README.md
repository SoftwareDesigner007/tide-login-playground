# Tide — A Calmer Sign-In Experience

A thoughtful front door to a workspace: familiar sign-in tools, a little breathing room, and motion that stays out of the way.

## What’s inside

- **Three connected screens:** Sign in, create an account, and recover an account. The page URL and browser history follow along as you move between them.
- **Flexible sign-in form:** Switch between email and phone, show or hide passwords, and clear the sign-in fields by holding the clear button.
- **Five provider links:** Google, Microsoft, Zoho, Apple, and GitHub open their respective sign-in pages. These are outbound links—not connected OAuth sign-in.
- **Useful little extras:** Search the provider list, switch between light and dark themes, browse a quote carousel, and drag the supporting cards.
- **Form feedback:** Browser validation checks required fields, phone-number formats, password length, and matching passwords. Submitting a valid form shows a demo message.
- **Responsive and keyboard-aware:** The layout adapts to smaller screens, controls have visible keyboard focus, and animations respect reduced-motion preferences.

## A closer look at the design

The interface uses a calm palette, soft gradients, rounded cards, and a **bento-style grid** to keep the sign-in flow clear while giving supporting content its own space. CSS Grid, flexible sizing, and a small-screen layout help the design work across screen sizes.

Motion is used as a quiet cue, not a distraction: screens get a brief handoff shimmer, the theme can reveal with a circular wipe, and buttons and cards respond gently to interaction. There’s also a character-by-character heading reveal, a count-up detail, animated notifications, and a playful hold-to-clear effect. Reduced-motion settings turn these flourishes down.

## How it’s built

- **HTML** provides the forms, page structure, and accessible controls.
- **CSS** handles the visual design, responsive layouts, themes, and transitions.
- **Vanilla JavaScript** powers form checks, navigation, search, theme switching, and interactive details.

The page’s markup, styles, and scripts are in the HTML file; there’s no framework, package install, or build step.

## Run it locally

Open [`A Calmer Sign-In Experience.html`](./A%20Calmer%20Sign-In%20Experience.html) in a browser. You can also open the project folder in VS Code and launch the page with a local preview extension.

## Demo boundaries

This is a front-end prototype, not a live authentication service. Form submissions are checked in the browser and show demo feedback; they do **not** create accounts, sign users in, or send password-reset messages. Provider links leave the page for the provider’s own sign-in site; OAuth app credentials and server-side callbacks are not configured here.

Avoid entering real credentials. To make this a production sign-in flow, connect a trusted authentication service and configure its provider integrations and secure callbacks.

---

**Designed, developed, and owned by Lakshman Goswami** — making the first step feel a little less like a hurdle and a little more like a welcome.
