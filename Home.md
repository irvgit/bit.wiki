Welcome to the bit wiki!

# Bit

This library is a composable zero-overhead bitwise operation abstraction library, containing over 70 powerful bitwise operation abstractions that can elegantly and safely perform any desired bitwise operation.

## Example
- **With** this library:
```cpp
auto result = value |
    bit::enable(i, j, k) |                      // sets bits i, j, k high
    bit::disable_in_range(from, to) |           // clears bits in the range of {from - to} 
    bit::copy_high_word(other_value) |          // copies the high word from other_value
    bit::disable_from_right(trim_right_count) | // disables n bits from the right
    bit::disable_from_left(left_trim_count);    // disables n bits from the left
```
- **Without** this library:
```cpp
{
    auto result = value;
    result |= 1 << i;                                                          // set bits i, j, k high
    result |= 1 << j;
    result |= 1 << l;
    result &= ~(((1 << (to - from + 1)) - 1) << from);                         // clear bits in the range of {from - to} 
    result &= -1 << (sizeof(value) * 8 / 2);                                   // copy the high word from other_value
    result |= value & (-1u >> (sizeof(value) * 8 / 2));
    result &= -1u << trim_right_count; // disable n bits from the right
    result &= -1u >> trim_left_count;   // disable n bits from the left
}
```

## About

This library is single header with no dependencies, to use, simply include `bit.hxx`.

___

Operations pipe via `operator|`:
```cpp
auto result = value | bit::adapter1(...) | bit::adapter2(...) | ...;
```

___

Operations can assign via `operator|=`:
```cpp
value |= bit::adapter1(...) | bit::adapter2(...) | ...;
```
In the example above, only a single assignment write is performed across the entire sequence of operations.

If `value` is volatile, then `operator|=` will return void, otherwise `operator|=` will return an lvalue reference to `value` (*see why in implementation notes*).

___


Operations are implemented with the widely-adopted adapter/adapter_closure pattern.

Operations that take multiple arguments are pipe-only adapters.

Operations that take a single argument are adapter closures, and are both pipe-able and invocable via `operator()`.

All operations are constexpr and noexcept.

All operations are composable and chainable; can be piped via operator| for terse left-to-right reading code, avoiding nested function calls.

All operations result values preserve their type, that is, their return type is unaffected by integral promotion.

All operations enforce explicit behavior, preventing implicit conversions and signedness mismatching.

All operations are buffered, so for any operations with side effects (move and swap variants), only a single assignment write is performed per operation, preventing multiple writes to volatile registers.

All Operations except from move and swap variants are idempotent and have no side effects.

Any operations' comparisons are safe against non-value-preserving integer conversion (do not rely on implicit conversions that change the numeric value).

## Motivation

Raw bitwise operations are core primitives, their use beyond simple operations is not ideal as demonstrated.

Programmers should not litter their codebase with blocks of raw bitwise code just to perform simple operations, as it is horrible for other programmers to sift through just to decipher what obscured basic operation is being performed.

Instead, by using a robust zero-overhead abstraction such as this library, code is made safer, terse, descriptive, and homogeneous, at no extra cost.

While the standard library's bit header provides some essential facilities, it is very much \**some*\* and is lacking completeness; this library fixes that.

## More Examples

Swapping some bits between 2 values:

- **With** this library:
```cpp
value1 |= bit::swap(value2, i, j, k, ...);
```

- **Without** this library:
```cpp
auto mask = decltype(value1){} | 1 << i | 1 << j | 1 << k | ...;
auto value1_buffer = value1;
value1 = (value1 & ~mask) | (value2 & mask);
value2 = (value2 & ~mask) | (value1_buffer & mask);
```

Real example: Load MCU configuration bits (copy the low word between 2 registers);
- **With** this library:
```cpp
RCC->ICSCR |= bit::copy_low_word(from_register);
```

- **Without** this library:
```cpp
RCC->ICSCR = (RCC->ICSCR & 0xFFFF0000) | (from_register & 0xFFFF);
// or
// RCC->ICSCR = (RCC->ICSCR & (((1 << 16) - 1) << 16)) | (from_register & ((1 << 16) - 1));
```

## Documentation:

### API

