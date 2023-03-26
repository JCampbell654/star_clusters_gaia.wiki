### anisotropy_parameter(data, plot=False, bins=20)

| Argument    | Type        | Description |
| ----------- | ----------- |-------------|
| data      | Data       | The Data object to calculate the anisotropy parameter for |
| plot      | Boolean       | Whether to construct a plot of the anisotropy parameter as a function of radius |
| bins      | Integer       | The number of radii to calculate the anisotropy parameter for, only relevant if plot is true |

This function will calculate the anistropy parameter for each star in a cluster and return them in a numpy array

Example:
```py
  ap = anisotropic_parameter(cluster_data, True, 30)
```

#### Returns: float

