# POCSAG Profiles

POCSAG Profiles stores paging frequencies by county. A receiver can use the profiles to build a frequency list without entering each frequency by hand.

Profiles are grouped by state and county. Each profile lists frequencies in MHz.

## Use a profile

1. Open `index.json` to find a state index.
2. Open the state index named by the `path` field.
3. Open a county file named by its `path` field.
4. Read the profile's `frequencies_mhz` field.
5. Test each frequency with your receiver before treating it as confirmed.

The BRG receiver page can load the index and county files when its GitHub raw repository base points to this repository's `main` branch.

## Profile format

Each county file uses schema 1 and contains one profile in its `profiles` object. A profile has a label and a list of frequencies in MHz.

The root index lists state codes and paths to state indexes. Each state index lists county labels and paths to county files. Paths are relative to the repository root.

Readers can ignore fields they do not use. Add optional fields without changing existing fields. If a change makes the format incompatible, use a new schema version and update readers to support it.

## Add a county

1. Add a county JSON file to its state directory under `US/`.
2. Add its label and path to the `counties` list in the state index.

## License

The profiles are available under the Creative Commons Attribution-NonCommercial 4.0 International license. See [LICENSE](LICENSE). For commercial use, request permission through the [repository issues](https://github.com/brooksbUWO/pocsag-profiles/issues).

