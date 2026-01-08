# version

Manage semantic versions in files containing VERSION marker blocks.

## Installation

The script is installed via symlink:

```bash
sudo ln -sf /ai/scripts/Okusi/version/version /usr/local/bin/version
```

## Usage

```bash
version [OPTIONS] COMMAND [ARGS]
```

### Commands

| Command | Description |
|---------|-------------|
| `get` | Display current version(s) from discovered files |
| `set VERSION` | Set explicit version (e.g., `set 2.0.0`) |
| `bump COMPONENT` | Bump version component (`major`/`minor`/`patch`/`build`) |

### Options

| Option | Description |
|--------|-------------|
| `-d, --directory DIR` | Target directory (default: current) |
| `-f, --file FILE` | Target specific file (can be repeated) |
| `-n, --dry-run` | Show what would be done without changing files |
| `-q, --quiet` | Suppress non-essential output |
| `-v, --verbose` | Verbose output |
| `-V, --version` | Show script version |
| `-h, --help` | Show help message |

### Examples

```bash
version get                    # Show versions in current directory
version set 2.0.0              # Set version to 2.0.0
version bump patch             # Increment patch version
version -d src/ bump minor     # Bump minor in src/ directory
version -f script.sh get       # Get version from specific file
version -n bump major          # Dry-run: show what would change
```

## Marker Block Format

Add this marker block to files you want to manage:

```bash
### VERSION managed by version
declare -- VERSION=1.0.0
###
```

### Supported VERSION Patterns

The tool recognizes these patterns within the marker block:

```bash
VERSION=X.Y.Z
declare -- VERSION=X.Y.Z
declare -r VERSION=X.Y.Z
readonly VERSION=X.Y.Z
```

The original declaration style is preserved when updating.

## Version Format

**Supported:** Semantic versioning `X.Y.Z` or `X.Y.Z.B`

| Component | Description |
|-----------|-------------|
| X | Major version (breaking changes) |
| Y | Minor version (new features) |
| Z | Patch version (bug fixes) |
| B | Build number (optional, auto-increments) |

**Not supported:** Pre-release tags (`-beta`), build metadata (`+build123`)

## Bump Behavior

| Command | Example | Notes |
|---------|---------|-------|
| `bump major` | 1.2.3 → 2.0.0 | Resets minor, patch, build to 0 |
| `bump minor` | 1.2.3 → 1.3.0 | Resets patch, build to 0 |
| `bump patch` | 1.2.3 → 1.2.4 | Resets build to 0 |
| `bump build` | 1.2.3 → 1.2.3.1 | Adds build component if missing |

## BCS Compliance

This script follows the [Bash Coding Standard](../bash-coding-standard/) (BCS):

- 13-step mandatory script structure
- ShellCheck compliant
- Bash 5.2+ features only
- Proper error handling and exit codes

## License

Okusi Associates

#fin
