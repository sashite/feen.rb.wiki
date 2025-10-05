# Canonical Normalization

FEEN automatically normalizes positions into canonical form. This means different FEEN strings representing the same position will be parsed into identical Position objects, and serializing them produces the same canonical string.

## Why Canonical Form Matters

- **Position comparison**: Compare positions using simple string equality
- **Position storage**: Store positions efficiently without duplicates
- **Position hashing**: Use positions as hash keys reliably
- **Data integrity**: Ensure consistent representation across systems

## How FEEN Normalizes

FEEN applies these normalization rules:

1. **Pieces in hand**: Sorted by quantity (descending), then alphabetically
2. **Empty squares**: Compressed to minimum digit count
3. **State modifiers**: Consistently applied (+, -, or none)
4. **Separators**: Preserved exactly as parsed

## Example: Non-Canonical Input

Let's parse a FEEN string where pieces in hand are not canonically sorted:

```ruby
require "sashite/feen"

# Non-canonical: "PP" instead of "2P"
non_canonical = "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R PP/p C/c"

position = Sashite::Feen.parse(non_canonical)

# FEEN normalizes to canonical form
canonical = position.to_s
puts canonical
# => "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R 2P/p C/c"
```

Notice how `PP` became `2P` - the canonical representation with a count prefix.

## Position Equality

Two positions parsed from different FEEN strings (canonical or not) are considered equal if they represent the same game state:

```ruby
# Parse both versions
canonical_feen = "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R 2P/p C/c"
non_canonical_feen = "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R PP/p C/c"

position1 = Sashite::Feen.parse(canonical_feen)
position2 = Sashite::Feen.parse(non_canonical_feen)

# Position objects are equal
puts position1 == position2
# => true

# Both serialize to the same canonical form
puts position1.to_s == position2.to_s
# => true

puts position1.to_s
# => "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R 2P/p C/c"

puts position2.to_s
# => "r1bqkb1r/+p+p+p+p1+p+p+p/2n2n2/4p3/2B1P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R 2P/p C/c"
```

## Pieces in Hand Sorting

FEEN sorts pieces in hand according to specific rules:

```ruby
# Unsorted input
unsorted = "8/8/8/8/8/8/8/8 ppPPRBN/KQq C/c"
position = Sashite::Feen.parse(unsorted)

# Canonical output: sorted by count (desc), then letter (asc), then case
puts position.hands.to_s
# => "2P2pBNR/KQq"

puts position.to_s
# => "8/8/8/8/8/8/8/8 2P2pBNR/KQq C/c"
```

**Sorting rules** (applied in order):
1. By quantity (descending) - most pieces first
2. By base letter (ascending) - alphabetical order
3. By case - uppercase before lowercase
4. By state prefix - `-`, `+`, then none
5. By derivation suffix - none, then `'`

## Component Equality

You can also compare individual components:

```ruby
canonical = "8/8/8/8/8/8/8/8 2P/p C/c"
non_canonical = "8/8/8/8/8/8/8/8 PP/p C/c"

pos1 = Sashite::Feen.parse(canonical)
pos2 = Sashite::Feen.parse(non_canonical)

# Placement is identical
puts pos1.placement == pos2.placement
# => true

# Hands are identical (normalized)
puts pos1.hands == pos2.hands
# => true

puts pos1.hands.first_player.size
# => 2

puts pos2.hands.first_player.size
# => 2

# Styles are identical
puts pos1.styles == pos2.styles
# => true
```

## Summary

- FEEN automatically normalizes all positions to canonical form
- Different input strings representing the same position are equal
- Canonical form enables reliable position comparison and hashing
- The normalization happens transparently during parsing
- Serialization always produces canonical FEEN strings
