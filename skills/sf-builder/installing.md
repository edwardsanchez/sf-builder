# Install the symbol

Read this after a review exits 0.

## Extend locally in an app

Run native review from your drawing workspace, then install only the requested cuts. For example, with `work/orchard/orchard.pear.toml` use the following commands.

```sh
sfbuilder review orchard.pear --recipes work/orchard --steps 8 --native --decisions work/orchard/decisions.json || exit $?
sfbuilder install --assets "/path/to/MyApp/Assets.xcassets" work/build/work/orchard/svg/orchard.pear.svg work/build/work/orchard/svg/orchard.pear.fill.svg
```

Inspect the review before installing. Follow the [local Swift example](https://sfgiant.app/docs/#extend-locally). Extend `SFSymbolExpression where Self == SFName` in the client target. Use `SFAsset` for one symbol set and `SFAssetPair` for an outline and explicit fill. Use the actual bundle and a unique Swift member name. Verify the catalog belongs to the target, compile the app and compare both cuts where available, a live badge, slash and inset at text sizes. Report the client files and results. Leave SF Giant sources, package assets, generated catalogs and semantics untouched.
