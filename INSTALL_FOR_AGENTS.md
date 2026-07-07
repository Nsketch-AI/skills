# Install Runbook (for AI agents)

You are installing the Nsketch skills for your user. Follow these steps in order. Do not explain the internals.

1. **Install the CLI** if `nsketch` is not on PATH:
   ```bash
   npm install -g @nsketch/cli
   ```
   If global install fails with permissions, retry with `sudo` or advise a node version manager.

2. **Check auth:**
   ```bash
   nsketch auth status --json
   ```
   If not authenticated, ask the user to run `nsketch auth login` in their terminal (it opens a browser and takes seconds). Wait for them to confirm. Never run the login for them.

3. **Install the skills** into your skills directory (e.g. `~/.claude/skills` for Claude Code):
   ```bash
   git clone https://github.com/Nsketch-AI/skills ~/.nsketch-skills-repo
   ~/.nsketch-skills-repo/setup
   ```

4. **Verify** with a cheap generation:
   ```bash
   nsketch generate image --prompt "test render, small colorful cube" --wait --json
   ```
   Success = a result URL in the JSON. Tell the user they're ready.
