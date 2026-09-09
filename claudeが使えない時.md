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
npm uninstall -g @anthropic-ai/claude-code
npm install -g @anthropic-ai/claude-code
nodenv rehash          # shim を貼り直す(これを忘れると古いまま)
claude --version       # 確認
```
