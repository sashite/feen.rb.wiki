# Advanced Board Structures

FEEN supports boards beyond standard 2D grids, including 1D lines, 3D cubes, irregular shapes, and arbitrarily large dimensions. The separator system makes this flexible and intuitive.

## Board Dimensionality

FEEN determines dimension by counting consecutive `/` characters:

- **1D**: No separators (single rank)
- **2D**: Single `/` between ranks
- **3D**: Double `//` between planes
- **4D**: Triple `///` between cubes
- **And beyond...**

The dimension is calculated as: `1 + (max consecutive slashes)`

## 1D Boards

One-dimensional boards are represented as a single rank:

```ruby
require "sashite/feen"

# Simple 1D chess variant
feen = "K2P3k / C/c"
position = Sashite::Feen.parse(feen)

puts position.placement.dimension
# => 1

puts position.placement.one_dimensional?
# => true

# Access as flat array
array = position.placement.to_a
puts array.size
# => 8

puts array[0].to_s
# => "K"

puts array[7].to_s
# => "k"
```

## 3D Boards

Three-dimensional boards use `//` to separate planes:

```ruby
# Simple 3x3x3 cube
feen = "KQR/NBS/PPP//3/3/3//ppp/nbs/kqr / R/r"
position = Sashite::Feen.parse(feen)

puts position.placement.dimension
# => 3 (double slash indicates 3D)

puts position.placement.rank_count
# => 9 (3 planes × 3 ranks per plane)

# Examine separator structure
puts position.placement.separators
# => ["/", "/", "//", "/", "/", "//", "/", "/"]
```

## Irregular Boards

FEEN handles non-rectangular shapes naturally:

```ruby
# Diamond-shaped board
feen = "3/4/5/4/3 / G/g"
position = Sashite::Feen.parse(feen)

# Each rank has different size
rank_sizes = position.placement.ranks.map(&:size)
puts rank_sizes
# => [3, 4, 5, 4, 3]

puts position.placement.total_squares
# => 19 (total across all ranks)
```

## Very Large Boards

FEEN supports arbitrarily large board dimensions:

```ruby
# Go-style 19×19 board
feen = "19/19/19/19/19/19/19/19/19/19/19/19/19/19/19/19/19/19/19 181S/181s G/g"
position = Sashite::Feen.parse(feen)

puts position.placement.total_squares
# => 361 (19²)

# 100×100 board
large = "100/100/100/100/100 / G/g"
position = Sashite::Feen.parse(large)

puts position.placement.ranks[0].size
# => 100
```

## Mixed Separator Patterns

Ranks and separators can be combined freely:

```ruby
# Irregular 3D structure
feen = "5/5//3/3/3//2/2 / X/x"
position = Sashite::Feen.parse(feen)

puts position.placement.dimension
# => 3

# Different planes have different structures
# Plane 1: two 5×1 ranks
# Plane 2: three 3×1 ranks
# Plane 3: two 2×1 ranks

puts position.placement.separators
# => ["/", "//", "/", "/", "//", "/"]
```

## Dimension-Aware Array Conversion

The `to_a` method adapts to board structure:

```ruby
# 1D: Returns flat array
one_d = "K2P / C/c"
pos = Sashite::Feen.parse(one_d)
puts pos.placement.to_a.class
# => Array (flat, not nested)

# 2D: Returns array of ranks
two_d = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR / C/c"
pos = Sashite::Feen.parse(two_d)
array = pos.placement.to_a

puts array.size
# => 8 (8 ranks)

puts array[0].size
# => 8 (8 squares per rank)

# 3D+: Returns array of all ranks (your engine structures them)
three_d = "5/5//5/5 / R/r"
pos = Sashite::Feen.parse(three_d)
array = pos.placement.to_a

puts array.size
# => 4 (4 total ranks across planes)
```

## Empty Ranks

FEEN supports completely empty ranks:

```ruby
# Trailing separator creates empty rank
feen = "K/// / C/c"
position = Sashite::Feen.parse(feen)

puts position.placement.ranks.size
# => 2

puts position.placement.ranks[0].size
# => 1 (contains K)

puts position.placement.ranks[1].size
# => 0 (empty rank)

# Round-trip preserves structure
puts Sashite::Feen.dump(position)
# => "K/// / C/c"
```

## Practical Applications

### Cylindrical Chess

```ruby
# 8×8 board where edges wrap (your engine implements wrapping)
feen = "+rnbq+kbn+r/+p+p+p+p+p+p+p+p/8/8/8/8/+P+P+P+P+P+P+P+P/+RNBQ+KBN+R / C/c"
position = Sashite::Feen.parse(feen)

# Standard 2D representation, wrapping logic in game rules
puts position.placement.dimension
# => 2
```

### 3D Raumschach

```ruby
# 5×5×5 three-dimensional chess variant
feen = "rnknr/+p+p+p+p+p/5/5/5//buqbu/+p+p+p+p+p/5/5/5//5/5/5/5/5//5/5/5/+P+P+P+P+P/BUQBU//5/5/5/+P+P+P+P+P/RNKNR / R/r"

position = Sashite::Feen.parse(feen)

puts position.placement.dimension
# => 3

# 5 planes of 5 ranks each
puts position.placement.rank_count
# => 25
```

### Hexagonal Boards

```ruby
# Hexagonal grid represented as irregular 2D
feen = "4/5/6/5/4 / H/h"
position = Sashite::Feen.parse(feen)

# FEEN stores the structure, your engine interprets as hex
rank_sizes = position.placement.ranks.map(&:size)
puts rank_sizes
# => [4, 5, 6, 5, 4] (diamond pattern for hex)
```

## Summary

- FEEN supports any board dimension through separator patterns
- Irregular boards are handled naturally (different rank sizes)
- The `to_a` method provides dimension-appropriate array format
- Very large boards (100×100+) work efficiently
- Empty ranks and complex structures are fully supported