- `shift_left/shift_right/bit_and/bit_xor/bit_or/bit_not`
- `equal_to/not_equal_to`
- `mul/div/add/sub`
- `mul_in_range/div_in_range/add_in_range/sub_in_range`
- `mul_from/div_from/add_from/sub_from`
- `equal_to/not_equal_to`
- `align_by_weak_shift`
- `align_by_strong_shift`
- `and_high_word`
- `and_low_word`
- `assign_by_sequence`
- `asymmetric_compare`
- `bit_size_of`
- `compare`
- `compare_from`
- `compare_in_range`
- `copy`
- `copy_from`
- `copy_from_to`
- `copy_high_word`
- `copy_in_range`
- `copy_in_range_to`
- `copy_low_word`
- `decimal_to_mask`
- `disable`
- `disable_from`
- `disable_from_left`
- `disable_from_right`
- `disable_high_word`
- `disable_in_range`
- `disable_low_word`
- `enable`
- `enable_from`
- `enable_from_left`
- `enable_from_right`
- `enable_high_word`
- `enable_in_range`
- `enable_low_word`
- `equal_size_of`
- `extract`
- `extract_from`
- `extract_high_word`
- `extract_in_range`
- `extract_low_word`
- `get`
- `half_word_bit_size_of`
- `high_word_mask`
- `integer_bit_sequence_to_mask`
- `indices_to_mask`
- `low_word_mask`
- `move`
- `move_from`
- `move_from_to`
- `move_high_word`
- `move_in_range`
- `move_in_range_to`
- `move_low_word`
- `or_high_word`
- `or_low_word`
- `read_from`
- `read_in_range`
- `reverse`
- `reverse_from`
- `reverse_high_word`
- `reverse_low_word`
- `reverse_in_range`
- `set`
- `set_from`
- `set_from_left`
- `set_from_right`
- `set_in_range`
- `swap`
- `swap_from`
- `swap_half_word`
- `swap_high_word`
- `swap_in_range`
- `swap_low_word`
- `write_from`
- `write_in_range`
- `xor_high_word`
- `xor_low_word`

### Description

#### `shift_left/shift_right/bit_and/bit_xor/bit_or/bit_not`

Bitwise operator operations for pipe homogeneity, which preserve their type, that is, their return types are unaffected by integral promotion.

#### `equal_to/not_equal_to`

Comparison operator operations for pipe homogeneity.

*See `mul/div/add/sub` below for use/rationale.*

#### `mul/div/add/sub`

Arithmetic operator operations for pipe homogeneity, which preserve their type, that is, their return types are unaffected by integral promotion.

These allow for both bitwise operations and arithmetic operations to sequence homogeneously:

**With:**
```cpp
value |= bit::adapter1(...) | bit::adapter2(...) | bit::add(increase_by);
```

**Without:**
```cpp
value = (value | bit::adapter1(...) | bit::adapter2(...)) + increase_by;
```

#### `mul_in_range/div_in_range/add_in_range/sub_in_range`

Performs the arithmetic operation (mul/div/add/sub) on only bits Ith to Jth extracted and aligned.

#### `mul_from/div_from/add_from/sub_from`

Performs the arithmetic operation (mul/div/add/sub) on only N bits from the Ith position extracted and aligned.

#### `align_by_weak_shift`

Shifts a given value left or right so that bits in the range of {`p_old_from_index` to end} start at start at `p_from_index`, all bits are shifted.

#### `align_by_strong_shift`

Shifts a given value right then left so that bits in the range of {`p_old_from_index` to end} start at start at `p_from_index`, preceding bits are cleared.

#### `and_high_word`

ANDs `p_value1` with the high word of `p_value2`.

#### `and_low_word`

ANDs `p_value1` with the low word of `p_value2`.

#### `assign_by_sequence`

Assigns the given bit sequence to `p_value1`, from a given offset.

#### `asymmetric_compare`

Compares the Ith bit of `value1` with the Ith bit of `value2`.

#### `bit_size_of`

Yields the size in bits of tp_type_t`.

#### `compare`

Compares each Iths... bits of `p_value1` with each Iths... bits of `p_value2`.

#### `compare_from`

Compares N bits from the Ith position of `p_value1` with those of `p value2`.

#### `compare_in_range`

Compares bits Ith to Jth from `p_value` with those of `p_value2`.

#### `copy`

Copies each Iths... bits from `p_source` to `p_destination`.

#### `copy_from`

Copies N bits from the Ith position of `p_source1 to `p_destination.

#### `copy_high_word`

Copies the high word of `p_source` to the high word of `p_destination`.

#### `copy_in_range`

Copies bits Ith to Jth from `p_source` to `p_destination`.

#### `copy_low_word`

Copies the low word of `p_source` to the high word of `p_destination`.

#### `decimal_to_mask`

Converts a decimal bit represented value (e.g 1101) into it's binary representation (e.g 0b1101).

#### `disable`

Disables each Iths... bits of a given value.

#### `disable_from`

Disables N bits from the Ith position of the given value.

#### `disable_from_left`

Disables N bits from the left (bit n) of a given value.

#### `disable_from_right`

Disables N bits from the right (bit 0) of a given value.

#### `disable_high_word`

Disables the high word of a given value.

#### `disable_in_range`

Disables bits Ith to Jth of a given value.

#### `disable_low_word`

Disables the low word of a given value.

#### `enable`

Enables each Iths... bits of a given value.

#### `enable_from`

Enables N bits from the Ith position of the given value.

#### `enable_from_left`

Enables N bits from the left (bit n) of a given value.

#### `enable_from_right`

Enables N bits from the right (bit 0) of a given value.

#### `enable_high_word`

Enables the high word of a given value.

#### `enable_in_range`

Enables bits Ith to Jth of a given value.

#### `enable_low_word`

Enables the low word of a given value.

#### `equal_size_of`

Yields true if the size of type1 is equal to the size of type2.

#### `extract`

Extracts each Iths... bits from a given value.

#### `extract_from`

Extracts N bits from the Ith position of the given value.

#### `extract_high_word`

Extracts the high word of a given value.

#### `extract_in_range`

Extracts bits Ith to Jth of a given value.

#### `extract_low_word`

Extracts the low word of a given value.

#### `get`

Checks if all Iths... bits of a given value are enabled.

#### `half_word_bit_size_of`

Yields half of the size in bits of tp_type_t`.

