# File Browser Access Control Rules

> [!NOTE]
> Requires version 0.8.0 or greater


This document explains how access control rules work in FileBrowser Quantum, including how rules are inherited, how they can be overridden, and how caching affects them.

> [!WARNING]
> FileBrowser Quantum access rules differ entirely from those in the original FileBrowser, and the rules do not carry over and need to be recreated if migrating from the OG filebrowser.

## How Access Rules Work

The Directory-level Access control is managed through a system of "allow" and "deny" rules that are created based on users or groups for specific directories. When a user tries to access a file or directory, the system checks for rules in the following order:

1.  **Direct Path Check:** The system first looks for rules that apply directly to the file or directory being accessed.
2.  **Recursive Parent Directory Check:** If no rules are found for the direct path, the system recursively checks the parent directories, moving up the directory tree until it finds a matching rule or reaches the root.
3.  **Default to Allow:** If no rules are found all the way up to the root, access is granted by default.

## Rule Precedence and Overriding

The more specific a rule is, the higher its precedence. This means a rule on a subdirectory will always override a rule on its parent directory.

### Deny Rules Take Precedence

If a user is on a "deny" list for a specific path, they will be denied access, even if they are on an "allow" list for the same path. This is the highest-priority rule. However, allow rules can override deny rules if they are more narrowly scoped. See below.

### Allow Rules as Whitelists

If a path has **any** "allow" rules, it functions as a whitelist. This means that for a user to gain access, they *must* be on the "allow" list. Any user not on the "allow" list will be denied access, unless they are also on a "deny" list (in which case they are still denied).

## Examples

### Example 1: Basic Deny

-   **Rule:** Deny user `graham` access to `/`.
-   **Result:** `graham` cannot access any files or directories.

### Example 2: Overriding a Deny with an Allow

-   **Rule 1:** Deny user `graham` access to `/`.
-   **Rule 2:** Allow user `graham` access to `/subpath`.
-   **Result:** `graham` can only access the `/subpath` directory and its subdirectories. Access to all other directories is denied.

### Example 3: Allow Rule as a Whitelist

-   **Rule:** Allow user `bob` access to `/vip`.
-   **Result:**
    -   `bob` can access `/vip`.
    -   Any other user (e.g., `alice`) will be **denied** access to `/vip` because they are not on the allow list.

## Caching

To improve performance, access control decisions are cached.

-   **Cache Period:** Rules are cached for **1 minute**.
-   **Manual Cache Clearing:** The cache is automatically cleared whenever a rule is created, updated, or deleted. This ensures that changes to rules are reflected immediately.

This caching mechanism means that for up to a minute after a rule change, old permissions might still be in effect if the cache hasn't been cleared manually by another rule change.