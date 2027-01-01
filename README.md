# p6m7g8-actions/p6-shell-lint

- [p6m7g8-actions/p6-shell-lint](#p6m7g8-actionsp6-shell-lint)
  - [Inputs](#inputs)
  - [Usage](#usage)

Composite action that runs ShellCheck on the shell scripts of the calling repository.

## Inputs

| Input | Description | Required | Default |
| ----- | ----------- | -------- | ------- |
| `shellcheck` | Run shellCheck (true/false) | no | `true` |
| `ignore_paths` | Space-separated paths/globs to skip | no | empty |

## Usage

```yml
      - name: Lint Shell
        uses: p6m7g8-actions/p6-shell-lint@main
```
