---
title: Claude Code Actions
---

## Claude Code Actions


* allowed_bots
    * kl
        o

## Permissions

```
Warning: The github_ci MCP server requires 'actions: read' permission. Skipping CI server installation. To enable CI status checks, add 'actions: read' to your workflow permissions. See: https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token
```


## With bedrock

- ANTHROPIC_API_KEY is not required
- github app is required
    - contents: read and write
    - issues: read and write
    - pull-request: read and write
    - actions: read
    - organization:
    -

```
Checking permissions for actor: 
GET /repos/{owner}/{repo}/collaborators/{user}/permission - 404 with id  in 176ms
Error: Failed to check permissions: HttpError: Not Found - https://docs.github.com/rest/collaborators/collaborators#get-repository-permissions-for-a-user
Error: Action failed with error: Failed to check permissions for : HttpError: Not Found - https://docs.github.com/rest/collaborators/collaborators#get-repository-permissions-for-a-user
Error: Process completed with exit code 1.
```

```yaml
# For AWS Bedrock with OIDC
- name: Configure AWS Credentials (OIDC)
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
    aws-region: us-west-2

- name: Generate GitHub App token
  id: app-token
  uses: actions/create-github-app-token@v2
  with:
    app-id: ${{ secrets.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}

- uses: anthropics/claude-code-action@v1
  with:
    use_bedrock: "true"
    claude_args: |
      --model anthropic.claude-4-0-sonnet-20250805-v1:0
    # ... other inputs

  permissions:
    id-token: write # Required for OIDC
```

## Tips

- track_progress does not work on some events such as workflow_dispatch
- Alos, some options do not work on some events, which is not documented
- claude-code-actions sometimes hangs. Installing claude-code and 


## Bedrock

```yaml
name: rw-claude-code

on:
  workflow_call:
    inputs:
      prompt:
        required: true
        type: string

permissions:
  contents: write
  pull-requests: write
  issues: write
  id-token: write
  actions: read

jobs:
  claude-code:
    name: claude-code
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    env:
      AWS_REGION: us-east-1
    steps:
      - name: checkout
        uses: actions/checkout@6

      # TODO: anthropics/claude-code-action should install claude code in the step.
      # However, the installation step hangs indefinitely in this workflow.
      - name: install-claude-code
        run: curl -fsSL https://claude.ai/install.sh | bash -s -- 2.1.91

      - name: github-app-token
        id: github-app-token
        uses: actions/create-github-app-token@v3
        with:
          app-id: ${{ secrets.APP_ID }} # app_id
          private-key: ${{ secrets.APP_SECRET }}
          repositories: |
            your-repository

      - name: configure-aws-credentials
        uses: aws-actions/configure-aws-credentials@6
        with:
          role-to-assume: ${{ vars.ROLE_TO_ASSUME }}
          aws-region: us-east-1

      - uses: anthropics/claude-code-action@1
        with:
          github_token: ${{ steps.github-app-token.outputs.token }}
          track_progress: true
          use_sticky_comment: true
          path_to_claude_code_executable: /home/runner/.local/bin/claude
          claude_args: |
            --debug
            --max-turns 1
            --allowedTools "Skill,mcp__github_inline_comment__create_inline_comment,Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*),Bash(gh pr review:*),Bash(gh pr checkout:*)"
          use_bedrock: true
          prompt: ${{ inputs.prompt }}
```


## Reference
* https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md
