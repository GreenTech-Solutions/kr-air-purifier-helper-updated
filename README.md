> Players: the description, downloads and discussion are on the [mod portal page](https://mods.factorio.com/mod/kr-air-purifier-helper-updated).

# Krastorio 2 - Air Purifier Helper Updated

Source of the `kr-air-purifier-helper-updated` mod for Factorio 2.1.

## Upstream

A fork of [Krastorio 2 - air purifier helper](https://mods.factorio.com/mod/kr-air-purifier-helper) by Quezler. The original lives in [Quezler/glutenfree](https://github.com/Quezler/glutenfree) (`mods_2.0/076_kr-air-purifier-helper`). The base is that folder at release 2.0.6, tagged `v2.0.6`. The fork ports the mod to Factorio 2.1 and lets saves with `kr-air-purifier-helper` switch over (`migrates_from` in `info.json`, `migrated_storage.lua`). Gameplay is unchanged.

## How it works

`data.lua` adds a hidden planet named after the mod and asserts that some mod defines the `kr-air-purifier` furnace and the pollution filter item (`kr-pollution-filter`, or the unprefixed name from older ports).

`control.lua` gives every air purifier a struct in `storage.structs`. On the mod's hidden surface it builds a `proxy-container` that points at the purifier's input inventory and an `assembling-machine-1` set to the wooden chest recipe, enabled by a red wire only while that input is empty:

- Input empty: an `item-request-proxy` on the purifier asks construction robots for one filter.
- Input holds a filter: the assembler gets two pieces of wood at half health, and `on_object_destroyed` of that stack fires when the filter runs out and the assembler starts crafting, which requests the next filter.

No `on_tick` handler runs. Used filters are handled when the delivery proxy is destroyed, and when `on_init` or `on_configuration_changed` picks up a purifier. A construction robot whose position is over the purifier and whose cargo is empty takes them (usually the one that brought the clean filter). With no robot there, the proxy gets a removal plan. A robot with cargo leaves them until the next cycle. The script asserts at load that the wooden chest recipe is enabled and costs two wood, because the timer depends on it.

A migrated save brings the original's hidden surface. `on_init` deletes it, then picks up every `kr-air-purifier` on all surfaces. An `item-request-proxy` for a filter that is already on a purifier is kept and registered in `storage.deathrattles`, and `on_configuration_changed` restarts purifiers from older saves that have neither a proxy nor a wood entry there.

## Layout

| Path | What |
| --- | --- |
| `shared.lua` | The mod name shared by both stages |
| `data.lua` | The hidden planet, checks for the purifier and filter prototypes, the filter icon position on the purifier |
| `control.lua` | Everything above |
| `migrated_storage.lua` | Copy of `lua/migrated_storage.lua` from factorio-mod-tools. The check fails if it differs |
| `locale/en/` | The name of the hidden planet |
| `tools/portal/` | Mod portal page: text (`description.md`), other fields (`details.json`), pictures in the text (`inline/`) and the gallery (`images/`) with the script that sets it (`images.sh`) |

## Checks and releases

Checks, the load test and releases run through [factorio-mod-tools](https://github.com/GreenTech-Solutions/factorio-mod-tools) (`.github/workflows/release.yml`). Run `factorio-mod-check` locally before a pull request. A pull request with a release-triggering commit needs a `changes/<name>.<type>` fragment or the `no-notes` label (details in the factorio-mod-tools README). The release workflow writes the version and `changelog.txt`, so do not edit them by hand.

The mod portal page is set from `info.json` and `tools/portal/` on a push to `master` that changes them and after a release (`portal.yml`). The gallery is set on a push that changes it (`gallery.yml`).

## License

[MIT](./LICENSE), as the original.

## Credits

- Quezler, the author of Krastorio 2 - air purifier helper
