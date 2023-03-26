# Membership Selection

### filter_data(data, cluster_distance, cluster_radius, pm_limit_lower=-30, pm_limit_upper=30, bins=300, plot=False)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data      | Data       | The Data object to filter |
| cluster_distance      | Float       | The assumed distance to the cluster |
| cluster_radius      | Float       | The assumed radius of the cluster |
| pm_limit_lower      | Float       | The lower limit on proper motion values to consider |
| pm_limit_upper      | Float       | The upper limit on proper motion values to consider |
| bins      | Integer       | The amount of bins per axis used to calculate the point density of the data |
| plot      | Boolean       | Whether to plot the data after the filtering has been carried out |

This function will use parallax and point density calculations to find the probability of each star being a member of the cluster.

Example:
```py
  raw_data = Data("Data/NGC 2232.json")
  filtered_data, probabilities = filter_data(raw_data, 720, 5)
```
#### Returns: Data, numpy array

### select_data(data, probability, acceptance_value)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data      | Data       | The Data object to select from |
| probability      | Numpy array       | Array that contains the membership probabilities of each star |
| acceptance_value      | Float       | The threshold for accepting or rejecting a star |

This function will filter stars based on their membership probability. Any star with probability greater than the acceptance value is accepted, all others are rejected.

Example:
```py
  selected_stars = select_data(filtered_data, probabilities, 0.9)
```

#### Returns: Data