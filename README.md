# summercat.com

## Publishing

Push to `master` to publish the site. The [Deploy workflow](.github/workflows/deploy.yml)
runs `make site` and uploads `build/` to the `summercat-www` Cloudflare Worker.
To redeploy without a new commit, select **Actions → Deploy → Run workflow**
and choose `master`.

## Local build

Run `make site` to copy the public files into `build/`. For a fresh build,
run `make clean` first. Add any new public files to the copy list in the
[Makefile](Makefile).

## Deployment credentials

Set these [repository secrets](https://github.com/horgh/summercat.com/settings/secrets/actions)
for GitHub Actions.

- `CLOUDFLARE_ACCOUNT_ID` is the ID of the account that owns the Worker.
- `CLOUDFLARE_API_TOKEN` is an account-owned API token with the
  [Workers Editor role](https://developers.cloudflare.com/workers/authorization/workers/)
  scoped to `summercat-www` and **Workers Routes → Write** scoped to
  the `summercat.com` zone.

Only the workflow's `deploy` job gets these secrets. The `build` job runs
`make site` on a different machine, so build tools cannot read the token.

[Wrangler](wrangler.toml) manages both `summercat.com` and
`www.summercat.com`. Both serve the site directly. The `workers.dev`
address and preview URLs are disabled.
