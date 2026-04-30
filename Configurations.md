As our community transitions from Chamilo 1 to Chamilo 2, there might be a bit of confusion as to where configurations that were usually found in Chamilo 1 will be in Chamilo 2. And it's not super easy, because Chamilo 2 is still considered a "work in progress" as to what we want to achieve. But here is a little guide to help you get sorted out.

## Configuration through the web

Whatever was there in the "Platform settings" in Chamilo 1 will still be there in Chamilo 2.

Also, a lot (almost all of it) of what was in app/config/configuration.php in Chamilo 1 will now be in the "Platform settings" in Chamilo 2, making it easier to configure.

As such, settings that were in app/config/configuration.php and that required database changes have been added to Chamilo 2 *with their database changes already executed*. That means that no additional database change will be needed to enable a feature in Chamilo 2 (at least for the features that existed in Chamilo 1). Definitely easier to manage.

Some settings, however, have been kept away from the web interface and inside configuration *files*. This is usually when the corresponding settings have some kind of security risk bound to them, or when adding them to the interface would have changed the level of access necessary for some critical feature.

For example, settings bound to the limits of users/courses/sessions that can be created on a portal have remained in files.
Database settings (username/password/port/host) have also been kept in a file.

## config/settings_overrides.yaml

The `config/settings_overrides.yaml` file lets you override any platform setting — those normally managed through the web interface at `/admin/settings/{namespace}` — directly from a configuration file, without touching the database. Overrides defined here take unconditional precedence over whatever value is stored in the database, and cannot be changed from the admin interface while the override is in place.

The file is created from `config/settings_overrides.dist.yaml` as a template. It is **not** tracked by version control, so it must be created manually on each installation when overrides are needed.

### Structure

```yaml
parameters:
    settings_overrides:
        default:                          # Applied to every access URL that has no specific entry below
            skill.allow_skills_tool: 'false'
            skill.openbadges_backpack: 'http://localhost:8080/openbadges/backpack'

        1:                                # Applied only to the access URL whose database ID is 1
            skill.allow_skills_tool: 'true'
```

The keys under `settings_overrides` are:

| Key         | Meaning                                                     |
|-------------|-------------------------------------------------------------|
| `default`   | Applies to every access URL that has no more specific entry |
| `1`, `2`, … | Applies only to the access URL with that database ID        |

Each setting key uses the `category.variable` format — the same namespace and variable name visible in the admin interface URL (`/admin/settings/skill` → category `skill`, variable `allow_skills_tool`).

Values must always be **strings** (use `'true'`/`'false'` for booleans).

### Resolution order

When `SettingsManager::getSetting()` is called, overrides are checked **before** any database query:

1. **URL-specific entry** — if the current access URL has an entry for the setting, that value is returned immediately.
2. **`default` entry** — used as a fallback when no URL-specific entry exists.
3. **Database value** — only reached when no override is present in the file at all.

Using the example above, the effective result would be:
- Access URL 1 → `skill.allow_skills_tool = 'true'` (URL-specific entry wins)
- Any other URL → `skill.allow_skills_tool = 'false'` (falls back to `default`)

### When to use

- **Lock a setting** so it cannot be changed from the web interface, regardless of what is saved in the database.
- **Different values per access URL** in a multi-URL installation, without database changes.

## config/configuration.php

So you will still find config/configuration.php (instead of app/config/configuration.php) in Chamilo 2. Only that it's been stripped off most of its content.

This file contains a few settings that have some critical meaning (see end of previous section).

## .env

The `.env` file is created on installation (or upgrade) of Chamilo 2.0. It is created using `.env.dist` as a template, and it gets filled with, between other stuff:
 - database credentials
 - operating environment ('prod', 'test' or 'dev')
 - locale
 - API keys
 - mail configuration
 - CORS rules

However, the .env is not "interpreted" directly by the Symfony components of Chamilo 2. Instead, the contents are declared as environment variables which are later used to fill the real configuration files in config/packages/

## config/packages/ YAML files

The config/packages/ directory contains a series of .yaml files which are interpreted by the different components of Symfony.

If the files directly located in config/packages/ can be used as "default", Symfony will prioritize files that are located in the subfolder that matches your operating environment.

For example, if `APP_ENV` was set to `'dev'` in `.env`, then Symfony will first look for its `.yaml` configuration files in `config/packages/dev/`. 

This can lead to a high level of confusion, in particular if you change operating environments.

So for example, the mail sending configuration is located in a file called `mailer.yaml`. 
If you are in `dev` mode, Symfony (inside Chamilo 2) will first look for `config/packages/dev/mailer.yaml`. 
If it is *not* found there, it will look for `config/packages/mailer.yaml`.

One additional tricky bit: this mailer.yaml can use a hardcoded configuration, for example:
```
framework:
    mailer:
        dsn: 'null://null'
```
(to avoid sending mails whatsoever in this development context) or it could use environment variables defined in `.env`, for example:
```
framework:
    mailer:
        dsn: '%env(MAILER_DSN)%'
```
In this case, you would find, in `.env` something like:

```
MAILER_DSN=sendmail://default
```

It is important to understand that, in a "production" environment, all settings should naturally be based on what can be found in `.env`. Other settings in config/packages/ should be considered fixed or only to be changed in case of a change in operating environment.

### Logging

The format, level of details and location where logs are written is configured in the config/packages/monolog.yaml file.

We use the default configuration of Symfony here, so you should refer to the [monolog configuration documentation](https://symfony.com/doc/6.4/logging.html#handlers-writing-logs-to-different-locations) for more details.

As explained in the installation guide for installations under IIS, this file needs to be modified for the IIS production environment so that the default logs are not written to `php://stderr` but rather to a log file.