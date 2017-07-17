### `pixset_derive`
* Move `CHANGELOG` unreleased to new version heading
* Commit:

```
$ git commit -m "chore(release): release X.X.X"
```

* `cargo release`

### `pixset`

* Update `pixset` `Cargo.toml` `pixset_derive` dependency to point to newly released version
* Move `CHANGELOG` unreleased to new version heading
* Commit:

```
$ git commit -m "chore(release): release X.X.X"
```

* `cargo release`
* Update `pixset` `Cargo.toml` `pixset_derive` dependency to point to the new `pre` version
* Commit:

```
$ git commit -m "chore(deps): point to X.X.X-pre"
```