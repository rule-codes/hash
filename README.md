# hash

Use this package when a type needs to name a hash value or carry one with it. `Hash` is the namespace, `Hash.Value` is an `Int` hash tagged with `Hash` so that it is not mixed up with a count or a position, and `Hash.Once<Value>` holds a `Swift.Hashable` value together with its hash, worked out once. For the index underneath a hashed collection, use swift-hash-table.

## Laws

- `Hash.Once` hashes its value once, when it is made. Hashing a `Hash.Once` combines only that stored hash, so a dictionary or set keyed by it never hashes the value's content again.
- Two `Hash.Once` are equal when their stored hashes are equal and their values are equal: values with the same hash are still told apart by their content.
