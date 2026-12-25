# Frontend Casebook

Frontend interview prep, one bug at a time. Each case is a real UI bug: what the user saw, why it happened, how to fix it, and a live demo you can break and repair in the browser. Casey the cat walks you through it.

**Read the cases:** [frontendcasebook.com](https://frontendcasebook.com)

## Use it in your own work

Every tool below links the case that explains each finding. All of them, with what each one reads, are on [frontendcasebook.com/open-source](https://frontendcasebook.com/open-source/).

**[casebook-plugins](https://github.com/frontendcasebook/casebook-plugins)**, for Claude Code:
- `casebook` (in Claude's plugin directory): reviews frontend code for 20 common faults, coaches you through a bug before fixing it, and finds the case for a symptom.
- `casebook-interview`: a mock frontend system design interview on one of 38 problems.
- `casebook-guard`: lints each file Claude edits and hands the finding back with its case.

```
/plugin marketplace add frontendcasebook/casebook-plugins
/plugin install casebook@frontendcasebook
```

**npm packages**, no runtime dependencies, MIT:
- [@frontendcasebook/eslint-plugin](https://www.npmjs.com/package/@frontendcasebook/eslint-plugin): ESLint and Stylelint rules for bugs the cases cover, such as a fetch in an effect with no cleanup, or an array index used as a list key.
- [@frontendcasebook/explain](https://www.npmjs.com/package/@frontendcasebook/explain): explains Lighthouse reports, axe results, HAR files, headers, bundle stats and traces in plain English, and fails a build when mocks or devtools reach production.
- [@frontendcasebook/vitest-env-audit](https://www.npmjs.com/package/@frontendcasebook/vitest-env-audit): finds the Vitest test files that pass without jsdom, and pins them to node.

```
npm install --save-dev @frontendcasebook/eslint-plugin
npx @frontendcasebook/explain report.json
npx @frontendcasebook/vitest-env-audit
```

## Elsewhere

- Instagram: [@frontendcasebook](https://www.instagram.com/frontendcasebook/), two new cases a week
- The book many cases come from: [Frontend Design Mastery](https://anmshpndy.com/frontend-design-mastery/)
