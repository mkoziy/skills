---
name: mkz-md-copy
description: Format the final answer as markdown and copy it to the clipboard. Use when the user says "copy as markdown", "md copy", "copy formatted", "clipboard", or wants the session's final answer formatted and copied.
allowed-tools: Bash
disable-model-invocation: true
---

# Markdown Copy

Extract the final answer from this session. Convert it to correct markdown format. Copy it to the clipboard.

## Formatting Rules

1. **No heading elements** (`#`, `##`, etc.) — use **bold** for section titles
2. Convert all ASCII tables to correct markdown tables
3. Use *italic* for emphasis and minor notes
4. Keep code blocks, with correct language tags
5. Keep bullet lists and numbered lists
6. Remove all leading spaces and bullet headers (bullet-style)
7. Give the content a good descriptive title (as bold text, not as a heading)

## Workflow

1. Identify the final answer/response in this session.
2. Format it with the rules above.
3. Write the formatted text to a timestamped temp file:
```bash
tmpfile="/tmp/claude-md-copy-$(date +%s).txt"
cat > "$tmpfile" << 'EOF'
<formatted content>
EOF
```
4. Copy it to the clipboard and remove the temp file:
```bash
if [[ "$OSTYPE" == "darwin"* ]]; then
    pbcopy < "$tmpfile"
elif command -v xclip &> /dev/null; then
    xclip -selection clipboard < "$tmpfile"
elif command -v xsel &> /dev/null; then
    xsel --clipboard --input < "$tmpfile"
else
    echo "No clipboard tool found" >&2
fi
rm -f "$tmpfile"
```
5. Tell the user that the copy was successful, and give the character count.
