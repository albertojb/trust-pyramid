# Check recipes

Pick the one that matches the project. Each one fails with a message that says what to do instead.

## Any stack: grep guard (works everywhere)

`scripts/guards.sh`, run from `scripts/check`:

```bash
#!/usr/bin/env bash
set -u
fail=0
guard() { # pattern, path, message
  if rg -n --glob '!node_modules' --glob '!scripts/guards.sh' -e "$1" "$2"; then
    echo "GUARD FAILED: $3"; fail=1
  fi
}
guard 'setTimeout\(' src/ "setTimeout hides a timing problem. Fix the cause or use useDebounce() in src/hooks."
guard 'fetch\(' src/ "Raw fetch(). Use api() in src/lib/api.ts, it adds auth and retries."
exit $fail
```

## JavaScript / TypeScript (ESLint flat config)

```js
export default [
  {
    files: ["src/**/*.{ts,tsx}"],
    rules: {
      "no-restricted-syntax": ["error",
        { selector: "CallExpression[callee.name='useEffect']",
          message: "useEffect is banned in product code. Use the data hooks in src/hooks, or derive the value during render." },
        { selector: "CallExpression[callee.name='setTimeout']",
          message: "setTimeout hides a timing problem. Fix the cause." },
      ],
      "no-restricted-imports": ["error", { patterns: [
        { group: ["**/server/**"], message: "Browser code cannot import server code. Move shared code to src/shared." },
      ]}],
    },
  },
  { files: ["src/hooks/**"], rules: { "no-restricted-syntax": "off" } },
];
```

Turn on strict types in `tsconfig.json` (`"strict": true`). For folder boundaries across a larger project, use `dependency-cruiser`.

## Python (ruff)

`pyproject.toml`:

```toml
[tool.ruff.lint]
select = ["E", "F", "TID251"]

[tool.ruff.lint.flake8-tidy-imports.banned-api]
"requests.get".msg = "Use http_get() in app/net.py, it sets timeouts and retries."
"time.sleep".msg = "Use the retry helper in app/retry.py."
```

For folder boundaries, use `import-linter`.

## Running existing code without a team

`scripts/check`:

```bash
#!/usr/bin/env bash
set -e
npm run lint && npm run typecheck && npm test   # swap in your stack
bash scripts/guards.sh
```

Run it from a pre-commit hook so a failing check blocks the commit.

## Baseline for an old messy repo

Do not fail on old violations. Enforce the new rule only on new or touched files (ESLint `--max-warnings` plus a per-folder `files` override, or ruff `per-file-ignores` for legacy folders), then shrink the ignore list as you clean up.

## Screenshot proof (UI)

```bash
npx playwright screenshot --full-page http://localhost:3000/settings proof/settings.png
```

Any headless browser works (Playwright, Puppeteer, or your harness's browser tool). Start the app first.
