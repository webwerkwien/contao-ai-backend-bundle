# Contributing

Thank you for your interest in contao-ai-backend-bundle.

## Reporting a bug or suggesting a change

Open an [issue](https://github.com/webwerkwien/contao-ai-backend-bundle/issues/new/choose). For a bug,
please include the Contao and PHP versions, the versions of this package and of contao-ai-core-bundle, the AI
provider and the steps that lead to the problem.

Do not report security issues in a public issue. Use [private vulnerability
reporting](https://github.com/webwerkwien/contao-ai-backend-bundle/security/advisories/new) instead.

## Pull requests

Pull requests are welcome **after we have agreed on the change in an issue**:

1. Open an issue that describes the problem and the change you have in mind.
2. Wait until the issue carries the label `pr welcome`. We may also answer that we will make the change ourselves or
   that we would solve it differently.
3. Open the pull request and refer to the issue (`Fixes #123`).

Pull requests without such an issue are closed with a short note, so that nobody does work that cannot be merged.

## What a contribution needs

- PHP and Contao versions as required in `composer.json`; `declare(strict_types=1)` in every file
- Rights come from Contao: a tool that reads or writes records asks Contao's voters and field rights, as the back
  end does; no allow-list of its own
- Everything a user sees is German and English, through the language files in `contao/languages/`
- For a bug fix, a test that fails without the fix; tests for every change. The gate must be green:

  ```bash
  composer ci   # PHPStan, then PHPUnit
  ```

  Node.js is needed for the test of the chat page's Markdown renderer; without it that test is skipped.
- Code, comments and commit messages in English; neutral example data (`example.com`), nothing from real sites
- A short note in the pull request on what changes for users of the package; the CHANGELOG entry is written at
  release

## Licence

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE) of this project.
