<div align="center">

# asdf-protoc-gen-connect-openapi [![Build](https://github.com/sudorandom/asdf-protoc-gen-connect-openapi/actions/workflows/build.yml/badge.svg)](https://github.com/sudorandom/asdf-protoc-gen-connect-openapi/actions/workflows/build.yml) [![Lint](https://github.com/sudorandom/asdf-protoc-gen-connect-openapi/actions/workflows/lint.yml/badge.svg)](https://github.com/sudorandom/asdf-protoc-gen-connect-openapi/actions/workflows/lint.yml)

[protoc-gen-connect-openapi](https://github.com/connectrpc/protoc-gen-connect-openapi) plugin for the [asdf](https://asdf-vm.com) version manager.

</div>

[protoc-gen-connect-openapi](https://github.com/connectrpc/protoc-gen-connect-openapi) is a `protoc` and `buf` plugin that generates OpenAPI v3.1 (and JSON Schema / AsyncAPI v3.1) specifications from protobuf files for the [Connect protocol](https://connectrpc.com/docs/protocol). This `asdf` plugin downloads pre-built release binaries from [connectrpc/protoc-gen-connect-openapi](https://github.com/connectrpc/protoc-gen-connect-openapi/releases).

## Contents

- [Dependencies](#dependencies)
- [Supported Platforms](#supported-platforms)
- [Install](#install)
- [Updating the Plugin](#updating-the-plugin)
- [Environment Variables](#environment-variables)
- [Alternatives](#alternatives)
- [Contributing](#contributing)
- [License](#license)

## Dependencies

- `bash`, `curl`, `git`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html)

## Supported Platforms

Pre-built binaries are downloaded for:

- macOS (`darwin` universal binary)
- Linux (`amd64`, `arm64`)
- Windows (`amd64`, `arm64`)

## Install

Add the plugin:

```shell
asdf plugin add protoc-gen-connect-openapi https://github.com/sudorandom/asdf-protoc-gen-connect-openapi.git
```

Install `protoc-gen-connect-openapi`:

```shell
# List all available versions
asdf list all protoc-gen-connect-openapi

# Install the latest stable release (or specify a version such as 0.31.0)
asdf install protoc-gen-connect-openapi latest

# Set the version in the current directory (.tool-versions)
asdf set protoc-gen-connect-openapi latest

# Or set it in your home directory (~/.tool-versions)
asdf set --home protoc-gen-connect-openapi latest

# Verify the installation
protoc-gen-connect-openapi --version
```

On `asdf` versions older than v0.16, use `asdf local` and `asdf global` in place of `asdf set` and `asdf set --home`.

See the [asdf documentation](https://asdf-vm.com/manage/versions.html) for more version management commands.

## Updating the Plugin

```shell
asdf plugin update protoc-gen-connect-openapi
```

## Environment Variables

- `GITHUB_API_TOKEN`: Optional GitHub token sent in `Authorization` headers when resolving `latest` and downloading release archives. Useful for avoiding GitHub rate limits in CI.

## Alternatives

[mise](https://mise.jdx.dev/) and [aqua](https://aquaproj.github.io/) install `protoc-gen-connect-openapi` directly from GitHub Releases without a separate plugin:

```shell
# mise
mise use -g github:connectrpc/protoc-gen-connect-openapi@latest

# aqua
aqua g -i connectrpc/protoc-gen-connect-openapi
aqua i
```

## Contributing

Contributions are welcome. See the [contributing guide](contributing.md) for local testing instructions.

[Thanks to all contributors](https://github.com/sudorandom/asdf-protoc-gen-connect-openapi/graphs/contributors).

## License

See [LICENSE](LICENSE) © [Kevin McDonald](https://github.com/sudorandom/)
