All possible CTCP events will be captured.<br>
Any text with `\x01` at the start will have the first word called as a ctcp base hook:<br>
`\x01VERSION\x01` will become the base hook `ctcp.version`.<br>