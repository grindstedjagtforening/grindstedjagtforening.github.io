# Static site for Grindsted Jagtforening

This repo contains the main github pages for Grindsted Jagtforening

## Running locally

The Ruby version is set in `.tool-versions` (read by both [mise](https://mise.jdx.dev) and the GitHub Actions build).

```Shell
mise install
bundle install
bundle exec jekyll serve --livereload
```

## Notes

Using [minimal-mistakes-jekyll](https://mmistakes.github.io/minimal-mistakes/docs/configuration/)