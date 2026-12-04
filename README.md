# Elite Customs

[![Jekyll site CI](https://github.com/WalleNet/EliteCustoms/actions/workflows/jekyll-docker.yml/badge.svg)](https://github.com/WalleNet/EliteCustoms/actions/workflows/jekyll-docker.yml)

This repository contains the Elite Customs website, built with HTML, CSS, JavaScript, and Jekyll.

## Building locally

The site can be built with Docker:

```sh
docker run --rm \
  --volume "$PWD:/srv/jekyll" \
  --workdir /srv/jekyll \
  jekyll/builder:latest \
  /bin/bash -c "jekyll build --future --destination /srv/jekyll/_site"
```

The generated site is written to `_site/`.
