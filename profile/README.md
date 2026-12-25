# Frontend Casebook

Frontend interview prep, one bug at a time. Each case is a real UI bug: what the user saw, why it happened, how to fix it, and a live demo you can break and repair in the browser. Casey the cat walks you through it.

**Read the cases:** [frontendcasebook.com](https://frontendcasebook.com)

## Use it in your own work

**[casebook-plugins](https://github.com/frontendcasebook/casebook-plugins)**: two Claude Code plugins. `casebook` reviews frontend code for 20 common faults, coaches you through a bug before fixing it, and finds the case for a symptom. `casebook-interview` runs a mock frontend system design interview on one of 38 problems. Every answer links the case or chapter that explains it.

```
/plugin marketplace add frontendcasebook/casebook-plugins
/plugin install casebook@frontendcasebook
/plugin install casebook-interview@frontendcasebook
```

**[@frontendcasebook/eslint-plugin](https://www.npmjs.com/package/@frontendcasebook/eslint-plugin)**: lint rules for bugs the cases cover, such as a fetch in an effect with no cleanup, or an array index used as a list key.

```
npm install --save-dev @frontendcasebook/eslint-plugin
```

## Elsewhere

- Instagram: [@frontendcasebook](https://www.instagram.com/frontendcasebook/), two new cases a week
- The book many cases come from: [Frontend Design Mastery](https://anmshpndy.com/frontend-design-mastery/)
