# awesome-frontend

Curated frontend packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [@radix-ui/react-dialog](https://www.npmjs.com/package/@radix-ui/react-dialog) | Compose a modal primitive | `npm install @radix-ui/react-dialog` |
| [react-hook-form](https://www.npmjs.com/package/react-hook-form) | Manage field state | `npm install react-hook-form` |
| [valibot](https://www.npmjs.com/package/valibot) | Parse input schemas | `npm install valibot` |
| [@tanstack/react-query](https://www.npmjs.com/package/@tanstack/react-query) | Cache server state | `npm install @tanstack/react-query` |
| [zustand](https://www.npmjs.com/package/zustand) | Track client preferences | `npm install zustand` |
| [vitest](https://www.npmjs.com/package/vitest) | Run component logic tests | `npm install vitest` |

## Evaluation exercise

Open a form by keyboard. Reject an invalid submission, focus the first error and restore trigger focus on close. Keep remote data out of preference storage.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
