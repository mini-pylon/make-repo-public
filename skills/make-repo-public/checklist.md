# make-repo-public checklist

Commands for each step of `SKILL.md`. `OLD` is `<old-owner>/<name>`, `NEW`
is `<new-owner>/<name>`, `DOCS` is `<owner>/<name>-docs`, and `CH` is
`scripts/check-history` next to this file. Every scratch clone goes under
`$TMPDIR`, never inside the working checkout.

## 2. Inventory

```bash
git clone --mirror https://github.com/OLD.git "$TMPDIR/scan.git"
CH "$TMPDIR/scan.git" --private docs          # add --private per private path
gh repo view OLD --json visibility,description,homepageUrl,repositoryTopics
gh api repos/OLD --jq .id                     # compare with the NEW id below
gh api repos/NEW --jq .id                     # 404: free; same id as OLD: a GitHub redirect, not a taken name
gh release list -R OLD
gh workflow list -R OLD                       # then grep the files for `release:` and `published`
gh api repos/OLD/environments
gh api repos/OLD/environments/<env>/deployment-branch-policies
gh label list -R OLD
gh issue list -R OLD --state open
grep -rn "OLD" <other checkouts> --include='*' -l    # README, pyproject.toml, package.json, CI, sites
```

A `--mirror` clone brings `refs/pull/*` too, so the scan covers commits only
a pull request holds. `check-history` prints locations and rule names, never
the matched text; repeat that in every report.

## 3. Split private documents (if applicable)

```bash
git clone https://github.com/OLD.git "$TMPDIR/docs-split"   # from the branch holding the most documents
cd "$TMPDIR/docs-split" && git filter-repo --path docs
gh repo create DOCS --private
git push https://github.com/DOCS.git 'refs/heads/*:refs/heads/*'
```

Add `docs/` (or your private paths) to the public repository's `.gitignore`
so a later private document cannot land there.

## 4. Build the public history

```bash
git clone https://github.com/OLD.git "$TMPDIR/public"
cd "$TMPDIR/public"
git filter-repo --path docs --invert-paths            # one --path per private path
git filter-repo --replace-message <expressions-file>  # when a message leaks: lines `literal==>replacement` or `regex:...==>...`
CH "$TMPDIR/public" --private docs                    # must exit 0
```

`--replace-message` is the operator-visible fix for a message hit; have
the operator inspect the flagged commit locally and write the
`<expressions-file>` in `$TMPDIR` (or apply a rule-based `regex:` pattern)
so raw secret values never enter agent context. Do not paste leaked text
into the report or commit the expressions file; it stays in `$TMPDIR`.
For a fresh start instead:
`git checkout --orphan fresh && git commit -m "Initial commit"` after
removing the private paths, then check it the same way.

## 5. Push private

```bash
gh repo create NEW --private --description "<description>"
git push https://github.com/NEW.git 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
git clone --mirror https://github.com/NEW.git "$TMPDIR/verify.git" && CH "$TMPDIR/verify.git" --private docs
gh repo edit NEW --add-topic <topic>                  # one per topic
gh label create <name> -R NEW --color <hex> --description "<text>"
gh workflow disable <publish-workflow> -R NEW         # every workflow on `release: published`
gh release create <tag> -R NEW --title "<title>" --notes-file <notes>   # links rewritten from OLD to NEW
gh workflow enable <publish-workflow> -R NEW
gh issue create -R NEW --title "<title>" --body-file <body>   # issues only move between repos of one owner
```

Environments and their deployment branch policies are recreated with
`gh api -X PUT repos/NEW/environments/<env>` and
`gh api -X POST repos/NEW/environments/<env>/deployment-branch-policies -f name='v*' -f type=tag`,
or listed for the operator. Recreated releases show the new date. Closed
issues and pull request discussions stay behind.

## 7. Go public

```bash
gh repo edit NEW --visibility public --accept-visibility-change-consequences   # in place: OLD
gh api -X POST repos/OLD/transfer -f new_owner=<new-owner>                      # transfer
```

Some permission modes refuse the transfer call; hand it to the operator as
a paste-ready block.

## 8. After

```bash
gh repo archive OLD --yes                             # or edit --visibility private, or leave it
git -C <checkout> branch -m main main-before-public
git -C <checkout> remote set-url origin https://github.com/NEW.git
git -C <checkout> fetch --tags --force origin
git -C <checkout> switch -c main --track origin/main
```

- Making the old repository private breaks every external link to it; a
  transfer keeps GitHub's redirect.
- PyPI and similar registries change project links only on the next
  upload; until then they point at the old repository.
- A trusted publisher (PyPI, npm) names owner, repository, workflow and
  environment: the operator adds the new one.
- A Homebrew tap that moves needs its CI changed: setup-homebrew links the
  checkout as `<owner>/tap`.
