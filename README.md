# Rakuten Kobo Email Preference Center

An email preference center where Rakuten Kobo readers choose exactly which emails they get. It features **parent and child checkboxes with a true three-state (indeterminate) parent**, expandable groups built on native `<details>` and `<summary>`, and an accessible success message. It's built with **semantic HTML, CSS and vanilla JavaScript**.

**[View the live demo →](https://kob-preference-center-form.netlify.app/)**

<img src="screenshots/mobile-indeterminate.png" alt="Mobile view: an expanded group whose parent checkbox shows the mixed state" width="320">

---

## Overview

Preference centers keep subscribers who might otherwise unsubscribe from everything. This one groups Kobo's emails into topics (**Book and eGift Offers**, **Stay in the Know**, **Optimize Your Reading**), each with its own list of email types. Readers can:

- tick or untick a whole group at once with its parent checkbox
- open a group and fine-tune individual email types
- see at a glance when a group is only partly selected (the parent shows a dash)
- save their choices and get a confirmation, or unsubscribe from all marketing email on a separate page

## Tech stack

| Layer | Used for |
| --- | --- |
| **HTML5** | `<form>`, `<details>` and `<summary>` groups, `<fieldset>` and `<legend>`, native checkboxes, an `sr-only` page heading |
| **CSS3** | Custom checkbox visuals for checked and mixed states, open and close animation via `details[open]::details-content`, `prefers-reduced-motion`, a breakpoint at 768px |
| **Vanilla JavaScript (ES6)** | The parent and child state machine, Save button logic and the success message |

## How it's built

### Three-state parent checkboxes
`updateParentState()` counts the checked children in a group and sets the parent to match:

| Children checked | Parent state |
| --- | --- |
| All | `checked = true` |
| None | `checked = false` |
| Some | `indeterminate = true` (shows a dash) |

```js
} else {
  // Some checked → parent is indeterminate
  parentCheckbox.checked = false;
  parentCheckbox.indeterminate = true;
  wrapper.classList.add('indeterminate');
}
```

Because the code uses the native `indeterminate` property, assistive technology announces the parent as **"mixed"**. The custom visuals follow the same state through `.checked` and `.indeterminate` classes on the wrapper. Changing a parent with `onParentChange()` updates every child in its group, and changing a child with `onChildChange()` updates its parent.

### Expandable groups with no extra JavaScript
Each topic is a native `<details>` element, so opening and closing works with the keyboard and screen readers for free. The smooth open animation is pure CSS:

```css
details::details-content {
  block-size: 0;
  transition: block-size 0.3s, content-visibility 0.3s;
  transition-behavior: allow-discrete;
}
details[open]::details-content { block-size: auto; }
```

A global `prefers-reduced-motion` rule shortens every animation and transition to almost nothing for readers who ask for less motion.

### A Save button that only works when it matters
`updateButtonState()` keeps **Save** disabled while every box is ticked (the default "send me everything" state) and turns it on as soon as the reader opts out of something. That stops empty saves and makes the form's purpose clear.

### Accessible confirmation
After saving, a success message appears inside a `role="status"` region with `aria-live="polite"`, so screen readers announce it without moving focus. It scrolls smoothly into view and has a close button labelled with `aria-label="Close"`. Decorative SVG icons are `aria-hidden="true"`.

## Accessibility

- Native checkboxes, each named through `aria-labelledby` that points at its visible heading
- The real `indeterminate` state is exposed to assistive technology as "mixed"
- Native `<details>` and `<summary>` for disclosure, so no custom ARIA widget is needed
- A live region announces the save confirmation
- Motion is reduced for people who ask for it
- A visually hidden `<h1>` gives the page a proper heading structure

## Project structure

```
kobo-preference-center-v1/
├── index.html                               # Preference center (markup and script)
├── rk-styles.css                            # Styles, custom checkbox states, animation
├── Rakuten-Kobo-Preference-unsubscribe.html # "You've successfully unsubscribed" page
└── images/                                  # Logo
```

## Run it locally

No build step is needed. Clone the repo and open `index.html` in a browser.

```bash
git clone https://github.com/BrianJ-27/kobo-preference-center-v1.git
```

## What this project shows

- Complex form state handled cleanly in plain JavaScript
- Correct use of the native `indeterminate` property instead of a fake visual state
- Accessibility-first patterns: live regions, `<details>`, reduced motion, labelled controls
- UX thinking that helps keep subscribers

---

*Rakuten Kobo names and logos belong to their owner. This repository is shared as a portfolio sample.*
