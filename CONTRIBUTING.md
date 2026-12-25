# Contributing to Prepify

Thanks for helping improve Prepify! This guide keeps contributions quick to review.

## Setup

```bash
git clone https://github.com/Mahmoud-ABDALKream/prepify.git
cd prepify
npm ci
cp .env.example .env   # fill in your Supabase / database values
npm run dev
```

## Workflow

1. Open an issue first for anything bigger than a small fix.
2. Branch from `main` using a descriptive name: `fix/quiz-timer`, `feat/leaderboard-filter`.
3. Keep each PR focused on one change.
4. Before pushing, make sure these pass:

   ```bash
   npx tsc --noEmit
   npm run build
   ```

5. Open a PR describing what changed and why. Add screenshots for UI changes.

## Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `build:`, `refactor:`.

## Dependencies

Dependabot opens update PRs. Patch updates are merged after a successful build. Major updates are tested on a separate branch first and are merged only if the build passes.

## Adding exam questions

Questions live in the Supabase-backed question bank. Check the existing format for a subject before adding new ones, and double-check answers for correctness.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
