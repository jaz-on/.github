# .github

Default community health files for repositories owned by [jaz-on](https://github.com/jaz-on). A repository with its own file of the same type uses its own.

- [Issue forms](.github/ISSUE_TEMPLATE/) and [pull request template](.github/pull_request_template.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Funding](.github/FUNDING.yml)

To copy into each repository:

- [Release notes categories](templates/release.yml), as `.github/release.yml`

Reusable workflows:

- [PHP CI](.github/workflows/php-ci.yml): PHPStan and PHPUnit for WordPress plugins and themes
- [WordPress plugin zip](.github/workflows/wp-plugin-zip.yml): builds the plugin zip and attaches it to the release
