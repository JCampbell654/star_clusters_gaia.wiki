# Membership Selection

## none_filter(data)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data      | Data       | The Data object to filter |

Much of the data from the Gaia archive has no value for things like parallax and proper motion. Such data is useless as the missing information is crucial for analysis. The None filter traverses the data object given and removes all unusable data, then returns the amended data object.

Example:
```py
  filtered_data = none_filter(raw_data)
```

#### Returns: Data

## parallax_filter(data, distance, radius)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data       | Data       | The Data object to filter |
| distance   | float      | The distance to the centre of the cluster (parsecs) |
| radius     | float      | The radius of the cluster  (parsecs)|

The parallax filter will output an array containing the membership probabilities of each star for a given probability distribution within the error bounds of the position of the star.

Example:
```py
  filtered_data = parallax_filter(raw_data, 500, 3.5)
```

#### Returns: numpy array