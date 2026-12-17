# Contributing

This repository contains the Implio documentation site, built with [Hugo](https://gohugo.io) and the [Hextra](https://imfing.github.io/hextra/) theme. The API reference is rendered from the OpenAPI spec with Scalar.

## Local preview

Install Hugo 0.157.0 (extended), then run the following from the repository root:

```sh
hugo server --baseURL http://localhost:1313/
```

The `--baseURL` flag is needed because `hugo.yaml` sets the production URL.

## Editing content

- Pages are Markdown files under `content/`.
- Use `/docs/...` absolute paths for internal links.
- Preview your changes locally before opening a pull request.

## Updating the API reference

The API reference is generated from `besedo-global-services-ab-implio-api.v1.yml`. Update that file to change the API reference.

Do not rename the file without also updating `amplify.yml` and `layouts/api/list.html`.

## Build and deploy

The site is hosted on AWS Amplify at `help.besedo.com`. Amplify builds from `amplify.yml`, which:

1. Downloads Hugo 0.157.0.
2. Copies the OpenAPI spec into `static/openapi/`.
3. Runs `hugo --gc --minify` and publishes `public/`.

Pushing to the repository triggers a new build.

`public/`, `resources/`, and the generated `static/openapi/` copy are not committed.
