# Quilt Blueprint

Two skills that answer quilting questions with [Quilt Blueprint](https://quiltblueprint.com)'s quilting calculators:

- **Plan the fabric for my quilt**: how much of each fabric a whole quilt takes (the blocks, the border, the binding
  and the backing) and the total, for the quilt's size, block and border; or the backing, binding or batting on its
  own.
- **Check my cutting list**: a block's cutting list beside the cutting chart for that block at its finished size, piece
  by piece: which pieces match, which differ, and what the chart says instead.

Each answer is the calculator's own, word for word, with a link to the page that shows the same numbers. A size, block
or border the calculators do not take is refused in words, never guessed.

## What it runs, sends and fetches

The plugin is the two skills and a reference to Quilt Blueprint's connector, `https://quiltblueprint.com/api/mcp` (the
connector described at https://quiltblueprint.com/connector). Nothing else runs and nothing is sent anywhere else. The
skills use the connector's six tools:

- `quilt_fabric`: how much of each fabric a whole quilt takes, and the total.
- `quilt_backing`: how much backing fabric, how many widths to sew together and which way the seams run.
- `quilt_binding`: how many binding strips to cut and how much fabric that takes.
- `quilt_batting`: which packaged batting size covers a quilt, or how much off a roll.
- `quilt_size`: the standard quilt sizes, or the quilt size for a mattress.
- `quilt_block_cutting`: what to cut for one traditional block at its finished size.

The tools receive only what you give them: the quilt's size, the block, its size and the border. There is no sign-in.
Quilt Blueprint notes that a calculator ran, whether it answered and the assistant's name; the note keeps neither your
question nor the sizes it was given (https://quiltblueprint.com/privacy).

## Install in Claude Code

```
/plugin marketplace add quiltblueprint/quiltblueprint-plugin
/plugin install quilt-blueprint@quilt-blueprint
```

Help: https://quiltblueprint.com/support · help@quiltblueprint.com · Privacy: https://quiltblueprint.com/privacy ·
Terms: https://quiltblueprint.com/terms
