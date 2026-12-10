# Pierluigi Cassotti - academic website

Jekyll website deployed using GitHub Pages and GitHub Actions.

## Deployment

Commit the updated files to `main`. In Settings > Pages, select GitHub Actions as the source. Open Actions > Deploy Jekyll site to Pages to inspect the build or run it manually.

## Local development

Use Ruby 3.3 and Bundler. Run `bundle install`, then `bundle exec jekyll serve`. For a production build, run `JEKYLL_ENV=production bundle exec jekyll build`.

## Publications

The Update Publications workflow runs weekly (Sunday at 00:00 UTC) or manually from the Actions tab on main. It retrieves DBLP data using `fetch_publications.py`. A successful workflow triggers a Pages build, even when the publication file did not change. Repository permissions must allow the publication workflow to commit to main.

## Maintenance changes

- Pin both workflows to Ubuntu 24.04.
- Use ruby/setup-ruby v1 and Ruby 3.3 instead of the obsolete pinned action and Ruby 3.1.
- Use Python 3.12 and setup-python v5 for publication updates.
- Build the latest main branch after a successful publication workflow.
- Preserve the existing GitHub Pages gem constraints and all website content.

The workflows were checked for YAML syntax, but a full Jekyll build and live deployment must be verified on GitHub Actions.
