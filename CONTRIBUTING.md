# Contributing

Thanks for helping! Bug reports, ideas and pull requests are welcome.

## Never share real chats

Do **not** attach exports, screenshots, logs or databases from real chats to issues or pull requests — not
even "just one message". Reproduce problems with the synthetic demo archive instead:

```sh
dotnet run --project src/DemoArchive -- ./demo-archive
```

If a bug only shows with your data, describe the *shape* (field names, types, counts), not the content.

## Development

- .NET 10 SDK and Node.js 22+.
- `dotnet test` runs the backend tests; `npm test` in `src/web` the UI tests; `npx playwright test` the
  end-to-end tests against a demo archive.
- `dotnet run --project src/Explorer -- ./demo-archive` starts the explorer on the demo data.
- Screenshots come only from the scripted showcase archive (`src/DemoArchive --showcase`): change the script in
  `src/DemoArchive/ShowcaseArchiveWriter.cs` or `src/web/screenshots/readme.spec.ts`, then run
  `npm run screenshots` in `src/web` (macOS or Linux shell; the pictures in the repo are taken on macOS, whose
  emoji font they show) and compress the PNGs (e.g. `pngquant --quality 80-95 --ext .png --force`).

## Releasing (maintainer)

- Land everything on `main` first, then tag the tip of `main` (the commit your last pull request landed as)
  and push the tag:

  ```sh
  git fetch origin && git tag -a v0.2.0 -m "v0.2.0" origin/main && git push origin v0.2.0
  ```

  A tag workflow runs the workflow file *as it is at the tagged commit*, so a tag on an older commit also runs
  the older `release.yml`.
- The version comes from the tag alone (`v0.2.0` → `0.2.0`, checked against semver). A tag with a hyphen
  (`v0.2.0-rc.1`) becomes a pre-release.
- The workflow tests, builds every platform, writes `SHA256SUMS` with its Sigstore bundle and creates the
  GitHub release, whose notes GitHub generates from the pull request titles.
- In the last pull request before the tag, rename `## [Unreleased]` in `CHANGELOG.md` to
  `## [0.2.0] - YYYY-MM-DD` and start a new empty `## [Unreleased]` above it.
- `npm run screenshots` also renders the social preview, `docs/brand/social-preview.png` (the card shown when
  the repo link is shared); compress it like the other pictures. GitHub has no API to set the social preview,
  so upload the file by hand under Settings → General → Social preview whenever it changes.

## Pull requests

- One topic per pull request, with tests.
- Keep the privacy rules in the README intact: no network calls, no writes into the archive, no chat content
  in logs.
- By contributing you agree that your contribution is licensed under the MIT License.
