### `pixset_derive`
1. Move `CHANGELOG` unreleased to new version heading
1. Commit:

```
$ git commit -m "chore(release): release X.X.X"
```

1. `cargo release`

### `pixset`

1. Update `pixset` `Cargo.toml` `pixset_derive` dependency to point to newly released version
1. Move `CHANGELOG` unreleased to new version heading
1. Commit:

```
$ git commit -m "chore(release): release X.X.X"
```