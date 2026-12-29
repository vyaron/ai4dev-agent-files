# Dependencies

Applies to `package.json` and any other dependency manifest.

- Do not add a package without asking first and stating why it is needed.
- Prefer, in order: the platform (`Intl`, `fetch`, `crypto`, `URL`), a package already
  installed, then a new package.
- A new package must be maintained, widely used, and MIT/Apache/BSD/ISC licensed.
- Pin exact versions and commit the lockfile together with the manifest change.
- Never remove or upgrade a package as a side effect of another task.
