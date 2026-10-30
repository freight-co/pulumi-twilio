# pulumi-twilio

A Go SDK for managing Twilio resources with Pulumi.

Twilio ships no Pulumi provider, only a Terraform provider. Pulumi can use any
Terraform provider through its `terraform-provider` bridge plugin, but that
flow generates the SDK locally into each consuming repo instead of publishing
it. This repo is that generated SDK, published as an ordinary Go module so
consumers can `go get` it instead of committing generated code.

The SDK in `sdk/` is generated, never edited by hand. Everything else here
exists to regenerate and publish it.

## Use

In your Go program:

```
go get github.com/freight-co/pulumi-twilio/sdk
```

```go
import "github.com/freight-co/pulumi-twilio/sdk/twilio"
```

The SDK alone is not enough at runtime. Pulumi also needs the bridged provider
plugin, declared in the consuming project's `Pulumi.yaml` with the same
versions this SDK was generated from (`versions.toml`):

```yaml
packages:
  twilio:
    source: terraform-provider
    version: <bridge>
    parameters:
      - twilio/twilio
      - <provider>
```

The provider reads its credentials from the `TWILIO_API_KEY`,
`TWILIO_API_SECRET`, `TWILIO_ACCOUNT_SID` and `TWILIO_SUBACCOUNT_SID`
environment variables. Do not pass them to the provider in code: the provider
does not mark its password as secret, so an explicit one would land in
Pulumi's state in plain text.

## Versions

`versions.toml` records what the committed SDK was generated from: the Twilio
Terraform provider's version and the version of Pulumi's `terraform-provider`
bridge plugin that generated it.

The module lives in `sdk/`, so its tags carry that prefix. Tags follow the
provider's version: `sdk/v0.18.46` is the SDK generated from provider 0.18.46.
If a bridge update changes the generated code at the same provider version,
the new tag's patch number moves one past the provider's, and the release
notes say so.

## Regenerating

A weekly workflow (`.github/workflows/regen.yml`) asks the Terraform Registry
for the latest provider version. When it is newer than `versions.toml`, the
workflow regenerates the SDK and opens a pull request with the diff. It can
also be run by hand from the Actions tab, with an exact version if wanted.

To regenerate locally:

```
mise install
mise run regen            # latest version from the Terraform Registry
mise run regen 0.18.46    # or an exact version
```

The script (`scripts/regen.sh`) runs `pulumi package add terraform-provider
twilio/twilio <version>` in the scratch project in `regen/`, moves the output
into `sdk/`, rewrites the module path from the unpublishable
`github.com/pulumi/pulumi-terraform-provider/...` to this module's, builds it,
and updates `versions.toml`. The scratch project exists only because `pulumi
package add` needs a Pulumi project to run in; the script resets it afterwards.

After a regeneration merges, publish it by pushing the tag:

```
git tag sdk/v<provider version>
git push origin sdk/v<provider version>
```

## License

MIT. The generated code derives from the schema of Twilio's Terraform
provider, which is also MIT licensed; see LICENSE.
