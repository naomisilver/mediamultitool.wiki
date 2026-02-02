

## Syntax

```
mmt [GLOBAL_OPTIONS] COMMAND [COMMAND_OPTIONS] [ARGUMENTS]
```

---

## Global options 
These can apply everywhere. (In hindsight should have made config, github and logs commands as apposed to options but hey ho)

| Option        | Description | Values |
| ------------- | ---------------------------------- | ------------------- |
| -c, --config  | Opens the config file and shows the path  | N/A |
| -gh, --github | Opens this github repo and shows the url  | N/A |
| -l, --logs    | Opens the log file and shows the path     | N/A |
| -v, --verbose | Shows all output to the console           | Boolean |
| -q, --quiet   | Shows no output to the console            | Boolean | 

---

## Commands

### `p` or `playlist`

Converts provided CSV file into a m3u8 file of name [Playlist name] in the CSV file

**Syntax**:

```
mmt playlist [INPUT_PATH] [OUTPUT_PATH]
```

**Example**:

```
mmt playlist "/path/to/input_csv.csv"
mmt playlist -r "/path/to/input_csv_directory" "/path/to/output_location"
```

Input path, as you'd expect is required but output path is not. Without an output_path provided, it will use the input directory as the output location

`-r` is required when pointing to a directory of `.csv` files

---

### `c` or `cleaner`

"*Cleans*" the a config given directory.

**Syntax**:

```
mmt cleaner
```

No arguments are required or optional but does require a directory to be provided in `config.toml`

This will iterate through the given directory, find empty albums from failed downloads/rips and delete them. Then within the same directory, find album artists, create a directory for them and move all their albums into their artist directory ready for transfer