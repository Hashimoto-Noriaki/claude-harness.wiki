### 事象
```
~/git/claude-harness/claude-harness (chore/harness) claude
Error: claude native binary not installed.

Either postinstall did not run (--ignore-scripts, some pnpm configs)
or the platform-native optional dependency was not downloaded
(--omit=optional).

Run the postinstall manually (adjust path for local vs global install):
  node node_modules/@anthropic-ai/claude-code/install.cjs

Or reinstall without --ignore-scripts / --omit=optional.

```

### 解決策
```
~/git/claude-harness/claude-harness (chore/harness) npm install -g @anthropic-ai/claude-code --allow-scripts=@anthropic-ai/claude-code

changed 2 packages in 2s
~/git/claude-harness/claude-harness (chore/harness) nodenv rehash
~/git/claude-harness/claude-harness (chore/harness) claude --version
2.1.266 (Claude Code)
~/git/claude-harness/claude-harness (chore/harness) 
~/git/claude-harness/claude-harness (chore/harness) 
```
