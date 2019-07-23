# Instructions

The following document describes the necessary steps involved that full-node operators
must take in order to upgrade from `cosmoshub-2` to `cosmoshub-3`. The Cosmos team
will post an official updated genesis file, but it is recommended that validators
execute the following instructions in order to verify the resulting genesis file.

## Preliminary

Many changes have occurred to the Cosmos SDK and the Gaia application since the latest
major upgrade (`cosmoshub-2`). These changes notably consist of many new features,
protocol changes, and application structural changes that favor developer ergonomics
and application development.

First and foremost, the [Cosmos SDK](https://github.com/cosmos/cosmos-sdk/) and the
[Gaia](https://github.com/cosmos/gaia) application have been split into separate
repositories. This allows for both the Cosmos SDK and Gaia to evolve naturally
and independently. Thus, any future [releases](https://github.com/cosmos/gaia/releases)
of Gaia going forward, including this one, will be built and tagged from this
repository not the Cosmos SDK.

Since the Cosmos SDK and Gaia have now been split into separate repositories, their
versioning will also naturally diverge. In an attempt to decrease community confusion and strive for
semantic versioning, the [Cosmos SDK](https://github.com/cosmos/cosmos-sdk/) will continue
on its current versioning path (i.e. v0.36.x ) and the [Gaia](https://github.com/cosmos/gaia)
application will become v1.0.0. 

__[Gaia](https://github.com/cosmos/gaia) application v1.0.0 is
what full node operators will upgrade to and run in this next major upgrade__.

## Major Updates

TODO

## Risks

As a validator performing the upgrade procedure on your consensus nodes carries a heightened risk of double-signing and being slashed. The most important piece of this procedure is verifying your software version and genesis file hash before starting your validator and signing.

The riskiest thing a validator can do is discover that they made a mistake and repeat the upgrade procedure again during the network startup. If you discover a mistake in the process, the best thing to do wait for the network to start before correcting it. If they network is halted and you have started with a different genesis file than the expected one, seek advice from a Tendermint developer before resetting your validator.

## Upgrade Procedure

__Note__: It is assumed you are currently operating a full-node running v0.34.6+ of the _Cosmos SDK_.


- The version/commit hash of Gaia v1.0.0: TBD
- The upgrade height as agreed upon by governance: TBD

1. Verify you are currently running the correct version (v0.34.6+) of the _Cosmos SDK_:

```shell
$ gaiad version --long
cosmos-sdk: 0.34.6
git commit: 80234baf91a15dd9a7df8dca38677b66b8d148c1
vendor hash: f60176672270c09455c01e9d880079ba36130df4f5cd89df58b6701f50b13aad
build tags: netgo ledger
go version go1.12.2 linux/amd64
```

2. Export existing state from `cosmoshub-2` 

```shell
$ gaiad export --for-zero-height --height=<upgradeHeight> > cosmoshub_2_genesis_export.json
```

3. Verify the SHA256 of the (sorted) exported genesis file:

```shell
$ jq -S -c -M '' cosmoshub_2_genesis_export.json | shasum -a 256
TBD  cosmoshub_2_genesis_export.json
```

4. At this point you now have a valid exported genesis state! All further steps now require
v1.0.0 of [Gaia](https://github.com/cosmos/gaia).

```shell
git checkout v1.0.0; make install
```

5. Verify you are currently running the correct version (v1.0.0) of the _Gaia_:

```shell
$ gaiad version --long
cosmos-sdk: 1.0.0
git commit: TODO
vendor hash: TODO
build tags: netgo ledger
go version go1.12.2 linux/amd64
```

6. Migrate exported state from the current v0.34.6+ version to the new v1.0.0 version:

```shell
$ gaiad migrate v0.36 cosmoshub_2_genesis_export.json > genesis.json
```

7. Verify the SHA256 of the final genesis JSON:

```shell
$ sha256sum genesis.json
TODO  genesis.json
```

8. Reset state

```shell
$ gaiad unsafe-reset-all
```

9. Move the new `genesis.json` to your `.gaiad/config/` directory

10. Replace the `db_backend` on `.gaiad/config/config.toml` to:

```toml
db_backend = "goleveldb"
```
