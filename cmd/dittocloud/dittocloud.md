# dittocloud CLI

The `dittocloud` binary is the entry point for bootstrapping cloud infrastructure (AWS and GCP) and managing AWS private networking. It wraps embedded Terraform modules in an interactive [Cobra](https://github.com/spf13/cobra) CLI.

## `main.go` overview

`cmd/dittocloud/main.go` is intentionally minimal. It defines the root command, registers subcommands, and handles top-level error reporting.

```go
func RootCommand() *cobra.Command {
    cmd := &cobra.Command{ Use: "dittocloud", ... }
    cmd.AddCommand(
        bootstrap.BootstrapCmd(),
        privatenetworking.PrivateNetworkingCmd(),
    )
    return cmd
}

func main() {
    if err := RootCommand().Execute(); err != nil {
        color.Red("Error: %v", err)
        os.Exit(1)
    }
}
```

| Responsibility | Location |
|----------------|----------|
| Root command registration | `main.go` |
| Bootstrap + Terraform lifecycle | `cmd/internal/bootstrap/` |
| Private networking commands | `cmd/internal/privatenetworking/` |
| Embedded Terraform modules | `terraform/` (via `//go:embed`) |
| Logging | `cmd/internal/log/` |

All substantive behavior lives in the internal packages; `main.go` only wires the command tree.

## Command tree

```
dittocloud
├── bootstrap
│   ├── aws
│   └── gcp
└── private-networking
    ├── endpoint-service
    └── endpoint
```

## Compilation

From the repository root:

```bash
go build -o dittocloud ./cmd/dittocloud
```

| Requirement | Value |
|-------------|-------|
| Go module | `github.com/getditto/dittocloud` |
| Go version | `1.25.0` (see `go.mod`) |
| Terraform (runtime) | `1.15.2` — resolved automatically via `bootstrap.GetTerraform()` |

The binary embeds Terraform configuration at compile time. At runtime it copies those files to a temp directory, runs `terraform init` / `plan` / `apply` (or `destroy` for private networking), then copies state back to the local path specified by `--state`.

Terraform is located or downloaded to `~/.cache/dittocloud/terraform/` when not found on `PATH`.

## Flags

### Root (`dittocloud`)

The root command defines no flags of its own. Flags are inherited from subcommands.

### `bootstrap` (persistent — shared by `aws` and `gcp`)

| Flag | Default | Description |
|------|---------|-------------|
| `--dry-run` | `false` | Run `terraform plan` only; do not apply |
| `--no-color` | `false` | Disable colored terminal output |
| `--state` | `terraform.tfstate` | Path to local Terraform state file |
| `--remove-tmpdir` | `true` | Remove the temp working directory after run |
| `--log-level` | `info` | Log level (`debug` shows full plan output) |
| `--force-terraform-download` | `false` | Force download Terraform instead of using system binary |
| `--tf-var` | (hidden) | Pass `key=value` variables to Terraform (repeatable) |

### `bootstrap aws`

| Flag | Default | Description |
|------|---------|-------------|
| `--aws-profile` | `""` | AWS profile for authentication |
| `--aws-region` | `us-east-1` | AWS region |
| `--aws-vpc-name` | `ditto` | VPC name when Ditto creates the VPC |
| `--aws-vpc-cidr` | `10.210.0.0/16` | VPC CIDR when Ditto creates the VPC |
| `--controller-trusted-role-arns` | `[]` | IAM role ARNs allowed to assume the CAPA controller role |
| `--iam-trusted-role-arns` | `[]` | IAM role ARNs allowed to assume the IAM trust editor role |
| `--customer-managed-vpc` | `false` | Customer provides their own VPC; omits VPC lifecycle permissions from CAPA controller |
| `--vpc-id` | `""` | Restrict CAPA EC2 operations to a specific VPC |
| `--cluster-name` | `""` | Tighten IAM conditions to a cluster name (re-runs only; requires existing state) |

Validation rules:

- `--aws-vpc-name` and `--aws-vpc-cidr` cannot be used with `--customer-managed-vpc`.
- `--cluster-name` requires an existing state file at `--state`.

Unset flags trigger interactive prompts (via `FlagOrPrompt` / `StringPrompt`).

### `bootstrap gcp`

| Flag | Default | Description |
|------|---------|-------------|
| `--project-id` | `""` | GCP project ID (required) |
| `--region` | `""` | GCP region (required) |
| `--vpc-name` | `ditto-vpc` | VPC network name |
| `--create-default-firewall-rules` | `false` | Create default internal firewall rules |

All flags are confirmed or prompted interactively if empty.

### `private-networking` (persistent)

| Flag | Default | Description |
|------|---------|-------------|
| `--no-color` | `false` | Disable colored terminal output |

### `private-networking endpoint-service`

| Flag | Default | Description |
|------|---------|-------------|
| `--big-peer-name` | `""` | Big Peer deployment name (NLB tag lookup) |
| `--private-dns-name` | `""` | FQDN for VPC Endpoint Service private DNS |
| `--allowed-principals` | `""` | Comma-separated principals allowed to connect |
| `--aws-profile` | `""` | AWS profile |
| `--aws-region` | `""` | AWS region (optional) |
| `--dry-run` | `false` | Plan only |
| `--destroy` | `false` | Run `terraform destroy` |
| `--yes` | `false` | Skip confirmation prompts |
| `--state` | `terraform-endpoint-service.tfstate` | State file path |
| `--remove-tmpdir` | `true` | Remove temp directory after run |
| `--log-level` | `info` | Log level |
| `--force-terraform-download` | `false` | Force Terraform download |
| `--tf-var` | (hidden) | Extra Terraform variables |

### `private-networking endpoint`

| Flag | Default | Description |
|------|---------|-------------|
| `--service-name` | `""` | VPC Endpoint Service name |
| `--vpc-id` | `""` | Target VPC ID |
| `--subnet-ids` | `""` | Comma-separated subnet IDs |
| `--private-dns-name` | `""` | Private DNS name (must match endpoint service) |
| `--aws-profile` | `""` | AWS profile |
| `--aws-region` | `""` | AWS region (optional) |
| `--dry-run` | `false` | Plan only |
| `--destroy` | `false` | Run `terraform destroy` |
| `--yes` | `false` | Skip confirmation prompts |
| `--state` | `terraform-endpoint.tfstate` | State file path |
| `--remove-tmpdir` | `true` | Remove temp directory after run |
| `--log-level` | `info` | Log level |
| `--force-terraform-download` | `false` | Force Terraform download |
| `--tf-var` | (hidden) | Extra Terraform variables |

## Execution flow

### Root command

1. Cobra parses `os.Args` and dispatches to a subcommand.
2. On error, `main` prints a red message and exits with code `1`.

### Bootstrap (`bootstrap aws` / `bootstrap gcp`)

Cobra runs hooks in this order for bootstrap subcommands:

1. **`PersistentPreRunE`** — set up logger, print banner.
2. **Subcommand `RunE`** (`aws` or `gcp`) — validate flags, prompt for values, append Terraform `VarOption`s to a shared slice.
3. **`PersistentPostRunE`** — full Terraform lifecycle (shared for both providers).

The provider subcommand only collects variables; Terraform runs in the parent's `PersistentPostRunE`.

### Private networking

Each subcommand (`endpoint-service`, `endpoint`) runs its own `RunE`, which builds Terraform variables and calls `runTerraformLifecycle`. There is no parent `PostRun` hook — lifecycle is self-contained.

## Sequence diagrams

### CLI dispatch

```mermaid
sequenceDiagram
    participant User
    participant main as main.go
    participant Cobra
    participant Bootstrap as bootstrap.*
    participant PN as privatenetworking.*

    User->>main: dittocloud <subcommand> [flags]
    main->>Cobra: RootCommand().Execute()
    alt bootstrap aws|gcp
        Cobra->>Bootstrap: BootstrapCmd → subcommand
    else private-networking endpoint-service|endpoint
        Cobra->>PN: PrivateNetworkingCmd → subcommand
    end
    alt error
        Cobra-->>main: err
        main-->>User: Error: ... (exit 1)
    else success
        Cobra-->>main: nil
        main-->>User: exit 0
    end
```

### Bootstrap lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Pre as PersistentPreRunE
    participant Sub as aws/gcp RunE
    participant Post as PersistentPostRunE
    participant TF as Terraform (tfexec)
    participant FS as Local filesystem

    User->>Pre: bootstrap aws|gcp
    Pre->>Pre: Setup logger, print banner

    Pre->>Sub: RunE
    Sub->>Sub: Validate flags
    Sub->>User: Interactive prompts (FlagOrPrompt)
    Sub->>Sub: Append tfexec.Var options

    Sub->>Post: PersistentPostRunE
    Post->>FS: MkdirTemp, copy embedded terraform/
    Post->>FS: Copy --state → temp dir (if exists)
    Post->>Post: GetTerraform (PATH or download 1.15.2)
    Post->>TF: Init (upgrade)
    Post->>Post: Merge --tf-var flags

    Post->>TF: Plan
    alt no changes
        TF-->>Post: planChanged=false
        Post->>TF: Output
        Post-->>User: Show JSON outputs, done
    else changes + dry-run
        Post-->>User: Plan summary, stop
    else changes + apply
        Post->>User: Confirm (y/n)
        alt declined
            Post-->>User: Abort
        else approved
            Post->>TF: Apply
            Post->>FS: Copy state back to --state
            Post->>TF: Output
            Post-->>User: Show JSON outputs
        end
    end
```

### Private networking lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Cmd as endpoint-service|endpoint RunE
    participant Life as runTerraformLifecycle
    participant TF as Terraform (tfexec)
    participant FS as Local filesystem

    User->>Cmd: private-networking <subcommand>
    Cmd->>Cmd: Setup logger, print banner
    Cmd->>Cmd: Build tfexec.Var from flags/prompts
    Cmd->>Life: runTerraformLifecycle

    Life->>FS: MkdirTemp, copy embedded terraform/
    Life->>FS: Copy --state → temp dir (if exists)
    Life->>Life: GetTerraform
    Life->>TF: Init (upgrade)

    alt --destroy
        Life->>User: Confirm (unless --yes)
        Life->>TF: Destroy
        Life->>FS: Copy state back
        Life-->>User: Destroy success message
    else apply path
        Life->>TF: Plan
        alt no changes
            Life->>TF: Output (custom formatter)
        else dry-run
            Life-->>User: Plan summary, stop
        else apply
            Life->>User: Confirm (unless --yes)
            Life->>TF: Apply
            Life->>FS: Copy state back
            Life->>TF: Output
            Life-->>User: Outputs + optional post-apply notice
        end
    end
```

### Variable collection (bootstrap aws example)

```mermaid
sequenceDiagram
    participant User
    participant aws as aws RunE
    participant Prompt as promptAWSValues
    participant Vars as shared vars slice
    participant Post as PersistentPostRunE

    User->>aws: dittocloud bootstrap aws --aws-profile prod
    aws->>aws: Validate customer-managed-vpc / cluster-name
    aws->>Prompt: promptAWSValues(flags)
    Prompt->>User: Prompt region, vpc_name, cidr (confirm defaults)
    Prompt->>Vars: profile=, region=, vpc_name=, ...
    aws->>Post: return (vars populated)
    Post->>Post: Append --tf-var entries
    Post->>Post: Pass vars to terraform plan/apply
```

### Embedded Terraform and state round-trip

Terraform modules are compiled into the binary via `//go:embed` in `terraform/embed.go`. At runtime the CLI never modifies the embedded files directly — it copies them to a temp directory, runs Terraform there, then syncs state back to the path given by `--state`.

```mermaid
sequenceDiagram
    participant Bin as dittocloud binary
    participant Embed as embedded TerraformFiles
    participant Tmp as temp directory
    participant Work as provider working dir
    participant Local as local state file
    participant TF as terraform CLI

    Note over Bin,Embed: Compile time embed
    Bin->>Embed: go embed terraform tree

    Note over Bin,Local: Runtime bootstrap or private networking
    Bin->>Tmp: MkdirTemp
    Bin->>Embed: CopyFS to temp dir
    Embed-->>Tmp: tf files and modules
    Bin->>Tmp: chmod 0700

    Bin->>Work: set workingDir under temp
    alt state file exists
        Bin->>Local: read state path flag
        Local-->>Bin: state bytes
        Bin->>Work: write terraform.tfstate
    else no local state
        Bin-->>Bin: new state after apply
    end

    Bin->>TF: init plan apply or destroy

    alt apply or destroy finished
        Bin->>Work: read terraform.tfstate
        Work-->>Bin: updated state
        Bin->>Local: write state path flag
    else plan only dry run or abort
        Note over Bin,Local: state not copied back
    end

    alt remove tmpdir enabled
        Bin->>Tmp: remove temp directory
    else remove tmpdir disabled
        Note over Tmp: temp dir kept for inspection
    end
```

Paths differ by command:

| Command | Temp prefix | Working directory under temp |
|---------|-------------|------------------------------|
| `bootstrap aws` | `dittocloud` | `aws/` |
| `bootstrap gcp` | `dittocloud` | `gcp/` |
| `private-networking endpoint-service` | `dittocloud-endpoint-service` | `aws/private_networking/vpc_endpoint_service/` |
| `private-networking endpoint` | `dittocloud-vpc-endpoint` | `aws/private_networking/vpc_endpoint/` |

Default state file locations:

| Command | Default `--state` |
|---------|-------------------|
| `bootstrap aws` / `bootstrap gcp` | `terraform.tfstate` |
| `private-networking endpoint-service` | `terraform-endpoint-service.tfstate` |
| `private-networking endpoint` | `terraform-endpoint.tfstate` |

## Terraform module mapping

| Command | Embedded Terraform path |
|---------|-------------------------|
| `bootstrap aws` | `terraform/aws/` |
| `bootstrap gcp` | `terraform/gcp/` |
| `private-networking endpoint-service` | `terraform/aws/private_networking/vpc_endpoint_service/` |
| `private-networking endpoint` | `terraform/aws/private_networking/vpc_endpoint/` |

## Related source files

| File | Role |
|------|------|
| `cmd/dittocloud/main.go` | Entry point, root command |
| `cmd/internal/bootstrap/bootstrap.go` | Bootstrap command, Terraform lifecycle, prompts |
| `cmd/internal/bootstrap/aws.go` | AWS flags and variable prompting |
| `cmd/internal/bootstrap/gcp.go` | GCP flags and variable prompting |
| `cmd/internal/bootstrap/install.go` | Terraform version resolution and download |
| `cmd/internal/privatenetworking/private_networking.go` | Private networking commands and lifecycle |
| `terraform/embed.go` | Embeds Terraform files into the binary |
