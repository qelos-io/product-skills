# product-skills

Generate PRODUCT_HANDOVER sitemap for product managers.

## Install

```bash
npx skills add qelos-io/product-skills
```

Or use directly:

```bash
npx skills use qelos-io/product-skills
```

## Commands

### `/init-product-handover`
Create PRODUCT_HANDOVER from scratch. Analyzes entire repository and generates complete sitemap.

```
/init-product-handover
```

### `/handover-product-update`
Update existing PRODUCT_HANDOVER with changes since last commit to the docs.

```
/handover-product-update
```

- Finds last commit that modified PRODUCT_HANDOVER/
- Diffs code changes since then
- Identifies new/modified/removed features
- Updates documentation accordingly

### `/handover-product-branch`
Preview documentation changes for current branch vs main.

```
/handover-product-branch
```

- Compares current branch (including uncommitted changes) to main/master
- Creates PRODUCT_HANDOVER_BRANCH/ preview directory
- Shows diff report of proposed changes
- Use `--apply` flag to apply changes to actual PRODUCT_HANDOVER/

## Output

Creates `PRODUCT_HANDOVER/` directory with hierarchical PRODUCT.md files describing user-facing capabilities.

```
PRODUCT_HANDOVER/
├── PRODUCT.md           # Root: entire product in 1-2 sentences
├── api/
│   ├── PRODUCT.md       # API capabilities overview
│   ├── todos.md         # Todos REST endpoints
│   └── auth.md          # Auth endpoints (login, register)
└── frontend/
    ├── PRODUCT.md       # Frontend capabilities overview
    ├── todos/
    │   └── PRODUCT.md   # Todos screen: table, filters, fields
    └── create-todo/
        └── PRODUCT.md   # Create modal: fields, validation
```

## Structure

- `SKILL.md` - Main skill definition with usage instructions
