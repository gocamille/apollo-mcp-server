# apollo-mcp-server Development Patterns

> Auto-generated skill from repository analysis

## Overview

The apollo-mcp-server is a Rust-based MCP (Model Context Protocol) server that provides GraphQL schema introspection and querying capabilities for Apollo Studio. This codebase follows a structured workflow pattern with changeset-based release management, emphasizing proper change tracking and documentation for all modifications.

## Coding Conventions

### File Naming
- Use camelCase for file names
- Rust source files follow standard `.rs` extension
- Changeset files use descriptive names: `.changeset/[type]_[description].md`

### Import Style
```rust
// Mixed import style observed - prefer standard Rust conventions
use std::collections::HashMap;
use serde::{Deserialize, Serialize};
use crate::auth::valid_token;
```

### Commit Messages
- Use conventional commit prefixes: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `ci:`, `test:`
- Keep messages around 50 characters average
- Examples:
  - `feat: add JWT token validation`
  - `fix: resolve auth header parsing issue`
  - `chore: update dependencies to latest versions`

## Workflows

### Release Preparation
**Trigger:** When ready to cut a new release
**Command:** `/prepare-release`

1. Update version numbers in `Cargo.toml` and `Cargo.lock`
2. Update `CHANGELOG.md` with new version and changes
3. Update installation scripts in `scripts/nix/install.sh` and `scripts/windows/install.ps1`
4. Update `server.json` with new version information
5. Update documentation in `docs/source/run.mdx`
6. Remove processed changeset files from `.changeset/` directory
7. Commit all changes with message: `chore: prepare release v[version]`

### Changeset Workflow
**Trigger:** When making a change that should be included in release notes
**Command:** `/add-changeset`

1. Create a new changeset file in `.changeset/` directory:
   ```markdown
   ---
   "apollo-mcp-server": patch
   ---
   
   Brief description of the change
   ```
2. Make the actual code changes in relevant source files
3. Commit both changeset and code changes together
4. Use appropriate commit prefix based on change type

### Bug Fix Implementation
**Trigger:** When fixing a reported bug or issue
**Command:** `/fix-bug`

1. Create changeset file describing the fix:
   ```markdown
   ---
   "apollo-mcp-server": patch
   ---
   
   Fix [specific issue description]
   ```
2. Implement the fix in `crates/apollo-mcp-server/src/` files
3. Add or update tests to cover the fixed scenario
4. Commit with message: `fix: [brief description of fix]`

### Authentication Feature Development
**Trigger:** When working on OAuth, JWT, or auth-related functionality
**Command:** `/update-auth`

1. Update authentication implementation in:
   - `crates/apollo-mcp-server/src/auth.rs`
   - `crates/apollo-mcp-server/src/auth/valid_token.rs`
2. Update authentication documentation in `docs/source/auth.mdx`
3. Create changeset for tracking changes
4. Add tests for new authentication scenarios
5. Commit with message: `feat: [auth feature description]` or `fix: [auth issue]`

### Dependency Updates
**Trigger:** When dependencies need to be updated (often automated)
**Command:** `/update-deps`

1. Update dependency versions in `Cargo.toml` files:
   - Root `Cargo.toml`
   - `crates/apollo-mcp-server/Cargo.toml`
   - Other crate-specific `Cargo.toml` files
2. Run `cargo update` to update `Cargo.lock`
3. Fix any breaking changes in source code
4. Update related configurations if needed
5. Create changeset if user-facing changes
6. Commit with message: `chore: update dependencies`

## Testing Patterns

### Test Structure
- Test files follow pattern: `*.test.ts` (though framework not clearly detected)
- Tests should cover authentication scenarios thoroughly
- Include integration tests for MCP server functionality

### Example Test Organization
```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_auth_token_validation() {
        // Test implementation
    }
    
    #[test]
    fn test_graphql_schema_introspection() {
        // Test implementation
    }
}
```

## Commands

| Command | Purpose |
|---------|---------|
| `/prepare-release` | Prepare and publish a new release version |
| `/add-changeset` | Add changeset file for tracking changes before release |
| `/fix-bug` | Fix a bug with proper change tracking |
| `/update-auth` | Develop or modify authentication-related features |
| `/update-deps` | Update Rust crate dependencies |