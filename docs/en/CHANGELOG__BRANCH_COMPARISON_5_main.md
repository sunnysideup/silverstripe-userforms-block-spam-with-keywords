# Breaking changes: 5 -> main

Compared: `5` (f0b69ec) -> `main` (d92c028), generated 2026-12-07.

## Summary

The module now requires `silverstripe/userforms` ^7 and `silverstripe/framework` ^6.3.10, so sites still on userforms 6 cannot switch.

## Breaking changes

### Configuration

- `_config/config.yml` still maps the Injector service `SilverStripe\UserForms\Form\UserFormsRequiredFields` to `UserFormValidatorExtension`. The class now extends `UserFormsRequiredFieldsValidator`, which is the class name used in userforms 7. If userforms 7 no longer has a `UserFormsRequiredFields` service, this override may not take effect and the keyword spam check may stop running. (unconfirmed) Fix: check that the service name in the Injector config matches what userforms 7 uses, and update it if it does not.

### Composer

- `silverstripe/userforms` constraint raised from `^6.0` to `^7`. Fix: upgrade userforms before switching.
- New explicit requirement `silverstripe/framework` `^6.3.10`. Fix: make sure the site is on framework 6.3.10 or later.
- Dev requirements removed: `sunnysideup/sswebpack_engine_only`, `silverleague/ideannotator`, `phpunit/phpunit`, `squizlabs/php_codesniffer`, `silverstripe/standards` and `phpstan/extension-installer`. Fix: only matters if you ran this module's tests or linters from its own checkout. Require them in your own project if you need them.
