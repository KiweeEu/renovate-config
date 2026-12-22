# Kiwee Renovate preset for Shopware projects

Shared [Renovate](https://docs.renovatebot.com/) configuration for Kiwee's Shopware 6 projects.

- `store.shopware.com/swagplatformsecurity` (Shopware Security Plugin): PRs auto-merge after CI.
- `shopware/core`, `administration`, `storefront`, `elasticsearch` and the `reg.kiwee.eu/shopware/shopware-base` image tag (`ARG BASE_IMAGE_TAG` in the
  `Dockerfile`) are updated together in one PR (`renovate/shopware`):
  - patch releases (`6.7.17.0` → `6.7.17.1`) and base image rebuilds auto-merge;
  - minor releases (`6.7.16.x` → `6.7.17.0`) open a PR labelled `shopware-minor` for a developer;
  - major releases are disabled.
- These PRs are exempt from Renovate's open-PR and hourly limits.

## Using it

In the project's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    "github>KiweeEu/renovate-config",
    "github>KiweeEu/renovate-config:host-rules"
  ]
}
```

The project must:

- pin `shopware/core`, `shopware/administration`, `shopware/storefront` and `shopware/elasticsearch` to the same exact
  version in `composer.json` (e.g. `"6.7.17.1"`); ranges such as `^6.7` or `*` are skipped;
- run a required CI check that fails while the Shopware version in `composer.lock` differs from the version at the
  start of `BASE_IMAGE_TAG`, so a Shopware PR waits until its base image exists.

## Required Mend secrets

`host-rules.json` holds the credentials and is a separate preset on purpose: `default.json` references no secrets,
so it can be extended safely. A repository that extends `:host-rules` needs these secrets in the Mend Developer
Portal; if one is missing, Renovate rejects that repository's whole config:

- `SHOPWARE_PACKAGES_TOKEN` — the shop's own Composer token for `packages.shopware.com`; set it as a **repository**
  secret, never organisation-wide
- `DOCKER_REG_RENOVATE_USERNAME`, `DOCKER_REG_RENOVATE_TOKEN` — read access to `reg.kiwee.eu`

## Why this repository is public

Repositories in other GitHub organisations (client-owned) can only read the preset if it is public. It contains no
secret values, only `{{ secrets.… }}` references.
