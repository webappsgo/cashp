# Feature Rules (PART 18–23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never use an external cron/scheduler for application tasks.
- Never claim an email was delivered when SMTP is absent or delivery failed.
- Never weaken backup verification, restore authorization, data-preservation, or update checksum/rollback safeguards.
- Never use GeoIP as the sole access-control decision or expose secrets/personal data through metrics or notifications.
- Never emit unbounded/high-cardinality metric labels or let scheduled work overlap outside its lock contract.

## CRITICAL — ALWAYS DO

- Provide the required notification/email, built-in scheduler, GeoIP, metrics, backup/restore, and update behavior.
- Persist scheduler state, bound execution, recover panics, use documented retry/locking behavior, and expose operations through required admin/API surfaces.
- Detect configured SMTP and report availability accurately; honor channel configuration and user preferences.
- Verify backup archives before restore, preserve a recoverable prior state, and follow confirmation, maintenance, drain, and recovery rules.
- Verify update checksums before replacement; use atomic replacement and recoverable rollback on every supported platform.
- Keep operator controls and operational status observable through the specified interfaces.
- Route `maintenance_entered` and `self_healing_exhausted` only to `contact.admin.email` without database dependence; implement `maintenance_recovered`.

## Key rules

- GeoIP sources, licenses, attribution, update cadence, and country presets follow PART 20; geographic information is only a risk signal.
- Metrics use the required names and access controls, and omit credentials and high-cardinality personal values.
- On Windows rollback, persist `update.rollback_started`, then `update.rolled_back` or `update.rollback_failed`; send `update_failed` once from that persisted marker.
- Scheduled tasks use the built-in scheduler and its persistent state/cluster locking contract; external schedulers are prohibited.
- Notifications and email text are localized; required security events cannot be disabled by user preferences.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| What schedules application tasks? | The built-in persistent scheduler; external cron/schedulers are prohibited. | PART 19, Scheduler |
| What does GeoIP decide? | It is a risk signal, never the sole access-control decision. | PART 20, Policy |
| How are jobs coordinated? | Persist state, bound execution, recover panics, and use the prescribed lock/cluster contract. | PART 19, Jobs |
| What must restore do first? | Verify the archive and authorization, preserve recoverable prior state, and obey maintenance/drain rules. | PART 22, Restore |
| What must update do before replacement? | Verify checksum and use atomic, recoverable replacement/rollback on each supported OS. | PART 23, Update |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Built-in scheduler | The server-owned persistent task engine and its locking/state contract. |
| GeoIP risk signal | Country/region lookup used as one input to policy, not an authorization result. |
| Backup manifest | Metadata and integrity information used to verify an archive before restore. |
| Rollback marker | Persisted update state used to recover and emit one failure notification. |
| Required notification | A security/operational event that user preferences cannot disable. |

## QUICK REFERENCE

| Feature | Rule |
|---|---|
| Email | Report configured/delivered state accurately; localize message content and preserve required events. |
| Metrics | Use required names/access controls; avoid secret and high-cardinality personal labels. |
| Backups | Verify, authorize, preserve previous data, and make failure/recovery visible. |
| Updates | Verify checksums, atomically replace, and restore safely on all target platforms. |
| Notifications | Keep admin-only fallback routing independent of database availability where specified. |

---

For complete details, see AI.md PART 18–23.
