# Pokemon Data

A collection of JSON data and images for 809 Pokémon.

## Folder Structure

- **`original.json`**: The source dataset. Contains a comprehensive JSON array of Pokémon. Each entry includes:
  - `id`: The National Pokédex number.
  - `name`: Names in English, Japanese, Chinese, and French.
  - `type`: An array of Pokémon types (e.g., Grass, Poison).
  - `base`: Base stats including HP, Attack, Defense, Special Attack, Special Defense, and Speed.
- **`images/`**: A directory containing corresponding JPG images for the Pokémon. Files are named using the lowercase English name, with spaces replaced by hyphens (e.g., `bulbasaur.jpg`, `mr.-mime.jpg`).
- **`pokemon/`**: A directory containing individual JSON files for each Pokémon (e.g., `1.json`, `2.json`), generated from the `original.json` file. Each file includes the English name, types, a formatted array of base stats, and the corresponding image path.
- **`index.json`**: A generated summary file containing an array of all Pokémon, listing their `id`, `name` (English), and `image` path for quick reference.
- **`scripts/`**: Contains utility scripts for managing the data.
  - `build.js`: A Node.js script that processes `original.json` to generate the `index.json` summary and the individual JSON files in the `pokemon/` directory.

## Usage

### Building the Data

If you make modifications to the `original.json` file, you can regenerate the `index.json` and the individual files in the `pokemon/` directory by running the build script:

```bash
node scripts/build.js
```

The script will also log a warning to the console if any Pokémon in `original.json` is missing its corresponding image in the `images/` directory.
