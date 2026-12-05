# Compare scoped and global lint ignores

In a disposable directory, install `eslint@10.16.0` using `npm install --ignore-scripts --no-audit --no-fund eslint@10.16.0`. Save as `verify_lint_ignores.cjs` there and run with Node.js 24. The program creates a separate fixture directory and checks ESLint result objects.

```javascript
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const { ESLint } = require("eslint");
const { globalIgnores } = require("eslint/config");

async function main() {
  const mode = process.argv[2];
  assert.ok(["scoped", "global"].includes(mode));
  const cwd = fs.mkdtempSync(path.join(process.cwd(), "eslint-ignore-"));
  fs.mkdirSync(path.join(cwd, "src"));
  fs.mkdirSync(path.join(cwd, "generated"));
  fs.writeFileSync(path.join(cwd, "src", "check.js"), "debugger;\n");
  fs.writeFileSync(path.join(cwd, "generated", "report.js"), "debugger;\nwriteReport();\n");

  const sourceRules = { files: ["**/*.js"], rules: { "no-debugger": "error" } };
  const sharedRules = { rules: { "no-undef": "error" } };
  const config = mode === "scoped"
    ? [{ ...sourceRules, ignores: ["generated/**"] }, sharedRules]
    : [globalIgnores(["generated/"]), sourceRules, sharedRules];
  const eslint = new ESLint({ cwd, overrideConfigFile: true, overrideConfig: config });

  const results = await eslint.lintFiles(["."]);
  const files = Object.fromEntries(results.map((result) => [
    path.relative(cwd, result.filePath).split(path.sep).join("/"),
    result.messages.map((message) => message.ruleId),
  ]));
  const ignoredGenerated = await eslint.isPathIgnored("generated/report.js");
  console.log(JSON.stringify({ mode, ignoredGenerated, files }));

  assert.deepEqual(files["src/check.js"], ["no-debugger"]);
  assert.ok(ignoredGenerated, "The generated file still receives other rules");
  assert.deepEqual(files, { "src/check.js": ["no-debugger"] });
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

```powershell
node verify_lint_ignores.cjs scoped
node verify_lint_ignores.cjs global
```

- `scoped` exits 1. The generated file skips `no-debugger` and still reports `no-undef`. The source file reports `no-debugger`.
- `global` exits 0. Lint discovery omits the generated file, and the source file still reports `no-debugger`.
