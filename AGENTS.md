# AGENTS.md

## Cursor Cloud specific instructions

### What is runnable here
- The only runnable product is the React frontend in `effective-mqtt-frontend/` — a web-based MQTT v5 client console (login, Topic Management pub/sub, Application Management).
- `effective-mqtt-admin/` is an empty Maven/Java stub (only a `pom.xml`, no `src/`, no main class). It is not runnable and has no tests. The root `pom.xml` / root `README.md` Maven instructions do not correspond to any runnable app; ignore them unless you are intentionally adding Java code.

### Frontend commands (run inside `effective-mqtt-frontend/`)
- Dev server: `npm start` (Create React App, serves on port 3000). In a headless VM use `BROWSER=none npm start` so it does not try to open a browser.
- Build: `npm run build`.
- Lint: there is no dedicated `npm run lint` script. ESLint (CRA `react-app` config, declared in `package.json`) runs automatically during `npm start` and `npm run build`; a clean build means lint passed.
- Tests: no test files exist. `CI=true npm test` prints "No tests found" and exits 1. Add `--passWithNoTests` if you need a passing exit code.

### MQTT broker dependency (needed for Topic Management pub/sub)
- The Topic Management page connects from the browser to an MQTT broker over WebSocket. The default in `src/pages/TopicManagement.jsx` is `ws://localhost:8083`. This broker is NOT part of the repo and is NOT installed by the update script.
- To exercise pub/sub end to end, install `mosquitto` (`sudo apt-get install -y mosquitto mosquitto-clients`) and start it with both an MQTT and a WebSocket listener, e.g. a config file containing:
  ```
  listener 1883 0.0.0.0
  protocol mqtt

  listener 8083 0.0.0.0
  protocol websockets

  allow_anonymous true
  ```
  then run `mosquitto -c <config> -v`. The frontend UI is fully usable without the broker; only the Topic Management connect/subscribe/publish features require it.

### Auth
- Login is fully mocked client-side (`src/services/auth.js`, `smsAuth.js`, `wechatAuth.js`); there is no backend. Account login accepts any non-empty username with a password of at least 4 characters. Sessions are stored in `localStorage`.
