# Working with Chess Positions

This guide shows how to parse, inspect, and manipulate chess positions using FEEN.

## Basic Chess Position

```ruby
require "sashite/feen"

# Parse the standard chess starting position
feen = "+rnbq+kbn+r/+p+p+p+p+p+p+p+p/8/8/8/8/+P+P+P+P+P+P+P+P/+RNBQ+KBN+R / C/c"
position = Sashite::Feen.parse(feen)

# Inspect the board
position.placement.ranks.size  # => 8 (8 ranks)
position.placement.dimension   # => 2 (2D board)

# Check first rank (black pieces)
first_rank = position.placement.ranks[0]
first_rank[0].to_s  # => "+r" (black rook with castling rights)
first_rank[4].to_s  # => "+k" (black king with castling rights)

# Check last rank (white pieces)
last_rank = position.placement.ranks[7]
last_rank[0].to_s  # => "+R" (white Rook)
last_rank[4].to_s  # => "+K" (white King)
```

## After Opening Moves

```ruby
# Position after 1.e4
after_e4 = Sashite::Feen.parse(
  "+rnbq+kbn+r/+p+p+p+p+p+p+p+p/8/8/4P3/8/+P+P+P+P1+P+P+P/+RNBQ+KBN+R / c/C"
)

# White has moved, so black is active
after_e4.styles.active.to_s    # => "c" (black to move)
after_e4.styles.inactive.to_s  # => "C" (white waiting)

# Check the pawn position
rank_5 = after_e4.placement.ranks[4]  # 5th rank (index 4)
rank_5[4].to_s  # => "P" (white pawn on e4)
```

## Analyzing Positions

```ruby
# Ruy Lopez: 1.e4 e5 2.Nf3 Nc6 3.Bb5
ruy_lopez = Sashite::Feen.parse(
  "r1bqkbnr/+p+p+p+p1+p+p+p/2n5/1B2p3/4P3/5N2/+P+P+P+P1+P+P+P/RNBQK2R / c/C"
)

# Find all pieces on the board
def find_pieces(placement, piece_type)
  pieces = []
  placement.ranks.each_with_index do |rank, rank_idx|
    rank.each_with_index do |square, file_idx|
      if square && square.to_s.upcase.include?(piece_type)
        pieces << { rank: rank_idx, file: file_idx, piece: square.to_s }
      end
    end
  end
  pieces
end

knights = find_pieces(ruy_lopez.placement, "N")
# => [{rank: 0, file: 6, piece: "n"}, {rank: 2, file: 2, piece: "n"}, {rank: 5, file: 5, piece: "N"}, {rank: 7, file: 1, piece: "N"}]
```

## Round-Trip Verification

```ruby
# Parse and dump to verify correctness
original = "+rnbq+kbn+r/+p+p+p+p+p+p+p+p/8/8/8/8/+P+P+P+P+P+P+P+P/+RNBQ+KBN+R / C/c"
position = Sashite::Feen.parse(original)
canonical = Sashite::Feen.dump(position)

original == canonical  # => true
```