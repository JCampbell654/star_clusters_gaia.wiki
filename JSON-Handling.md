# Data handler library

This library allows the user to pull data directly from Gaia archive JSON files and converts it into a usable format consisting of numpy arrays.

## Data(path)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| path      | String       | The path containing the desired JSON file |

This creates a data object, containing all the data and metadata within the files downloaded from the Gaia archive in the form of numpy arrays.

Example:
```py
  star_data = Data("Data/1675856164509O-result.json")
```
In this case, the script running the method would be in the same location as the folder ```Data``` containing the JSON file.

#### Returns: Data

## save(path)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| path      | String       | The path to save the file to |

Saves the data in a json file at the desired location

Example:
```py
  filtered_data.save("Filtered Data/cluster.json")
```

## get_metadata_index(key)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| key      | String       | The name of the column listed in the JSON files, e.g. "pmra" for proper motion right ascension |

This returns the index in the metadata of the JSON file corresponding to the provided key.

#### Returns: integer

Example:
```py
  metadata_key = "ra"
  index = star_data.get_metadata_index(metadata_key)
```

This will get the metadata index for the right ascension column.

## get_data_size()

This returns the amount of stars in the data object.

#### Returns: integer

Example:
```py
  num = data.get_data_size()
```

This will get the amount of stars in the "data" object.

## centralize_proper_motion()

This function sets the mean proper motion the origin. Should be used after filtering stars.

#### Returns: integer

Example:
```py
  data.centralize_proper_motion()
```

## centralize_position()

This function sets the mean position the origin. Should be used after filtering stars.

#### Returns: integer

Example:
```py
  data.centralize_proper_motion()
```

## change_basis()

This function calculates the radial and tangential proper motion components using the right-ascension and declination proper motion components.

#### Returns: tuple

Example:
```py
  pmr, pmt = data.change_basis()
```