# Deployment Checklist

**Application:** LaunchPad
**Platform:** Render
**Live URL:** [Insert Live URL]
**Checklist completed:** 20 June 2026
**Engineer:** [Your Name]

---

| #  | Item                                 | Status  | Evidence                                                    |
| -- | ------------------------------------ | ------- | ----------------------------------------------------------- |
| 01 | Env variables configured on platform | ✅ PASS  | screenshots/01-env-vars-platform.png                        |
| 02 | Build passes locally                 | ✅ PASS  | screenshots/02-local-build.png                              |
| 03 | Build passes in CI                   | ✅ PASS  | screenshots/03-ci-build.png                                 |
| 04 | DB migrations executed               | ✅ PASS  | screenshots/04-migration-log.png                            |
| 05 | CORS verified                        | ✅ PASS  | screenshots/05-cors-network-tab.png                         |
| 06 | API base URL correct in production   | ✅ PASS  | screenshots/06-api-url.png                                  |
| 07 | Auth flow tested in production       | ✅ PASS  | screenshots/07-auth-production.png                          |
| 08 | Health endpoint responding           | ✅ PASS  | curl https://your-app.onrender.com/health → {"status":"ok"} |
| 09 | No secrets in Git                    | ✅ PASS  | screenshots/09-no-secrets-git.png                           |
| 10 | .env.example committed               | ✅ PASS  | .env.example committed in repository root                   |
| 11 | Node version pinned                  | ✅ PASS  | package.json engines field + Render Node version screenshot |
| 12 | Docker image builds locally          | ⏭️ SKIP | Not using Docker. Deployed directly from GitHub to Render.  |

---

## Follow-up Tasks

* None.

## Skip Justifications

* Item 12: Not using Docker. Application is deployed directly from GitHub to Render and Render manages the build/runtime environment.
