---
name: check-my-cutting-list
description: Checks a quilt block's cutting list against the Quilt Blueprint connector's cutting chart for that block at its finished size (quilt_block_cutting) - piece by piece, which pieces match, which differ and what the chart says instead - and checks a quilt's binding strips with quilt_binding. Use when someone asks whether their cutting list, a pattern's cutting chart or the pieces they cut are right for a block or a quilt.
---

# Check my cutting list

This skill works only through the Quilt Blueprint connector that comes with this plugin. Its tools are `quilt_fabric`,
`quilt_backing`, `quilt_binding`, `quilt_batting`, `quilt_size` and `quilt_block_cutting`. There is no sign-in.

## 1. Ask for what the check needs

- The block, by name or id, as `block` (for example "churn dash" or "ohio-star"). The connector knows the traditional
  blocks on quiltblueprint.com, and names every one of them when it does not know the block asked for.
- The block's finished size in inches (`size_in`). If the person does not know it, leave it out: the tool gives every
  size the block is drawn at, and the person can say which one is theirs.
- `units` `cm` if their list is in centimetres.
- Their cutting list as they have it: for each piece, the fabric, how many, its shape and its size.

Never guess a piece the person did not give.

## 2. Call the tool

Call `quilt_block_cutting` with `block`, and `size_in` and `units` if given. Its answer is the block's name, a heading
for each size, and one line a piece: the fabric, how many, the shape and the size (for example "Dark: 4 rectangles 4½
in × 2½ in").

For a whole quilt's binding strips, call `quilt_binding` with the quilt's `size` (or its `width` and `length`), and
`strip_width` and `fabric_width_in` if given, and check the person's strip count against its answer.

## 3. Compare, line by line

- Put each of the person's pieces beside the chart's line for the same fabric and shape.
- Say which pieces match. For each piece that differs (a size, a count or a fabric), give the chart's line as it is
  written beside theirs.
- Name any piece the chart has that the list is missing, and any piece the list has that the chart does not.
- Squares cut for half-square triangles or hourglass units are cut larger than the finished piece on purpose: compare
  them with the chart's own line, never with a size worked out from the block.

Never change a size, round it, convert it or work one out yourself: for centimetres, call the tool again with `units`
`cm`. If the tool refuses a block or a size, give its words as they are written, with the blocks or sizes it names, and
ask again.

End with the link the answer gives, where the block's page shows the same chart.

## What this skill does not do

It never calls a pattern wrong, only says where a list differs from the chart; it never names a brand of fabric or a
place to get one, and never suggests buying anything.
