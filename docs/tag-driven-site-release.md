# Independent product site release

The source contract owns `sem-lang.taiper.org` in the explicit parent zone
`taiper.org`. This Worker is independent from the parent's other site.

## Normal production release

Merge via pull request and wait for both required CI workflows to succeed for
the same main commit. GitHub prepares an archive without Cloudflare credentials
and binds the exact source, target, and every asset hash. Approve only one
protected production run for the exact commit and archive.

The existing `site-production-semantic-language` Environment requires native
reviewers and explicitly allows `main`, without removing its existing tag rule.
Both `SITE_DEPLOY_ENABLED` and `SITE_AUTO_MAIN_DEPLOY_ENABLED` must be `true`.
Keep required PR and CI rules in force without bypass.

- `CLOUDFLARE_WORKER_DEPLOY_TOKEN`: Individual Workers Editor limited to
  `semantic-language-site`, passed only to Wrangler for the write.
- `CLOUDFLARE_OBSERVE_TOKEN`: Workers Metadata Read-Only plus Zone Read and DNS
  Read for `taiper.org`, used to verify the existing production binding,
  rollback metadata, DNS, and disabled preview/worker-subdomain exposure.

The deployment does not create the initial Worker, a domain binding, DNS
records, or a preview. Verify the exact live assets and routes and preserve the
receipt. Do not replay a deployment when its outcome is uncertain. The existing
shared install root and pinned toolchain remain in use.

## Exceptional tag release

The separately approved first push of `site/semantic-language/v<contract version>`
keeps the existing tag workflow, Environment review and
`CLOUDFLARE_DEPLOY_TOKEN`. Main deployments never fall back to that token.
Release artifacts and receipts are retained for 90 days.
