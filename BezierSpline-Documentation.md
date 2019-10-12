## Generics

* The generic type `N` represents an object extending `Number`.
* The generic type `V` represents an object implementing `Vector<N, V>`.

## Constructor

| Field | Type | Description |
| ----- | ---- | ----------- |
| `closed` | `boolean` | Whether the bezier spline defines a closed path. Defaults to `false`. |
| `resolution` | `int` | How many pieces to cut each curve into, to estimate it's length. Defaults to `Resolution.DEFAULT`. |
| `minWeight` | `N` | The minimum weight to apply to each control point. Defaults to the minimal positive value above zero. |

* The more extreme the final bezier spline is constructed, the finer the `resolution` should be. For very smooth splines, the `resolution` can often be reduced significantly.
* By default the `minWeight` is effectively zero. Adjusting the weighting of the control points can change the construction to varying degrees.

## Methods

### `addKnot(knot, update)` and `removeKnot(knot, update)`

| Field | Type | Description |
| ----- | ---- | ----------- |
| `knot` | `V` | The knot to add to the end of the spline. |
| `update` | `boolean` | Whether to compute the spline after adding/removing the knot. Defaults to `true`. |

### `addKnots(knots, update)` and `removeKnots(knots, update)`

| Field | Type | Description |
| ----- | ---- | ----------- |
| `knots` | `Iterable<V>` | The knots to add to the end of the spline. |
| `update` | `boolean` | Whether to compute the spline after adding/removing the knots. Defaults to `true`. |

### `update()`

Manually runs computations on the spline, estimating the length, calculating weights and control points.

### `getLength() : N`
// TODO

### `getCoordinatesAt(t: N) : V`
// TODO

### `getTangentAt(t: N) : V`
// TODO