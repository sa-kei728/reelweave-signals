# reelweave-signals

[日本語](README.ja.md)

Analysis of signals. It extracts what happened and when from the sound and the picture.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** our own. Transcription is a wrapper of an existing tool
- **Use on its own:** to find silence or movement in a long recording.

## Data passed on

- **Takes:** the list of footage
- **Gives:** signals (number, time or section, kind, value, certainty, weight if there is one, and how it was found)

The [shape of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) in `reelweave-core` is the source of truth. It is in Japanese.

## Required (rough draft)

Volume, silence, and movement in the picture, with the time and the certainty. What a movement means is left to the part for the subject. The [requirements](docs/requirements.md) have the details, and what to check with the sample made by hand.

## Not in scope

- Decisions about what to keep.
- Writing events that belong to one subject into this repository.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The tool for transcription | The research "Existing tools" |
| What counts as a highlight | The plan of each subject |

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
