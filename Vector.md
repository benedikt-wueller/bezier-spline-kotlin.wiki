The vector interface provides a way to generify objects to be used with [`BezierSplines`](./BezierSpline).

## Methods

### `distanceTo(other) : N`

Returns the euclidean distance between this and the given `other` vector.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `other` | `V` | The vector to calculate the distance to. |

### `magnitude() : N`

Calculates and returns the magnitude of this vector.

### `normalized() : V`

Returns the normalized vector.

## Operators

* Addition (`V + V` and `V + N`)
* Subtraction (`V - V` and `V - N`)
* Multiplication (`V * V` and `V * N`)
* Division (`V / V` and `V / N`)