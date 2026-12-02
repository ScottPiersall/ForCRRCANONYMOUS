# Uploading the anonymous review package

Upload only the contents of this directory, or the unified ZIP created from it. Do not upload its parent directory: local build tools and `PRIVATE_SOURCE_MAP.json` contain identifying provenance.

Use an account and repository name that do not identify the authors. GitHub exposes repository ownership and commit metadata; file anonymization alone cannot hide a named account. Check the target venue's review policy when choosing the hosting account. No repository or external upload has been created by this packaging task.

For a new repository, run these commands inside a copy of this directory:

```bash
git init
git config user.name "Anonymous Authors"
git config user.email "anonymous@example.invalid"
git add .
git commit -m "Add anonymous reproducibility package"
git branch -M main
git remote add origin <ANONYMOUS_REPOSITORY_URL>
git push -u origin main
```

The angle-bracket URL is a placeholder: replace it with the intended repository URL. This starts a new history rather than carrying identifying historical commits into the review repository. Keep the supplied `.gitattributes` so hashes remain stable across platforms.

After cloning or downloading, run `python verify.py`. The adjacent ZIP checksum authenticates the archive; the internal manifest authenticates its extracted contents. Validation output directories and virtual environments are ignored by Git.
