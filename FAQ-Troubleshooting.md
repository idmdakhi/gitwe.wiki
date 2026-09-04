# FAQ / Troubleshooting

**Q: What happens if I have a merge conflict during `finish`?**
A: gitwe saves the state. Fix the conflict, `git add .`, then run `gitwe finish --continue`. To abort, run `gitwe finish --abort`.

**Q: How do I use gitwe in CI?**
A: Use `npx gitwe` or the official GitHub Action. See the [CI Guide](https://github.com/idmdakhi/gitwe/blob/develop/docs/user-guide/ci.md).

**Q: How do I customize the workflow?**
A: Edit `.gitwe/gitwe.yaml`. You can define custom branch types, merge targets, and versioning rules.

**Q: Why does `gitwe finish` check if my branch is in sync?**
A: To prevent accidental overwrites. Use `--force` to bypass this check.

**Q: Where can I find the JSON schema?**
A: A public JSON Schema publication is planned for P3. For now, refer to the [Workflow Definition](https://github.com/idmdakhi/gitwe/blob/develop/docs/user-guide/workflow-definition.md).

**Q: Does gitwe support signed commits/tags?**
A: Full support is planned for P2. Contributions welcome!

**Q: Is there a VS Code extension?**
A: Not yet, but a basic extension is planned for P3. We will look at the [git-flow-next extension](https://github.com/gittower/git-flow-next-vs-code-extension) for design cues.
