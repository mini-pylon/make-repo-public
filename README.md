# make-repo-public

An agent skill for safely making a private repository public, transferring it to another owner, or publishing filtered/fresh history under a new name—without leaking paths, secrets, or private docs.

## With an agent

```bash
npx skills add mini-pylon/make-repo-public
```

## Included helper

- `scripts/check-history` — scans every reachable commit, tree, message, tag, author/committer identity, and ref for home paths (`/Users/...`, `/home/...`, `~/`), private paths, and custom regex patterns—reporting locations and rule names without printing leaked text.

## Layout

```text
skills/
└── make-repo-public/
    ├── SKILL.md
    ├── checklist.md
    └── scripts/
        └── check-history
```

## License

[MIT](LICENSE)
