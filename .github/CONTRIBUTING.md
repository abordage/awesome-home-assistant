# Contributing Guidelines

Thank you for your interest in contributing to this awesome list.

## How to Contribute

**Important:** This README is automatically generated from `repositories.yaml`. Please **DO NOT** edit the README.md directly. Instead, make your changes to the `repositories.yaml` file.

### Adding Repositories

1. **Fork** this repository
2. **Edit** the `repositories.yaml` file
3. **Add** your repository to the appropriate category
4. **Submit** a pull request

## File Structure

All contributions should be made to the `repositories.yaml` file using the following structure:

### Basic Repository Entry

```yaml
categories:
  - name: Category Name
    repos:
      - url: https://github.com/owner/repository-name
```

### Repository with Description (Optional)

```yaml
categories:
  - name: Dashboards
    repos:
      - url: https://github.com/piitaya/lovelace-mushroom
        description: "Cards for mobile-first dashboards"
```

### Category with Description

```yaml
categories:
  - name: Voice
    description: "Local voice satellites, speech, and wake words"
    repos:
      - url: https://github.com/rhasspy/rhasspy
```

### Subcategories

```yaml
categories:
  - name: Dashboards
    subcategories:
      - name: Themes
        repos:
          - url: https://github.com/basnijholt/lovelace-ios-themes
      - name: Charts
        repos:
          - url: https://github.com/kalkih/mini-graph-card
```

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

```
type: summary
```

The summary is an imperative phrase in lowercase, without a final period. One change per commit. Name a repository as `owner/repo`. If the summary does not say why, add a blank line and one sentence.

| Type | Use for |
| --- | --- |
| `feat` | Add a repository or a category |
| `fix` | Correct a description or YAML, or remove a dead or duplicate entry |
| `refactor` | Move or rename, without adding a project |
| `ci` | Change checks or workflows |

```
feat: add owner/repo to Category
fix: shorten owner/repo description to the line limit
refactor: move owner/repo to Category
```

When several repositories move, keep the summary short and list them in the body.

The daily README regeneration is committed as `chore: update README`.

## Guidelines

### Repository Requirements

- **GitHub only**: Only GitHub repositories are accepted
- **Active projects**: Repository should be actively maintained
- **Quality**: High-quality, useful projects
- **Relevant**: Must fit the theme of the awesome list
- **Open source**: The project is open source, and the code is in a public GitHub repository

### Quality Standards

- Repository should have a clear README
- Should be open source
- Must have meaningful commit history
- Should provide value to the community

### Categories

- Use existing categories when possible
- Create new categories only when necessary
- Keep category names clear and descriptive
- Use subcategories for better organization when needed
- A category with subcategories does not also list repositories at its root
- Do not add a subcategory for fewer than three repositories

### Descriptions (Optional)

Leave `description` empty for a new repository. The generator copies the description from GitHub. Add a description in `repositories.yaml` only when the generated line needs a correction.

- Keep descriptions brief and informative
- Focus on what the repository does, not marketing language
- Do not include URLs or Markdown links
- Use sentence case
- End with a period if it's a complete sentence
- Max length is calculated in characters per repository: 95 - 5 - link text - formatted star count. The 5 is the list marker, the space before the name, and the star. Link text is `owner/repo`, or `name` when set. Stars are the current count with a thousands separator (`1,000`). CI prints this maximum for every changed description and comments on the pull request when a changed description is rejected.

## What Happens Next?

1. Your pull request will be reviewed
2. If approved, the changes will be merged
3. The README.md will be automatically regenerated
4. Your contribution will appear in the updated list

---

**Note**: The README.md file is automatically generated. Any manual edits to README.md will be overwritten during the next update.
