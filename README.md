# ETF2L package index

The ETF2L's package index for [smpkg](https://github.com/ETF2L/sm-pkg): the SourceMod plugins and extensions for
competitive TF2 that ETF2L curates. Every smpkg installation reads it as its default source, and the
[ETF2L game servers](https://github.com/ETF2L/gameserver) install their plugins from it.

[sources.yml](sources.yml) lists the repositories. The Index workflow turns their latest GitHub releases into
`index.json` and publishes it on the release [`index`](https://github.com/ETF2L/sm-pkg-index/releases/tag/index):

```
https://github.com/ETF2L/sm-pkg-index/releases/download/index/index.json
```

smpkg's [package-index.md](https://github.com/ETF2L/sm-pkg/blob/main/docs/package-index.md) describes the keys of
`sources.yml` and what the builder makes of a release, and
[formats.md](https://github.com/ETF2L/sm-pkg/blob/main/docs/formats.md#indexjson) describes `index.json`.

## Contents

- [The old address](#the-old-address)
- [How it updates](#how-it-updates)
- [Proposing a project](#proposing-a-project)
- [License](#license)

## The old address

The index used to be published by ETF2L/gameserver, at
`https://github.com/ETF2L/gameserver/releases/download/index/index.json`. smpkg v1.0.0 has that address built in,
and the server images and archives published before the move name it. ETF2L/gameserver still copies every new index
there, so these servers keep getting updates. Point `sources.d/etf2l.yml` at the new address to stop depending on
the copy.

## How it updates

A watcher outside GitHub notices when a repository of `sources.yml` publishes a release and starts the
[Index workflow](.github/workflows/index.yml). A push to `main` that changes `sources.yml` and a manual run start it
too. The workflow:

1. builds the index with the latest smpkg release, passing the published index as `--previous`, so a source that
   fails this time keeps its packages instead of disappearing from servers,
2. publishes it only when its content changed,
3. then starts the Update workflow of ETF2L/gameserver, which locks its images against the new index and copies it
   to the old address,
4. and fails the run when a source failed, so that someone notices.

Servers running smpkg see a new release at their next check, before any image is rebuilt.

A manual run on another branch than `main` builds the index but publishes nothing and starts nothing; the index is
an artifact of the run. Starting ETF2L/gameserver needs the repository secret `GAMESERVER_TOKEN`, a token with
Contents write access to ETF2L/gameserver.

## Proposing a project

`sources.yml` lists the plugins ETF2L's servers use, the extensions they need and ETF2L's own extensions. To
propose a project:

1. Add its repository to `sources.yml` in a checkout of this repository. smpkg's
   [package-index.md](https://github.com/ETF2L/sm-pkg/blob/main/docs/package-index.md#the-sources-file) describes
   the keys, and its section
   [Making a release that works well with smpkg](https://github.com/ETF2L/sm-pkg/blob/main/docs/package-index.md#making-a-release-that-works-well-with-smpkg)
   what a release needs.
2. Build the index locally with the `smpkg` program of an
   [smpkg release](https://github.com/ETF2L/sm-pkg/releases) and read the warnings:

   ```sh
   smpkg index build sources.yml --out index.json
   ```

3. Look at the new package: its files, where they go and its dependencies.

   ```sh
   jq '.packages["owner/name"]' index.json
   ```

4. Open a pull request. Once it is merged into `main`, the Index workflow rebuilds and publishes the index.

## License

GPL-3.0; see [LICENSE](LICENSE).
