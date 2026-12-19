# AGENTS.md

Tny Signature is a maintained WordPress plugin. Keep quality/tooling work separate from unrelated runtime refactors.

## Critical: nothing from a local machine goes public

Treat everything on GitHub as public: PR and issue titles and bodies, comments, reviews, commit
messages, branch names, release notes, source, and docs. Editing a post doesn't remove the old text.

- **Never include** a real path from your machine (`/Users/...`, `/home/<name>/...`, `C:\...`,
  `file://...`, a worktree, or a temporary folder), a computer or login name (GitHub usernames are
  fine), a local site's name or URL (plain `localhost` is fine), or a link that only opens on one
  machine (`t3-thread://...`). This includes pasted commands, test output, and screenshots.
- **Write instead** a path inside the repository, or `/path/to/tnySignature` if it has to be absolute.
  To link to a file, use its full `https://github.com/...` address at a commit.
- **Check before you commit or post.** Search the exact text for your home folder, login name, and
  local site names, then run this on it:

  ```sh
  grep -nE '/Users/|/home/|file://|t3-thread:|Local( |%20)Sites|/private/tmp|/var/folders|[A-Za-z]:\\|\.local([^[:alnum:]_-]|$)'
  ```

  Don't go ahead until every match is gone or is a made-up example. Reviewers check the PR's title,
  body, comments, and commit messages as well as the diff.
- **If something is already public,** edit the post, or fix the file in a new commit. Never rewrite
  pushed history. Then tell the owner. Pass this rule on to every agent you brief.

## Required verification

- Install PHP dependencies from `composer.lock` and Node dependencies from `pnpm-lock.yaml`.
- Run `composer check` and `pnpm check` for every maintained change.
- `composer analyze` is the blocking full-source PHPStan level-5 gate. Keep the WordPress extension and PHP 8.1 target documented in `README.md`; do not reintroduce broad baselines or action-return exceptions.
- `composer test:integration` is the WordPress-backed product-behavior lane and must remain in terminal `quality`; quality-tool regression tests do not substitute for it.
- Keep generated `assets/dist` synchronized with `assets/src`; `pnpm check:generated` is the authoritative reproducibility check.
- Preserve the declared WordPress 5.3 and PHP 8.1 compatibility floors unless a product decision changes them explicitly.
- Pull-request CI must validate the exact reviewed head and retain a terminal `quality` result.

## Shared quality ancestry

- PHP inherits the organisation `RANWordPressPlugin` PHPCS baseline; repository prefixes, documentation rules and justified exceptions stay local.
- Frontend lint/format configuration inherits `@rocketsarenostalgic/quality-config`; TinyMCE/WordPress runtime globals and source/build globs stay local.
- Reusable workflows and shared configuration dependencies must remain pinned through immutable workflow revisions or tracked dependency locks.

## Merge boundary

Independent review is required against the exact pull-request head after CI is green. Resolve or explicitly disposition every review finding. Merging remains an owner decision even when repository settings permit it.

## External AI agent prohibition

Do not invoke, delegate work to, tag, enable, or otherwise use Blacksmith [code]smith, `@codesmith-bot`, Blacksmith Autofix, CI Tuning, Testbox agents, or any other Blacksmith AI/agent feature.

Blacksmith may be used only as infrastructure for ordinary GitHub Actions runners when a workflow explicitly selects a Blacksmith runner.
