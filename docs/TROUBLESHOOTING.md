# Troubleshooting log and evidence

Use this file for every problem you hit while building the pipeline. For each
one, record the symptom, the investigation, the root cause, the fix and the
evidence that the fix works. Replace every `TODO` with what you actually observed.
Do not paste screenshots of anything you did not run yourself.

---

## 1. SonarQube webhook failure (Quality Gate)

**Symptom:** `waitForQualityGate` times out or reports that no result arrived. The Jenkins log shows
`TODO (paste the exact message)`.

**How the gate works:** The scanner uploads the analysis to SonarQube (`http://34.35.67.33:9000`).
When SonarQube finishes, it sends an HTTP POST to the webhook URL configured in SonarQube. Jenkins
needs that URL to be reachable from the SonarQube server. The webhook must point at Jenkins
(`inventory/prod.yml` lists the Jenkins host as `34.1.221.121`), not at `localhost` or at another host.

**Investigation steps:**

1. SonarQube > Administration > Configuration > Webhooks. Check the URL. It should be
   `http://<jenkins-host>:<port>/sonarqube-webhook/`. Current value: `TODO`.
2. In the same screen, open **Recent deliveries** and read the error for the last failed call
   (connection refused, timeout, HTTP 403, HTTP 404). Result: `TODO`.
3. From the SonarQube VM, test reachability:
   `curl -v http://<jenkins-host>:<port>/sonarqube-webhook/`. Result: `TODO`.
4. Jenkins > Manage Jenkins > System > Jenkins URL. It must be a URL SonarQube can reach. Value: `TODO`.
5. Check the Jenkins SonarQube server entry (Manage Jenkins > System > SonarQube servers) for the
   server URL and the token. Value: `TODO`.

**Root cause:** `TODO`

**Fix:** `TODO` (for example, correct the webhook URL, open the firewall port, or fix Jenkins URL).

**Other fix made in the pipeline:** the old `timeout(time: 1, unit: 'MINUTES')` was too short. It is
now 5 minutes and sits in its own **Quality Gate** stage, so failures are easy to find.

**Note on the earlier article workaround:** adding a second build node fixed executor contention. That
is a different problem from a failed webhook delivery, so check Recent deliveries first.

**Evidence to capture:**

- [ ] Webhook list showing a green last delivery (SonarQube)
- [ ] Jenkins build where the Quality Gate stage passes
- [ ] Jenkins build where the Quality Gate fails and the **Build Release Bundle**, **Upload Artifact** and **Deploy** stages do not run

---

## 2. Quality gate must stop the pipeline when code fails

**How to demonstrate it:** the gate only runs on `develop`, `hotfix`, `release` or `main`. Use a
`hotfix/` branch (it does not deploy to staging) and push code that fails the gate. A good way to fail it
is to add a new class with no tests. New code with 0% coverage fails the default "Sonar way" gate.

Steps:

1. `git checkout -b hotfix/qg-fail-demo` then add `app/Services/Untested.php` with a method that has no tests.
2. Push. Record the build number: `TODO`. Confirm in the Jenkins log that the Quality Gate
   stage reports `FAILED` and the later stages are skipped.
3. Add tests that cover the new code (for example `tests/UntestedTest.php`). Push again and record
   the build where the gate passes: `TODO`.

**Note:** the gate's thresholds are set in SonarQube (Quality Gates). If the project does not fail with
the default gate, check the gate's conditions before changing the code.

**Evidence to capture:**

- [ ] Failed build with the Quality Gate stage in red and later stages skipped
- [ ] Passing build with the Quality Gate stage green
- [ ] SonarQube project page showing the coverage value on the new code

---

## 3. Code coverage vs code metrics

**Problem:** `sonar.php.coverage.reportPaths` pointed to `build/logs/phploc.csv`. PHPLOC is a
code-size tool. It records lines of code, classes and methods, and does not measure which lines the
tests run.

**Fix:**

- PHPUnit now writes coverage to `build/logs/clover.xml` (see `phpunit.xml`).
- The test stage installs Xdebug 2.9.8 (PHP 7.4 compatible) so coverage can be measured.
- `sonar-project.properties` points `sonar.php.coverage.reportPaths` at `clover.xml`.
- `sonar.php.tests.reportPath` points at `build/logs/junit.xml`.

**Evidence to capture:**

- [ ] `build/logs/clover.xml` archived from a Jenkins build (Artifacts tab)
- [ ] SonarQube showing a non-zero Coverage value for the project

---

## 4. Environment deployment (dev, staging, prod)

**Finding:** in the inventory files, `staging.yml` and `prod.yml` both list the `[todo]` group, but both
point to `77.113.254.151`. **Staging and production are the same server.** Also, `db_host` is hard-coded
to `77.113.83.112` in the playbook, so all environments share one database.

**Action required:** give each environment its own host IPs and its own database. Record the new
values here:

| Environment | Web host | Database host | Verified with |
|---|---|---|---|
| dev | `18.219.124.116` | `TODO` | `TODO` |
| staging | `TODO` | `TODO` | `TODO` |
| prod | `TODO` | `TODO` | `TODO` |

**Evidence to capture (for each environment):**

- [ ] `curl -I http://<host>/` returns `200 OK` (or a page that loads)
- [ ] The Ansible job log showing a successful run with the same `app_version` as the Jenkins build
- [ ] `readlink /var/www/todo` shows `/var/www/releases/<build number>`

---

## 5. Artifact promotion (the same build everywhere)

**Problem:** the playbook cloned `main` from GitHub, so it did not deploy the artifact the pipeline
tested and approved. The Jenkins `APP_VERSION` parameter was ignored.

**Fix:** the playbook now downloads `php-todo-<APP_VERSION>.zip` from Artifactory and refuses to run
without a version number. The PHP pipeline passes its build number to every deploy, so dev, staging and
prod get the same bytes.

**Promoting an existing build to another environment:** run the `ansible-job` manually with the
`inventory` you want and the build number in `APP_VERSION`. Example: `APP_VERSION=42`, `inventory=prod`.

**Evidence to capture:**

- [ ] Artifactory listing of `example-repo-local/php-todo/<build number>/`
- [ ] Ansible log showing `get_url` downloading that same file
- [ ] `sha256sum` of the zip in Artifactory and on the server, which must match

---

## 6. Branch management

**Problem:** the Checkout stage used `git branch: 'main'`, so every build (including feature and
release branches) tested `main`.

**Fix:** `checkout scm` builds the branch that started the run.

**Evidence to capture:**

- [ ] Jenkins log for a `release/...` or `hotfix/...` build showing that branch name in the checkout

---

## 7. Repository structure and documentation

- `vendor/` was committed to git. It is now ignored. Remove it from the index once:
  `git rm -r --cached vendor && git commit -m "Stop tracking vendor"`
- `.gitignore` now covers `.env`, `vendor/`, `build/`, `storage/` and `bootstrap/cache/*.php`.
- The default Laravel quickstart README was replaced (see `README.md`).
- Files still to review and remove if unused: `public/1.txt`, `ExcludeFiles`, `build.xml`
  (its `phpunit.xml.dist` target does not exist in this repo).

---

## Lessons learned

`TODO`: one or two sentences per problem, in your own words.
