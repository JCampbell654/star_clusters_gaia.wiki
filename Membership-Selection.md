# Membership Selection

### filter_data(data, cluster_distance, cluster_radius, acceptance_value=0.5, pm_limit_lower=-15, pm_limit_upper=15, bins=300, plot=False)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data      | Data       | The Data object to filter |
| cluster_distance      | Float       | The assumed distance to the cluster |
| cluster_radius      | Float       | The assumed radius of the cluster |
| acceptance_value      | Float       | The threshold for determining whether a star is accepted or rejected based on membership probability |
| pm_limit_lower      | Float       | The lower limit on proper motion values to consider |
| pm_limit_upper      | Float       | The upper limit on proper motion values to consider |
| bins      | Integer       | The amount of bins per axis used to calculate the point density of the data |
| plot      | Boolean       | Whether to plot the data after the filtering has been carried out |

This function will use parallax and point density calculations to find the probability of each star being a member of the cluster.

Example:
```py
  raw_data = Data("Data/NGC 2232.json")
  filtered_data = filter_data(raw_data, 720, 5)
```

#### Returns: Data