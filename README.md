# bailey168.github.io

Source for my personal academic website, **https://bailey168.github.io**.

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) template (MIT licensed, see `LICENSE`). It's deployed automatically to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

Preview locally with Docker:

```bash
docker run --rm -p 8080:8080 -v "$PWD":/srv/site -w /srv/site ruby:3.3.5 \
  bash -c 'bundle install && bundle exec jekyll serve --host 0.0.0.0 --port 8080 --force_polling'
```

Then open http://localhost:8080
