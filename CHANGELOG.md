# 🔖 Changelog

## Unreleased

## v1.0.0 (2026-12-04)

Features:

- Support version `8.x` of the `google` Terraform provider.

## v0.4.0 (2026-02-05)

Features:

- Support configuring a timeout for field create and update operations.

## v0.3.2 (2025-10-16)

Chores:

- Bump google provider supported versions.

## v0.3.1 (2024-08-30)

Chores:

- Upgrade compatible `google` provider versions to support `6.*.*`.

## v0.3.0 (2024-04-09)

Features:

- Expose the `database` variable. It defaults to `(default)`.

## v0.2.1 (2024-02-21)

Chores:

- Upgrade compatible `google` provider versions to support `5.*.*`.

## v0.2.0 (2023-07-28)

Features:

- Expose the `gcp_project_id` variable.

## v0.1.0 (2023-07-26)

Features:

- Implement the `single_field_index_exemptions` to easily remove indexes from single fields in a collection.
- Implement the `expire_soft_deleted_documents` to define the TTL policy on the related "soft-deleted documents" collection.
