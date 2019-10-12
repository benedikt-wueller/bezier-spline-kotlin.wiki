The vector interface provides a way to generify objects to be used with [`BezierSplines`](./BezierSpline).

**Note**: Vectors are designed to be immutable. Do not change the relevant values after creation. Always create a new vector containing the new values.

## Generics

* The generic type `N` represents an object extending `Number`.
* The generic type `V` represents an object implementing `Vector<N, V>`.

## Operators

Each operator method returns a _new_ vector with the calculated results. The original vectors are designed to be immutable and should _never_ be modified.

* Addition (`V + V` and `V + N`)
* Subtraction (`V - V` and `V - N`)
* Multiplication (`V * V` and `V * N`)
* Division (`V / V` and `V / N`)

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