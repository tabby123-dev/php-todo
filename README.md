# php-todo

A simple task-list web app built on Laravel 5.2 (PHP 7.4, MySQL). It lets you add
tasks and delete them from a single dashboard page.

## Architecture

| Layer | Technology |
|---|---|
| Application | PHP 7.4, Laravel 5.2 (`app/`, `routes.php`, Blade views in `resources/views/`) |
| Database | MySQL (`tasks` table, see `database/migrations/`) |
| Web server | Nginx + PHP-FPM 7.4 |
| CI | Jenkins (`Jenkinsfile`) |
| Code quality | SonarQube (`sonar-project.properties`), PHPLOC, PHPUnit coverage |
| Artifacts | JFrog Artifactory (`example-repo-local/php-todo/<build number>/`) |
| Deployment | Ansible, run by the `ansible-job` Jenkins job (separate repository) |

## Local setup

Requirements: PHP 7.4 with `zip` and `pdo_mysql` extensions, Composer, MySQL.

```bash
git clone https://github.com/tabby123-dev/php-todo.git
cd php-todo
composer install          # vendor/ is not in git, so this step is required
cp .env.sample .env       # then set DB_HOST, DB_DATABASE, DB_USERNAME, DB_PASSWORD
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
```

## Running the tests

Tests need the database configured in `.env`.

```bash
./vendor/bin/phpunit
```

PHPUnit writes three reports to `build/logs/`:

- `clover.xml`: line coverage. Needs Xdebug or PCOV enabled.
- `junit.xml`: test results.

SonarQube reads both files.

PHPLOC (`build/logs/phploc.csv`) measures code size and structure. It is not test coverage.

## CI/CD pipeline

Each stage runs in the order below. The branch that triggered the build decides which stages run.

1. **Checkout SCM**: checks out the branch that started the build.
2. **Prepare Dependencies**: installs Composer dependencies and runs migrations and seeds against the configured database.
3. **Execute Unit tests**: runs PHPUnit and publishes results.
4. **Publish Analysis**: runs PHPLOC and publishes trend graphs.
5. **SonarQube Analysis** and **Quality Gate** (`develop`, `hotfix`, `release`, `main` only): the pipeline **stops here** if the quality gate fails, so a failing build is never packaged or deployed.
6. **Build Release Bundle**: runs `composer install --no-dev` and zips the app. The zip excludes `.env`, tests, `build/`, and `storage/`.
7. **Upload Artifact to Artifactory**: uploads `php-todo-<build number>.zip`.
8. **Deploy**: starts the `ansible-job` Jenkins job with the same `APP_VERSION` (the build number).
   - Every build deploys to `dev`.
   - `release.*` branches also deploy to `staging`.
   - Production is **not** deployed by the pipeline. Promote a build that passed staging by running `ansible-job` with `inventory=prod` and `APP_VERSION=<build number>`. The job still needs manual approval.

## Deployment model

Servers receive the versioned zip from Artifactory and never run `git clone` or
`composer install`. The zip is unpacked into `/var/www/releases/<version>`, and
`/var/www/todo` is a symlink to the active release. Secrets live in
`/var/www/shared/.env`, which persists between releases.

## Repository hygiene

- Commit `composer.lock`, but not `vendor/`.
- Never commit `.env`.
- Troubleshooting notes and evidence are in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).
