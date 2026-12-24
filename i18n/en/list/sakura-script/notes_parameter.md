# Sakura Script arguments

Tags with `[ ]`, such as `\![execute,dumpballoon,dump,0]`, take arguments inside the `[ ]`, separated by `,`.

![A tag contains the command name, positional arguments, and named arguments, in that order](../../assets/image/script-parameter.svg)

There are two types of arguments.

- **Positional arguments**: Their meaning is determined by their position from the left. In item names, they are written as `スコープID`, for example. Arguments can be omitted from the end; to omit one in the middle, leave it empty as in `,,` to preserve the positions.
- **Named arguments (options)**: Written as `--名前=値`, for example `--time=1000`. They can appear in any order, and unnecessary ones may be omitted. Some, such as `--wait`, have no value.

On this page, each argument's description states its value or behavior when omitted. Arguments without such a statement cannot be omitted unless otherwise noted. A tag missing required arguments generally does nothing.

For how to write `,`, `"`, or `]` inside an argument, see [Sakura Script escaping](notes_escape.md).