#### `high_word_mask`

Yields the bitmask of the high word.

#### `integer_bit_sequence_to_mask`

Converts a variadic sequence of integer arguments (e.g {1,1,0,1} into its binary representation (e.g 0b1101).

#### `indices_to_mask`

Converts a variadic sequence of indices (e.g {0, 4, 5}) into its binary representation (e.g 100011)

#### `low_word_mask`

Yields the bitmask of the low word.

#### `move`

Copies each Iths... bits from `p_source` to `p_destination`

#### `move_from`

Moves N bits from the Ith position of `p_source1 to `p_destination.

#### `move_from_to`

Moves N bits from the Ith position of `p_source1 to `p_destination starting at position `p_output_index`.

#### `move_high_word`

Moves the high word of `p_source` to the high word of `p_destination`.

#### `move_in_range`

Moves bits Ith to Jth from `p_source` to `p_destination`.

#### `move_in_range_to`

Moves bits Ith to Jth from `p_source` to `p_destination` starting at position `p_output_index`.

#### `move_low_word`

Copies the low word of `p_source` to the high word of `p_destination`.

#### `or_high_word`

ORs `p_value1` with the high word of `p_value2`.

#### `or_low_word`

ORs `p_value1` with the low word of `p_value2`.

#### `read_from`

Reads N bits from the Ith position of a given value, that is, extracts and right shift aligns.

#### `read_in_range`

Reads bits Ith to Jth of a given value, that is, extracts and right shift aligns.

#### `reverse`

Reverses the bits of a given value.

#### `reverse_from`

Reverses N bits from the Ith position of a given value.

#### `reverse_high_word`

Reverses the high word of a given value.

#### `reverse_low_word`

Reverses the low word of a given value.

#### `reverse_in_range`

Reverses bits Ith to Jth from `p_source` to `p_destination`.

#### `set`

Sets each Iths... bits of a given value high or low depending on the given state.

#### `set_from`

Sets N bits from the Ith position of a given value high or low depending on the given state.

#### `set_from_left`

Sets N bits from the left (bit n) of a given value high or low depending on the given state.

#### `set_from_right`

Sets N bits from the right (bit n) of a given value high or low depending on the given state.

#### `set_in_range`

Sets bits Ith to Jth of a given value high or low depending on the given state.

#### `swap`

Swaps each Iths... bits of `p_value1` with those of `p_value2`.

#### `swap_from`

Swaps N bits from the Ith position of `p_value1` with those of `p_value2`.

#### `swap_half_word`

Swaps the low word with the high word of a given value.

#### `swap_high_word`

Swaps the high word of `p_source` with the high word of `p_destination`.

#### `swap_in_range`

Swaps bits Ith to Jth from `p_source` with those of `p_destination`.

#### `swap_low_word`

Swaps the high word of `p_source` with the high word of `p_destination`.

#### `write_from`

Writes the source value into the destination value at the bit range denoted by N bits from the Ith position.

#### `write_in_range`

Writes the source value into the destination value at the bit range denoted by bits Ith to Jth, 

#### `xor_high_word`

XORs `p_value1` with the high word of `p_value2`.

#### `xor_low_word`

XORs `p_value1` with the high word of `p_value2`.

## Implementation notes:
Operations take generic integers of matching signedness, which prevents implicit conversions and signedness mismatching.

To define partial overloads, in order to avoid duplicating every operation's overload(s), this library uses the approach that the GNU standard library uses for `std::views`, where adapters inherit `range_adapter`, and pull in `range_adapter::operator()` of which takes Ts and returns an adapter closure.

However, in addition to this, the `range_adapter::operator()` overload carries over the constraints of the original adapters overload, by disambiguating with a defaulted template argument, and testing the original adapter's overload through `deducing this`.

The main adapter overloads are disabled for the user-end so that they are only callable from an adapter_closure, which prevents problems with the main overload being favored over the partial when using parameter packs, e.g in the example below where the invocation should invoke the base overload, but instead would prefer the main overload.

```
base overload: operator()(arguments...)
main overload: operator()(value, arguments...)
invocation:    value | adapter(1);
```

If `value` is volatile, then `operator|=` will return void, otherwise `operator|=` will return an lvalue reference to `value`; this conditional is to prevent gcc's warning 'implicit dereference will not access object of type'.

Operations do not overlap with algorithms applied to an integer through a bit view (which should be added to the standard library) e.g `std::ranges::some_algorithm(std::views::as_bits(integer_value), arguments...)`.
