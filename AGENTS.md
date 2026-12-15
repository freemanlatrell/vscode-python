<!-- bob:agent-config:start -->
## Build and test commands

This block is maintained by the init-env and validate-env skills.

| Component | Directory | Install | Build | Test | Lint |
|---|---|---|---|---|---|
| vscode-python | `.` | `npm ci; python -m pip install -r requirements.txt -r build/test-requirements.txt` | `NODE_OPTIONS=--no-warnings npx gulp prePublishNonBundle` | `npm run test:unittests` | `npm run lint` |
| pythonExtensionApi | `pythonExtensionApi` | `npm install` | `npm run compile` | none found | `node ../node_modules/eslint/bin/eslint.js --ext ts src` |
<!-- bob:agent-config:end -->
