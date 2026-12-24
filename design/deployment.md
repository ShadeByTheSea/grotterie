# Grotterie deployment design

Status: desired workflow and lessons from a previous project; not implemented.
This document is self-contained and does not depend on that project's files,
playbooks, service names, or configuration. The application stack, operating
system version, and exact Ansible layout remain open decisions.

## Goals

- Use Ansible from the developer/operator's machine to provision and update
  a local development VM and to deploy directly to a remote production host.
- Keep the initial deployment small enough for a single VM, with persistent
  data and uploads, HTTPS, observability, and recoverable backups.
- Keep development and production settings, secrets, and data separate.
- Make provisioning repeatable, and make updates and restores explicit,
  observable, and safe to retry.
- The workflows below describe intended behavior, not commands that already
  exist. Do not copy commands or paths from another application unchanged.

## Local development VM

- Ansible should create or start a local QEMU VM from a cloud image, with
  cloud-init for initial access, then provision it over SSH. Hardware
  acceleration can be used when available. Choose and document a supported
  guest OS and host prerequisites when implementing this workflow.
- Keep the source of truth in the local checkout. Synchronize it into the VM
  with a deliberate tool such as rsync; do not assume a shared mount. Changes
  made only in the VM will not automatically appear on the host.
- Provide separate workflows for first setup, ordinary code/configuration
  updates, VM stop, and explicitly confirmed VM destruction. Stopping should
  preserve the disk; destroying it must clearly warn about data loss.
- The update workflow should synchronize changes, install changed
  dependencies, apply appropriate migrations, refresh caches where needed,
  and restart affected services. If development hot reload is used, it
  observes files after synchronization, not unsynced host edits.
- Forward only the ports needed for local development and bind host-side
  forwards to loopback by default. Local HTTPS may use a development
  certificate; document trust warnings and local service access.

## Direct remote deployment

- An operator selects the desired checkout or release on their own machine.
  Ansible connects over SSH to an existing remote host, provisions it, and
  synchronizes that selected source or a built artifact directly. Do not
  require a Git checkout, server-side Git pull, or a container registry.
- Keep remote inventory and production-only configuration separate from
  development. Never commit secrets, private inventory, certificates, or
  backups; use an appropriate secrets-management mechanism. Ensure logs and
  deployment output do not reveal credentials.
- Provision required packages, services, persistent storage, application
  configuration, TLS, and the database according to the eventual stack.
  Separate deployment privileges from the less-privileged runtime account:
  the application should write only to intended state directories.
- Synchronization must exclude remote configuration, secrets, uploads,
  backups, and other persistent state from deletion or replacement. Do not
  let a source sync overwrite runtime data.
- Offer distinct initial provisioning and routine update workflows. Before an
  update that changes data, take and verify a restorable backup. Surface
  synchronization, build, migration, and health-check failures; do not
  report success if a required step fails. Define rollback and recovery
  behavior before production use.
- Record the version or revision actually deployed, including locally
  modified source when applicable. A local checkout is not automatically a
  signed or reproducible release; release provenance and verification need
  their own design.

## Network and certificates

- Terminate HTTPS at the chosen edge service and expose only required
  public ports. Bind databases and internal services privately by default.
- Support an appropriate certificate strategy for local development and for
  production, including renewal and expiry monitoring. If using ACME,
  verify DNS and challenge reachability before issuance; allow an operator
  to provide certificates where needed.
- Real-time connections and future federation must pass through the same
  intentional network and authentication boundaries as other application
  traffic. The exact proxy and transport are undecided.

## Backups and recovery

- Back up the database, uploaded files, and configuration and keys required
  to restore the site consistently. Backups can contain private messages,
  surprise data, and credentials: restrict access and protect copies in
  transit and at rest.
- Support scheduled on-host backups and an operator-controlled off-host copy.
  Write backups to a temporary location and publish them only after
  completion; prune older backups only after a successful new backup.
  Retention schedules and storage destinations remain configurable.
- Application deletion does not immediately erase data in existing backups.
  Restoring a backup from before an account or circle was deleted may restore
  that data along with other site state; this is site recovery, not a
  guaranteed per-account or per-circle restore. Document backup retention
  and this limitation to operators.
- A restore is destructive: require explicit confirmation, take a safety
  backup first, validate inputs, and document how to restore the data,
  files, configuration, and compatible application version together.
  Rehearse restores in an isolated environment and verify the resulting
  application and permissions; a backup alone is not proof of recovery.
- Migrations can be irreversible. Document version compatibility and
  recovery before running them; do not promise that restoring application
  code alone rolls back a database.

## Operational lessons and future decisions

- Keep provisioning idempotent and prefer dedicated Ansible modules where
  appropriate; distinguish configuration changes from runtime state.
- Make health checks, service logs, backup failures, certificate expiry, and
  storage exhaustion visible to the operator.
- Document exactly which files are generated, which are persistent, and
  where operators change settings. Avoid editing generated configuration by
  hand.
- Decide supported host and guest platforms, VM resource defaults,
  synchronization and build strategy, application services, backup
  retention, certificate automation, secrets management, and upgrade
  compatibility during implementation.
