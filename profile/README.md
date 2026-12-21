# Breww OSS

We're the team behind [Breww](https://breww.com), a cloud-based brewery management platform used by breweries across the UK, Europe, US, Australia, Canada and the rest of the world to run production, sales, stock, distribution, and compliance in one place.

## Why this organisation exists

Like most software companies, we depend on a lot of open source. Some of the packages we rely on have gone quiet — no releases, no responses to issues, security fixes stuck in an open PR for months. Rather than quietly patching our own vendored copies and moving on, we'd rather:

- **Keep these projects alive and usable** for everyone who depends on them, not just us
- **Maintain them in the open**, with normal issues, PRs, and releases
- **Hand maintainership back** to the original authors if they ever want it, or merge upstream if development resumes

This org is where that maintenance work lives.

## What's here

Forks of open source packages (Python and npm, mostly) that we depend on in production and have taken on active maintenance of. Each repo README explains its relationship to the original upstream project, what's changed, and how to contribute.

## What's available

- 🌱 **[django-deferred-migrations](https://github.com/breww-oss/django-deferred-migrations)** - Build from the ground up by us. Deploy-safe Django migrations for PostgreSQL. Destructive schema changes (dropping a column or table, tightening a column to NOT NULL, reshaping a column) ship in one pull request and one deploy, and old code keeps working while the new release rolls out.
- 🍴 **[django-opensearchpy](https://github.com/breww-oss/django-opensearchpy)** - Forked upon django-elasticsearch-dsl, with bug fixes, HA improvements and targeting OpenSearch instead of Elasticsearch.

## Contributing

Issues and PRs are welcome on any repo in this org. Check the individual repo's README and CONTRIBUTING notes for specifics, since each project may have its own conventions inherited from upstream.

## Questions

Open an issue on the relevant repo.

## Find out more about Breww

If you're interested to find out more about our software for breweries (and other beverage producers), please visit [breww.com](https://breww.com).

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://breww-assets.fra1.cdn.digitaloceanspaces.com/logos/logo-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://breww-assets.fra1.cdn.digitaloceanspaces.com/logos/logo-dark.svg">
  <img alt="Breww logo" src="https://breww-assets.fra1.cdn.digitaloceanspaces.com/logos/logo-dark.svg">
</picture>
