Check the class reference

### Properties
- `value` - Current value (limited by `min_value` and `max_value`)
- `min_value` - Minimum allowed `value`
- `max_value` - Maximum allowed `value`

### Methods
- `increase(amount)` - Add `amount` to current `value`
- `decrease(amount)` - Subtract `amount` from current `value ` 
- `fill()` - Set `value` to maximum value
- `deplete()` - Set `value` to minimum value
- `get_percentage()` - Returns percentage of the `value` in relation to `min_value` and `max_value`. Goes from `0.0` to `1.0`
- `is_filled()` - Returns `true` if at maximum. `false` if not.
- `is_depleted()` - Returns `true` if at minimum. `false` if not.

### Signals
- `value_changed(old_value, new_value, increased)` - When value changes
- `min_value_changed(old_min, new_min, increased)` - When min changes
- `max_value_changed(old_max, new_max, increased)` - When max changes
- `depleted(stat)` - When reaching minimum
- `restored_fully(stat)` - When leaving minimum
- `fully_restored(stat)` - When reaching maximum

Code Examples:
- [GDScript](https://github.com/shoyguer/stat-pool/wiki/GDScript-Code-Example)
- [C#](https://github.com/shoyguer/stat-pool/wiki/C%23-code-example)