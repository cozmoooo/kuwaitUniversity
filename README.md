# Kuwait University mascot concepts

A bilingual concept showcase and voting page for Kuwait University.

## Local preview
Open `index.html` from a simple static server. The page uses only HTML, CSS, and browser JavaScript.

## Voting service
Votes are sent to the existing Cloudflare Worker configured in `config.js`. The Worker must allow this Pages origin for shared voting to work:

- Existing site: `https://cozmoooo.github.io`
- This release: `https://mahmoudabdo-diyar.github.io`

Keep the existing allowlist entry and secrets in Cloudflare. Do not store Worker secrets in this repository.

## Artwork
The group artwork opens the proposal, and the supplied Wahaj artwork is used for the hero concept's portrait wherever concept portraits appear. Context mockups remain as presentation examples.
