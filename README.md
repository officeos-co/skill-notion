# @officeos/skill-notion

Notion integration skill for [Office OS](https://github.com/officeos-co) — search, read, create, and manage pages, blocks, databases, and to-do items.

## Install

```bash
eaos skill install notion
```

Or from the Office OS dashboard under **Skills > Install**.

## Actions

- `search` — Search pages and databases
- `read_page` — Read a page's content
- `create_page` — Create a new page
- `list_blocks` — List child blocks of a page or block
- `add_block` — Add a block to a page
- `update_block` — Update an existing block
- `delete_block` — Delete a block
- `add_todo` — Add a to-do item
- `update_todo` — Update a to-do item
- `query_database` — Query a Notion database

## Credentials

- **Integration Token** — Create at [notion.so/my-integrations](https://www.notion.so/my-integrations)

## Development

```bash
npm install
# Skill is defined in skill.ts using @officeos/skill-sdk
```

## License

MIT
