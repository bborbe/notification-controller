# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.21, github.com/bborbe/errors to v1.7.4, github.com/bborbe/http to v1.29.3, github.com/bborbe/kafka to v1.31.0, github.com/bborbe/kv to v1.21.34, github.com/bborbe/log to v1.7.13, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.4, github.com/bborbe/service to v1.12.5, github.com/bborbe/time to v1.27.33, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.8.8

- chore: update Go to 1.27.5 and github.com/bborbe/cqrs to v0.6.20, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.1, github.com/bborbe/kafka to v1.30.6, github.com/bborbe/kv to v1.21.33, github.com/bborbe/log to v1.7.12, github.com/bborbe/notification to v0.7.15, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.32, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.8.7

- chore: update github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/http to v1.28.3, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/kv to v1.21.32, github.com/bborbe/log to v1.7.11, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.8.6

- chore: update github.com/bborbe/cqrs to v0.6.18, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/kafka to v1.30.4, github.com/bborbe/kv to v1.21.31, github.com/bborbe/log to v1.7.10, github.com/bborbe/notification to v0.7.13, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30

## v0.8.5

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v0.8.4

- chore: remove 24 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)
- chore: install Trivy from a pinned release tarball in CI so the job no longer depends on the retired apt-key helper

## v0.8.3

- chore: update Go to 1.27.4 and github.com/bborbe/cqrs to v0.6.16, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/log to v1.7.9, github.com/bborbe/notification to v0.7.12, github.com/bborbe/time to v1.27.28

## v0.8.2

- fix: Keep the TeamVault password out of the `jq` process argv in `hack/build-cluster-bootstrap.sh` — it is rendered via `--rawfile` instead of `--arg pass`, so it is no longer readable through `ps` or `/proc/<pid>/cmdline` on a shared build host; and replace the `sed`-pipeline key extraction with an `awk` single-pass form, so a second `teamvaultUser` occurrence can no longer abort the script with SIGPIPE under `pipefail` before its own error message.

## v0.8.1

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/kv to v1.21.29, github.com/bborbe/log to v1.7.8, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.27

## v0.8.0

- feat: Add a `BUILD_TARGET` dispatch to `Makefile.docker` so `make build` routes to a Kubernetes build Job when set to anything other than `local`, requires an explicit `VERSION` on that path, and makes `upload`/`clean` no-ops there; the local arm and `buca` are unchanged.

## v0.7.3

- chore(dark-factory): worktree workflow with PR delivery

## v0.7.2

- chore: update github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/kv to v1.21.28, github.com/bborbe/log to v1.7.6, github.com/bborbe/notification to v0.7.11, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.7.1

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.7.0

- feat: add `TelegramThrottle`, a soft channel-level rate limit on the Telegram lane. A throttled notification arriving with no open window is delivered immediately and opens a 5-minute window; further ones inside it are buffered and flushed as **one** coalesced message at the window edge, so a burst of manager gates arrives as at most two messages instead of one per gate. `account-loss-limit` and `account-profit-limit` bypass the throttle entirely — never buffered and never advancing a window, so a trading alert can be neither delayed nor able to suppress a gate queued behind it. The limit is deliberately soft: a burst straddling the window edge yields one extra message, because the post-flush arrival is a fresh leading edge. Windows are keyed per (chat, bot) rather than per chat, so an escalation is never coalesced onto the bot that must keep alerting. The buffer is in memory, so a pod restart loses a batch that has not yet flushed.
- docs: correct the notification-type strings named in the v0.6.0 entry below. It said `account-hit-loss-limit` and `account-hit-profit-limit`; those are the **Go constant identifiers** (`AccountHitLossLimitNotificationType`), not the values that travel on the wire. The wire strings are `account-loss-limit` and `account-profit-limit` — no `hit` — per the `NotificationType` const block in `github.com/bborbe/notification`, which is the only authority for them. The fix described in v0.6.0 is real and verified end-to-end on dev; only the names used to describe it were wrong. Corrected here rather than in place because a released section is immutable. Anyone reproducing the verification from the v0.6.0 wording will otherwise publish the wrong type and get `validate Type failed: notificationType(account-hit-loss-limit) is invalid`, which reads as a routing regression rather than a typo.

## v0.6.0

- feat: add `TelegramBotRouting`, mapping each notification type to the bot that delivers it, and stamp the resolved bot on the outgoing `SendCommand`. A chat id cannot identify a bot — for a private chat it is the recipient's own user id — so which bot sends a message is a separate axis from which chat it reaches.
- feat: add `TELEGRAM_NOISE_BOT`, naming the bot that carries machine noise. `agent-escalation` routes to it; every other type stays on the default bot. Empty (the default) keeps all types on the original bot, so an unconfigured deployment is unchanged.
- fix: route `account-hit-loss-limit` and `account-hit-profit-limit` to the telegram chat. Both were listed as deliberately unrouted and never reached the phone, though they are human-decision types that should. They now arrive on the default bot alongside `pending-approval`.
- docs: state in both routing tables that `TelegramChatRouting` owns the chat and `TelegramBotRouting` owns the sender, and that `notification.Target` overrides the chat only — never the bot, which would let a producer move an escalation onto the bot that must keep alerting.
- chore: bump `github.com/bborbe/notification` to v0.7.0 for the `Bot` field on `SendCommand`.

## v0.5.0

- feat: add telegram notification handler as the second entry of the handler list

## v0.4.0

- feat: explicit notification type → Discord channel routing table (replaces the switch-with-default; unlisted types now fail instead of silently falling back)

## v0.3.1

- chore: bump github.com/bborbe/notification to v0.3.0 (adds gchat-relevant notification type)

## v0.3.0

- fix: rebuild image from post-bump tree (v0.2.0 image was built from pre-bump code and lacks go-release type support)

## v0.2.0

- bump github.com/bborbe/notification to v0.2.0 (adds go-release notification type support)

## v0.1.0

- feat: extract notification controller service from trading monorepo (consumes notification topic, routes to channel handlers)
