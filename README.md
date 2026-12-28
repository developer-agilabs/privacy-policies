# Agilabs — App Privacy Policies

Central public GitHub Pages hub hosting standalone privacy policies for all **Agilabs** apps (keeping each app's source repository private).

- **Hub URL:** https://developer-agilabs.github.io/privacy-policies/

## Hosted Apps

| App | Package ID | Privacy Policy URL |
| --- | --- | --- |
| WordHop — Sight Words & Phonics | `com.developer.agilabs.wordhop` | https://developer-agilabs.github.io/privacy-policies/wordhop/ |
| NutriLocal — Diet, Calorie & BMI Tracker | `com.developer.agilabs.nutrilocal.app` | https://developer-agilabs.github.io/privacy-policies/nutrilocal/ |

## Adding a New App

1. Create a folder named after the app slug (e.g., `my-new-app/`).
2. Add `my-new-app/index.html` (and optionally `my-new-app/privacy-policy.html`).
3. Add an `<a class="app-card">` link in the root `index.html` and update the table above.
4. Commit & push to `main` — GitHub Pages automatically publishes at:
   `https://developer-agilabs.github.io/privacy-policies/my-new-app/`
