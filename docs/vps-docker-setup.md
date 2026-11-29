# Hostinger VPS deploy with Docker

The live site runs as Docker containers on a Hostinger VPS. A merge to `main` builds the WordPress
image and asks Hostinger to deploy it, using Hostinger's official action
[`hostinger/deploy-on-vps`](https://github.com/marketplace/actions/deploy-on-hostinger-vps).

## How a deploy works

1. **build-image** (GitHub Actions): builds `deploy/Dockerfile`, using `wordpress/` as the build context. The image is the official
   WordPress 6 image with the theme, plugins and uploads from `wordpress/wp-content` added. It is
   pushed to `ghcr.io/kingkong0905/tnt-private-boxing-wordpress`, tagged with the commit SHA and
   `latest`.
2. **deploy** (GitHub Actions): calls `hostinger/deploy-on-vps@v2`. The action sends Hostinger a
   link to `deploy/docker-compose.yml` at that commit, plus three environment variables: the two
   database passwords and the image tag (the commit SHA). Hostinger then runs the compose file on
   the VPS.
3. **Containers:** the compose file starts MariaDB and WordPress. Uploads live in a named volume, so
   they survive new image builds.

The action only confirms that Hostinger accepted the request. The containers start afterwards. The
image is about 1.2 GB, so the first pull can take several minutes.

Files that the image does not include, and that WordPress writes at runtime, are lost when the
container is replaced. Plugins and themes installed from wp-admin are in this group. Add them to
`wordpress/wp-content` in the repository instead.

## Setup

**1. Check the VPS.** In hPanel, confirm that the VPS was created from Hostinger's **Docker** template
(Docker Manager). The action calls the API path `/api/vps/v1/virtual-machines/<id>/docker`, which
suggests it needs that kind of VPS. The Hostinger guide does not say whether a plain Ubuntu VPS with
Docker installed by hand works. Confirm this with Hostinger before you rely on the deploy.

**2. Create the Hostinger API key.** In hPanel, open the API section and create a key. Save it as the
GitHub secret `HOSTINGER_API_KEY`.

**3. Get the VM ID.** It is in the VPS overview URL, or in the default hostname. For example,
`srv123456.hstgr.cloud` has the ID `123456`. Save it as the GitHub variable `HOSTINGER_VM_ID`.

**4. Create the database passwords.** Run `openssl rand -hex 16` twice. Save the results as the GitHub
secrets `DB_PASSWORD` and `DB_ROOT_PASSWORD`. GitHub does not show secret values again, so keep a copy
in a password manager. The first deploy creates the database with these values. Changing the secrets
later does not change an existing database.

Set the secrets and variables with the GitHub CLI from the repository folder:

```sh
gh secret set HOSTINGER_API_KEY
gh secret set DB_PASSWORD --body "$(openssl rand -hex 16)"
gh secret set DB_ROOT_PASSWORD --body "$(openssl rand -hex 16)"
gh variable set HOSTINGER_VM_ID --body "123456"
```

`gh secret set HOSTINGER_API_KEY` reads the key from the prompt, so it stays out of your shell
history.

**5. Let Hostinger read the repository.** The repository is private, and the action only passes
Hostinger a link to `deploy/docker-compose.yml`. Hostinger must be able to read that file. The
Hostinger guide for private repositories is linked from the
[Marketplace listing](https://github.com/marketplace/actions/deploy-on-hostinger-vps). Check the
current setup there, because this repository does not configure that access.

**6. Let Hostinger pull the image.** The image is pushed to GitHub Container Registry, where a new
package is private. Hostinger needs one of these to pull it:

- make the package public (**GitHub > Packages > tnt-private-boxing-wordpress > Package settings**).
  The theme code would then be public, but the content is already visible on the site.
- give Hostinger registry credentials for `ghcr.io`, if its Docker Manager supports that.

**7. Run the first deploy.** Push or merge to `main`, or open **Actions > Deploy to Hostinger > Run
workflow** and choose `main`. The `build-image` job must succeed before `deploy` runs.

**8. Finish WordPress.** Once the site answers, open the site in a browser and complete the install.
Then follow steps 7 to 9 in the [README](../README.md#a-ubuntu-server): activate the theme, check the
Primary menu, and save the permalinks.

## Day-to-day

- **Deploy:** merge to `main`. Every merge builds a new image and deploys it.
- **Roll back:** the workflow always deploys the commit at the tip of `main`. To roll back, revert the
  commit on `main`, which triggers a new deploy. Running an older commit from the Actions tab is not
  supported.
- **Logs and status:** check the Hostinger panel for the containers. The Hostinger guide does not
  describe a log command.
- **Backups:** back up the uploads and the database. Both are Docker volumes on the VPS, so use the
  Hostinger panel or ask Hostinger what backup options the Docker Manager offers.

## Open points to confirm with Hostinger

These are not verified. Check them before relying on the deploy:

- The VPS must come from the Docker template (step 1).
- Hostinger must be able to read `deploy/docker-compose.yml` from this private repository (step 5).
- Hostinger must be able to pull the GHCR image (step 6).
- Hostinger must pass the `environment-variables` input to the compose file, so that `${DB_PASSWORD}`
  and `${WP_IMAGE_TAG}` are set when the file is read.
- The compose file publishes container port `80` on the VPS. Confirm which port and domain Hostinger
  routes to the site, and whether Hostinger terminates HTTPS. If it does, the site may need
  `WORDPRESS_CONFIG_EXTRA` to recognise HTTPS.
- Whether a redeploy keeps the existing named volumes (`db_data` and `uploads`). If it recreates them,
  the database and uploads would be lost.

## Local test that was run

The image was built locally with the same Dockerfile, and `deploy/docker-compose.yml` was run with
Docker on a Mac. The containers started, the theme and 209 uploads were inside the image, `www-data`
could write to uploads, and the installer page returned HTTP 200. Hostinger's side of the deploy has
not been tested, because it needs a real VPS and the API key.

## Local development

Local development does not use this path. `wordpress/docker-compose.yml` mounts `wordpress/wp-content`
from the working copy, so theme edits show up without rebuilding. See [README.md](../README.md#b-local-with-docker).
