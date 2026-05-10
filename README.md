# Rick Codex Pet

A Codex pet package for Rick.

## Contents

- `pet.json` - pet metadata used by Codex.
- `spritesheet.webp` - animated pet spritesheet referenced by `pet.json`.

## Install

Clone this repository into your Codex pets directory:

```sh
mkdir -p ~/.codex/pets
git clone git@github.com:KyeeHuang/rick-codex-pet.git ~/.codex/pets/rick
```

If you already have a `rick` pet directory, update it instead:

```sh
cd ~/.codex/pets/rick
git pull
```

Restart Codex after installing or updating the pet so it can reload the local pet package.

## Verify

The pet manifest should point to the included spritesheet:

```sh
cat ~/.codex/pets/rick/pet.json
ls -lh ~/.codex/pets/rick/spritesheet.webp
```
