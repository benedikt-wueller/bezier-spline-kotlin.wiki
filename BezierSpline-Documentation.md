## Generics

* The generic type `N` represents an object extending `Number`.

## Constructor

| Field | Type | Description |
| ----- | ---- | ----------- |
| `closed` | `boolean` | Whether the bezier spline defines a closed path. Defaults to `false`. |
| `resolution` | `int` | How many pieces to cut each curve into, to estimate it's length. Defaults to `Resolution.DEFAULT`. |
| `minWeight` | `N` | The minimum weight to apply to each control point. Defaults to the minimal positive value above zero. |