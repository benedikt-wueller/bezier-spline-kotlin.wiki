## Generics

* The generic type `N` represents an object extending `Number`.
* The generic type `V` represents an object implementing [`Vector<N, V>`](./Vector).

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

Adds or removes the given `knot` to the spline.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `knot` | `V` | The knot to add to the end of the spline. |
| `update` | `boolean` | Whether to [update](#update) afterwards. Defaults to `true`. |

### `addKnots(knots, update)` and `removeKnots(knots, update)`

Adds or removes the given `knots` to the spline.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `knots` | `Iterable<V>` | The knots to add to the end of the spline. |
| `update` | `boolean` | Whether to [update](#update) afterwards. Defaults to `true`. |

### `update()`

Manually runs computations on the spline, estimating the length, calculating weights and control points.

### `getLength() : N`

Returns the estimated length of the spline.

### `getCoordinatesAt(t: N) : V`

Returns the coordinates at the given value.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `t` | `N` | Percentage of the spline to return the coordinates for. Value from `0` to `1`. |

### `getTangentAt(t: N) : V`

Returns the normalized tangent at the given value.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `t` | `N` | Percentage of the spline to return the tangent for. Value from `0` to `1`. |