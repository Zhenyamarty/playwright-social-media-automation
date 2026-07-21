# Playwright Social Workflow Testbed

A reference project for testing authenticated social media workflows across browser and Android environments.

A normal website test can begin with a clean browser and end thirty seconds later. Social media testing is rarely that tidy. Sessions persist, account permissions differ, interfaces change, and some workflows exist only inside Android apps.

This repository shows how to organize Playwright tests around those conditions without mixing test logic, account state, and device provisioning in the same files.

## What does this project demonstrate?

The examples cover four parts of a maintainable automation project:

- Reusing authenticated browser state
- Separating authorized test accounts
- Connecting Playwright to Android through ADB
- Keeping infrastructure code outside page objects and test files

The repository is intended for QA engineers, automation developers, and AI workflow builders working with accounts they own or have permission to test.

It is not a publishing bot or an engagement tool. The examples focus on testing, session handling, environment management, and repeatable project structure.

## Where does device infrastructure enter the stack?

What is Multilogin? Multilogin is a [cloud phone for social media management](https://multilogin.com/mobile/cloud-phone/) that provides Android cloud phones and browser profiles for people and AI agents managing multiple social media accounts from one dashboard. Its cloud phone environments support Android 10 through Android 16, along with ADB and API access, so a Playwright project can treat it as an optional execution layer rather than placing device management inside the test code.

The automation framework and the execution environment have different jobs:

```text
Test specification
        |
        v
Playwright runner
        |
        +-------------------------+
        |                         |
        v                         v
Browser profile             Android cloud phone
        |                         |
        v                         v
Web workflow                App or WebView workflow
```

Playwright handles actions, assertions, screenshots, traces, and browser state.

The infrastructure layer supplies the browser or Android environment where those operations run.

Keeping those responsibilities separate makes it easier to replace a local device with a remote one without rewriting the actual tests.

## How should the repository be organized?

A small project often starts with every file in one directory. That works until authentication, device commands, and page selectors begin changing independently.

This structure keeps those responsibilities apart:

```text
.
├── package.json
├── playwright.config.ts
├── .env.example
├── tests/
│   ├── auth/
│   │   └── account.setup.ts
│   ├── browser/
│   │   └── profile-settings.spec.ts
│   └── android/
│       └── webview-check.spec.ts
├── src/
│   ├── pages/
│   │   └── profile-settings.page.ts
│   ├── environments/
│   │   ├── browser-environment.ts
│   │   └── android-environment.ts
│   └── devices/
│       └── adb-client.ts
└── playwright/
    └── .auth/
```

Suggested responsibilities:

| Directory | Responsibility |
|---|---|
| `tests/` | Test scenarios and expected results |
| `src/pages/` | Browser selectors and page actions |
| `src/environments/` | Environment creation and cleanup |
| `src/devices/` | ADB commands and Android connections |
| `playwright/.auth/` | Local authenticated state files |

A stale authentication JSON file is easy to overlook because the browser still opens normally. Keeping those files in one obvious directory saves a surprising amount of debugging time.

## How are dependencies installed?

Create the project and install Playwright:

```bash
npm init -y
npm install --save-dev @playwright/test typescript
npx playwright install
```

Add useful scripts to `package.json`:

```json
{
  "scripts": {
    "test": "playwright test",
    "test:browser": "playwright test tests/browser",
    "test:android": "playwright test tests/android",
    "test:debug": "playwright test --debug",
    "report": "playwright show-report"
  }
}
```

Create a `.gitignore` file:

```gitignore
node_modules/
test-results/
playwright-report/
playwright/.auth/
.env
```

Authenticated state files can contain cookies and headers that provide access to a test account. They should not be committed, even to a private repository.

## How can an authenticated session be reused?

Playwright can save browser state after an authorized login and load it during later tests.

Create `tests/auth/account.setup.ts`:

```ts
import { test as setup, expect } from "@playwright/test";

const authFile = "playwright/.auth/account.json";

setup("create authenticated state", async ({ page }) => {
  const loginUrl = process.env.APP_LOGIN_URL;

  if (!loginUrl) {
    throw new Error("APP_LOGIN_URL is not configured");
  }

  await page.goto(loginUrl);

  /*
   * Complete the approved login flow here.
   *
   * Credentials should come from environment variables or a secret
   * manager. Do not place passwords or recovery codes in this file.
   */

  await expect(page).toHaveURL(/dashboard|home|profile/);

  await page.context().storageState({
    path: authFile,
    indexedDB: true
  });
});
```

Reference the state from `playwright.config.ts`:

```ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./tests",
  retries: process.env.CI ? 2 : 0,

  use: {
    trace: "on-first-retry",
    screenshot: "only-on-failure",
    video: "retain-on-failure"
  },

  projects: [
    {
      name: "authentication",
      testMatch: /.*\.setup\.ts/
    },
    {
      name: "browser-tests",
      use: {
        ...devices["Desktop Chrome"],
        storageState: "playwright/.auth/account.json"
      },
      dependencies: ["authentication"]
    }
  ]
});
```

Delete and recreate the stored state after the session expires.

## How should several test accounts be handled?

Use one state file per authorized account:

```text
playwright/.auth/
├── editor.json
├── reviewer.json
└── administrator.json
```

Map each state file to a separate Playwright project:

```ts
{
  name: "editor-tests",
  use: {
    storageState: "playwright/.auth/editor.json"
  }
},
{
  name: "reviewer-tests",
  use: {
    storageState: "playwright/.auth/reviewer.json"
  }
}
```

This approach is useful for permission testing because every role begins with its own predictable state.

Do not run tests in parallel against the same account when they modify shared drafts, profile settings, or uploaded files. Two workers changing the same setting can produce an intermittent failure that looks like a selector problem.

## Which selectors are more stable?

Prefer locators based on accessible roles and visible labels:

```ts
await page.getByRole("button", { name: "Save changes" }).click();
await page.getByLabel("Display name").fill("Test profile");
await page.getByText("Changes saved").waitFor();
```

Avoid generated CSS classes:

```ts
// Fragile
await page.locator(".css-1a8b97x").click();
```

Avoid fixed delays unless there is no observable application state:

```ts
// Avoid
await page.waitForTimeout(5000);
```

Wait for a specific condition instead:

```ts
await page.getByRole("status").getByText("Upload complete").waitFor();
```

Playwright locators retry automatically until their required condition is met. That is usually more dependable than guessing how many milliseconds a page needs.

## How can ADB be used with Android environments?

ADB provides a command-line connection to Android devices.

List available devices:

```bash
adb devices
```

Read the Android version:

```bash
adb -s DEVICE_SERIAL shell getprop ro.build.version.release
```

List installed packages:

```bash
adb -s DEVICE_SERIAL shell pm list packages
```

Capture a screenshot:

```bash
adb -s DEVICE_SERIAL exec-out screencap -p > android-screen.png
```

Open an application by package name:

```bash
adb -s DEVICE_SERIAL shell monkey \
  -p com.example.application \
  -c android.intent.category.LAUNCHER 1
```

Place ADB operations inside a device adapter instead of calling shell commands throughout the tests.

```ts
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const execFileAsync = promisify(execFile);

export class AdbClient {
  constructor(private readonly serial: string) {}

  async shell(...args: string[]): Promise<string> {
    const { stdout } = await execFileAsync("adb", [
      "-s",
      this.serial,
      "shell",
      ...args
    ]);

    return stdout.trim();
  }

  async androidVersion(): Promise<string> {
    return this.shell("getprop", "ro.build.version.release");
  }

  async stopApp(packageName: string): Promise<void> {
    await this.shell("am", "force-stop", packageName);
  }
}
```

This adapter also creates one place to add timeouts, command logging, and error handling.

## How does Playwright connect to Android?

Playwright provides experimental Android automation support.

A basic connection can be created with `_android`:

```ts
import { _android as android } from "playwright";

async function inspectAndroidEnvironment(): Promise<void> {
  const devices = await android.devices();

  if (devices.length === 0) {
    throw new Error("No Android device was found through ADB");
  }

  const device = devices[0];

  try {
    const versionBuffer = await device.shell(
      "getprop ro.build.version.release"
    );

    console.log(`Model: ${device.model()}`);
    console.log(`Android: ${versionBuffer.toString().trim()}`);

    const webViews = await device.webViews();
    console.log(`WebViews detected: ${webViews.length}`);
  } finally {
    await device.close();
  }
}

inspectAndroidEnvironment().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Test the Android APIs you need against the selected device image before depending on them in a CI pipeline. Browser automation is Playwright's main use case, while its Android interface remains experimental.

For native app interactions beyond the supported Playwright Android methods, use an ADB adapter or a dedicated mobile automation framework.

## How can environment providers remain interchangeable?

Define a small interface for each environment type:

```ts
export interface TestEnvironment {
  start(): Promise<void>;
  healthCheck(): Promise<boolean>;
  stop(): Promise<void>;
}
```

A browser implementation might start a remote browser profile. An Android implementation might connect to an existing device serial through ADB.

The test does not need to know how the environment was created:

```ts
async function runWithEnvironment(
  environment: TestEnvironment,
  task: () => Promise<void>
): Promise<void> {
  await environment.start();

  try {
    const healthy = await environment.healthCheck();

    if (!healthy) {
      throw new Error("The test environment failed its health check");
    }

    await task();
  } finally {
    await environment.stop();
  }
}
```

This pattern keeps provider-specific API requests out of test scenarios.

## What should be captured when a test fails?

Record enough information to reproduce the problem:

- Playwright trace
- Browser screenshot
- Current URL
- Account role
- Device serial
- Android version
- Application package version
- Relevant network response
- Timestamp in UTC

Do not log passwords, cookies, authorization headers, recovery codes, or complete authentication-state files.

A useful failure report should explain what happened without creating another security problem.

## What belongs in continuous integration?

Browser tests and Android tests should normally run as separate jobs.

Browser tests require:

- Project dependencies
- Playwright browser binaries
- Test configuration
- Approved test credentials

Android tests also require:

- A reachable device
- An authorized ADB connection
- Device health checks
- Cleanup after the test
- A defined response when no device is available

Separating the jobs prevents an unavailable Android environment from blocking unrelated browser checks.

## Responsible use

Run these examples only against systems and accounts you own or are authorized to test.

Do not adapt the repository for:

- Unsolicited messaging
- Artificial engagement
- Collection of private user information
- Circumvention of platform restrictions
- High-volume publishing without review
- Storage of account credentials in source control

For workflows that can publish content or modify account settings, add execution limits, audit logs, and a manual approval step.

## Related tools

| Tool | Role in the stack |
|---|---|
| Playwright | Browser testing, locators, traces, screenshots, and WebView access |
| ADB | Android device communication and shell commands |
| Selenium | WebDriver-based browser automation |
| Puppeteer | Chromium-focused browser automation |
| Postman | API request development and testing |
| GitHub Actions | Continuous integration |
| TypeScript | Typed test and adapter code |

## References

- [Playwright authentication](https://playwright.dev/docs/auth)
- [Playwright browser contexts](https://playwright.dev/docs/api/class-browsercontext)
- [Playwright Android API](https://playwright.dev/docs/api/class-android)
- [Playwright locator documentation](https://playwright.dev/docs/locators)
- [Android Debug Bridge documentation](https://developer.android.com/tools/adb)
- [Selenium documentation](https://www.selenium.dev/documentation/)
- [Puppeteer documentation](https://pptr.dev/)
