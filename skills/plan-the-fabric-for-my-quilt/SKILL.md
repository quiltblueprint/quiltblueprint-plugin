---
name: plan-the-fabric-for-my-quilt
description: Plans the fabric for a whole quilt with the Quilt Blueprint connector - each fabric for the blocks, the border, the binding and the backing, and the total, for the quilt's size, block and border (quilt_fabric) - and works out the backing, binding or batting on its own when that is all the person asks. Use when someone asks how much fabric a quilt needs, or how many yards for a quilt top, backing, binding or batting.
---

# Plan the fabric for my quilt

This skill works only through the Quilt Blueprint connector that comes with this plugin. Its tools are `quilt_fabric`,
`quilt_backing`, `quilt_binding`, `quilt_batting`, `quilt_size` and `quilt_block_cutting`. There is no sign-in.

## 1. Ask for what the plan needs

- The quilt's size: a standard `size` (`baby`, `crib`, `throw`, `twin`, `twinXl`, `full`, `queen`, `king` or
  `calKing`), or its finished `width` and `length`. Sizes are in inches unless the person works in centimetres
  (`units` `cm`).
- If the person knows only the bed, call `quilt_size` with its `mattress` (and `drop` or `pillow_tuck` if they say
  so), then use the size it gives as `width` and `length`.
- The block, as `block`: `nine-patch`, `four-patch`, `churn-dash`, `half-square-triangles`, `log-cabin` or
  `simple-squares`. If they have not chosen one, leave it out: the tool plans nine-patch blocks and says so.
- The block's finished size in inches (`block_size_in`), if they have one. Each block is drawn at its own sizes, and
  the tool names them when the size given is not one of them.
- A border (`border`): "fit" (a border that brings the edge to the size, the default), or 0, 2, 4 or 6 inches.
- The fabric width (`fabric_width_in`), only if it is not the usual 42 inches.

Never guess a size the person did not give.

## 2. Pick the tool

- For the whole quilt: call `quilt_fabric`. Its answer says what the plan made (how many blocks, across and down, the
  border and the finished size), lists each fabric with its amount, then gives "The top, border and binding" and "In
  all, with the backing".
- For one part on its own: `quilt_backing` (how much backing, how many widths and which way the seams run;
  `fabric_width_in` 108 for wide backing, `extra` for more on every side), `quilt_binding` (how many strips and how
  much fabric; `strip_width` if not 2.5 inches) or `quilt_batting` (which packaged size covers the quilt, or how much
  off a roll).

## 3. Give its answer as written

- What the plan made, as the answer's first line says it.
- Each fabric and its amount exactly as the tool gives it, and the totals in its own words: the whole quilt's total is
  its "In all, with the backing" line.
- End with the link the answer gives, where the planner shows the same plan block by block.

If the tool refuses a size, a block or a border, give its words as they are written and ask again. Never change an
amount, add amounts up, round them, convert them or work one out yourself: for centimetres or another fabric width,
call the tool again with `units` or `fabric_width_in`.

## What this skill does not do

It never names a brand of fabric or a place to get one, never suggests buying anything, and never plans a block the
tool does not list. A block's own cutting chart is the check-my-cutting-list skill's.
