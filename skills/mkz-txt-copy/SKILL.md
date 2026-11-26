---
name: mkz-txt-copy
description: Copy generated text content to the clipboard. Use when the user asks to "copy this", "copy to clipboard", "save to clipboard", or after you create emails, messages, letters, or other text content that the user must share.
allowed-tools: Bash
disable-model-invocation: true
---

# Copy Text to Clipboard

Copy generated text content to the clipboard through a timestamped temp file.

## Activation Triggers

- "copy this", "copy to clipboard", "save to clipboard"
- "copy the email", "copy the message", "copy the letter"
- After you generate text content, when the user shows that they want to use it
- "I need to paste this", "put it in clipboard"

## Workflow

1. Identify the text content to copy (recently generated, or specified by the user).

2. Write it to a timestamped temp file:
```bash
tmpfile="/tmp/claude-txt-copy-$(date +%s).txt"
cat > "$tmpfile" << 'EOF'
<content here>
EOF
```

3. Copy it to the clipboard and remove the temp file:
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

4. Tell the user: "Copied to clipboard (N characters)"

## Notes

- Use `cat` with a heredoc and a single-quoted EOF to keep the exact content.
- The temp file name has a timestamp, so that two invocations do not use the same file.
- The script removes the temp file after the clipboard copy.
