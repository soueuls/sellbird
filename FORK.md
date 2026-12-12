# soueuls/sellbird

A fork of [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) that adds Treg
(treg.to) as a data source. Keep each change small and upstreamable, so `main` rebases on
upstream: `git fetch upstream && git rebase upstream/main`.

## What the fork adds

- `TREG_TOKEN`: email verification through Treg's routed check (`verify_treg` in
  `sellbird/integrations/email_finder.py`), after the free verifiers.
- `sellbird import` takes a `website` (or `domain`) column and links each person to that company,
  so `sellbird profile` reads its site.

## Running it on Swann's machine

The token comes from the Coeur vault through fnox and is never written to `.env`:

```bash
cd ~/projects/coeur && fnox exec -- zsh -c 'cd ~/projects/sellbird && source .venv/bin/activate && sellbird <command>'
```

`sellbird.local.yaml` (gitignored) holds the real offer and ICP. Why each choice was made, the
list pipeline and its costs: coeur `research/2026-12-12-sellbird-treg-outbound.md` and
coeur#57.

## Next

- A Treg `DiscoveryProvider`: companies hiring engineers, from `treg.companies.jobs.search`.
- An `openai_compatible` brain (OpenRouter, DeepSeek), if Swann chooses it over his subscriptions.
