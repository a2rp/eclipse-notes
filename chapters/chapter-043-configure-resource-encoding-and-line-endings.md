# Chapter 043 — Configure Resource Encoding and Line Endings

Text encoding maps characters to bytes. Use a consistent encoding such as UTF-8 for source and text resources so non-English characters are preserved across machines. Line endings mark the end of each text line; operating systems and Git settings may represent them differently. A team should agree on repository rules to avoid noisy diffs.

Eclipse has workspace and project resource encoding settings. A project can override the workspace default. If text displays as question marks or garbled symbols, check the encoding before retyping it. For source files, ensure the compiler and resource-reading code use compatible encodings.

## Worked examples

**Example 1 — Store Hindi text.** Save `String message = "नमस्ते";` as UTF-8, then run and inspect the Console's display support.

**Example 2 — Set project encoding.** Open project Properties > Resource and choose UTF-8 for the project if appropriate.

**Example 3 — Normalize line endings.** Configure repository attributes and editor settings so different systems do not rewrite every line unnecessarily.

## Exercises with answers

1. What setting should you check when characters appear corrupted? **Answer:** The file's text encoding and the program's decoding configuration.
2. Do different line endings necessarily mean code behavior changed? **Answer:** No, but they can create noisy diffs and affect some tools.

## Coding challenge — Preserve a Unicode message

Create a source file with `System.out.println("नमस्ते, Java!");`, save using UTF-8, and run it.

**Solution:** Set the project/file encoding to UTF-8, save, and run. The Console should display the intended characters if its font and output encoding support them.

Do not change a file's encoding blindly; first confirm the current encoding so you do not corrupt existing text.

## References

- [Text file encoding preferences](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/reference/ref-27.htm)
