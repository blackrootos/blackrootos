# Blackroot OS

Blackroot OS is a Solana-native operating system environment built on top of Ubuntu/Debian Linux.
It provides system-level Solana tooling, development environments, and infrastructure primitives for building and operating Solana applications.

## What Blackroot OS Is

Blackroot OS is a configured Linux distribution that integrates Solana tooling and development environments as first-class system components. It is built on the stable foundation of Ubuntu/Debian and adds:

- Pre-configured Solana CLI and development tools
- System-level Solana environment variables and paths
- Custom shell themes and system branding
- Documentation and tooling for Solana development workflows


## Installation

```bash
git clone https://github.com/blackroot-os/blackroot-os.git
cd blackroot-os
sudo ./scripts/install-blackroot.sh
```

For Solana tooling installation:

```bash
sudo ./scripts/install-solana-stack.sh
```

## Requirements

- Ubuntu 20.04+ or Debian 11+
- Root or sudo access
- Internet connection for package installation

## Documentation

- [Overview](docs/overview.md) - Philosophy and design principles
- [Architecture](docs/architecture.md) - System layers and components
- [ROOT Token](docs/root-token.md) - Governance and system coordination

## License

See [LICENSE](LICENSE) file for details.

## Contributing

Contributions welcome. Please read the documentation and follow standard Linux distribution contribution practices.

## Disclaimer

This is experimental software. Use at your own risk. Not financial advice.

