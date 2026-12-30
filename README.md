# create-web-wordpress

A bootstrap script that scaffolds the `restless/web-wordpress` Composer project inside the current directory using Docker — no local PHP or Composer required.

## Prerequisites

- **Docker** — running before you execute the script
- **`~/.composer/auth.json`** — Composer credentials file (see below)

## Composer credentials

Create `~/.composer/auth.json` with credentials for every private host the project uses. All entries can coexist in the same file.

### Composer Token

Private `restless` packages are served from our self-hosted [composer.restless.org](https://composer.restless.org) repository. Composer authenticates with a token via http-basic.

1. Get the current token from the composer.restless.org dashboard
2. Add it to `~/.composer/auth.json`, using `token` as the username:

```json
{
  "http-basic": {
    "composer.restless.org": {
      "username": "token",
      "password": "YOUR_COMPOSER_TOKEN"
    }
  }
}
```

### Advanced Custom Fields PRO

ACF PRO requires http-basic credentials in `~/.composer/auth.json`. The password can be any site URL active on the license. Use `http://localhost` for development.

- [Installing ACF PRO with Composer](https://www.advancedcustomfields.com/resources/installing-acf-pro-with-composer/)

```json
{
  "http-basic": {
    "connect.advancedcustomfields.com": {
      "username": "${ACF_PRO_KEY}",
      "password": "http://localhost"
    }
  }
}
```

## Usage

Run from the empty directory that will become the project root:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/restless-org/create-web-wordpress/main/install)
```

### Optional: specify a PHP version

Pass the version as the first argument (default is `84`):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/restless-org/create-web-wordpress/main/install) 82
```

Supported versions: `80`, `81`, `82`, `83`, `84`

## What the script does

1. Checks that Docker is running
2. Loads `~/.composer/auth.json` into the container environment
3. Runs `composer create-project restless/web-wordpress` inside a `laravelsail/phpXX-composer` container
4. Runs `wp unicorn install` via a `wordpress:cli` container — generates a `.devcontainer` folder for VS Code Dev Containers
5. Runs `./vendor/bin/unicorn pull --ignore-buildable` and `./vendor/bin/unicorn build`
6. Fixes file ownership back to your local user

If step 3 or 4 fails, the script stops there. If step 5 fails, it still fixes the ownership, then lists the commands to run again and exits with an error.

## Starting the project

Once the script completes:

```bash
./vendor/bin/unicorn up
```

### Dev Containers

The script generates a `.devcontainer` folder. Open the project in VS Code and choose **Reopen in Container** to develop inside a pre-configured container environment.
