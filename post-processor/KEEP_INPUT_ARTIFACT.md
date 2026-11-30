# `keep_input_artifact` and post-processor keep semantics

This note explains how Packer decides whether to keep or destroy the artifact a
post-processor receives. It also covers what that means when writing
post-processors in this plugin.

Sources: `packer/build.go` `CoreBuild.Run` (Packer v1.14.3–v1.16.2), and the
vendored `packer-plugin-sdk` v0.6.13 and `packer-plugin-amazon` v1.8.1. The
`build.go` line numbers below are from Packer v1.15.4.

## TL;DR

- `keep_input_artifact` is a **Packer core** setting. Plugins never see it.
- A post-processor can only return a **default** keep value. Packer applies
  the user's `keep_input_artifact` on top of that default after `PostProcess`
  returns.
- If a post-processor passes its input artifact through unchanged, it **must**
  default `keep` to `true`. Otherwise Packer destroys the AMI that was just
  tagged or watermarked. For an Amazon builder artifact, destroying it means
  deregistering the AMI and deleting its snapshots.
- When `PostProcess` returns an error, Packer **ignores** the keep value.

## Why plugins cannot read `keep_input_artifact`

Packer core and the plugin run as separate processes that talk over RPC.
`keep_input_artifact` is removed from the post-processor's settings before they
reach the plugin:

| Template format | Where it is consumed |
|---|---|
| HCL2 | `hcl2template/types.build.post-processor.go` decodes it into Packer's own `KeepInputArtifact *bool` field. The plugin's `Configure` only receives the remaining body. |
| JSON | `packer-plugin-sdk/template/parse.go` deletes it from the config map ([vendored copy](../vendor/github.com/hashicorp/packer-plugin-sdk/template/parse.go)). |

None of these pass it along either:

- the `packer_*` build values in
  [`common.PackerConfig`](../vendor/github.com/hashicorp/packer-plugin-sdk/common/packer_config.go)
- the arguments to `PostProcess(ctx, ui, artifact)`

Declaring `keep_input_artifact` in a plugin's `Config` does not help either. In
HCL2 it is removed before the body reaches the plugin, so the field would
always arrive unset.

## The `PostProcess` return contract

```go
PostProcess(ctx, ui, artifact) (packer.Artifact, keep bool, forceOverride bool, error)
```

| Return value | Meaning |
|---|---|
| `artifact` | The output artifact. It is passed to the next post-processor in the chain, or reported as a build result. |
| `keep` | The post-processor's **default** for whether the *input* artifact should be kept. |
| `forceOverride` | If `true` and `keep` is `true`, Packer ignores a user's `keep_input_artifact = false`. |
| `error` | If not `nil`, Packer skips **all** keep handling for this post-processor and stops the rest of this chain. |

## How Packer core resolves it

This is a simplified version of `CoreBuild.Run`, `packer/build.go` lines 367–468:

```text
keepOriginal = (no post-processors at all)

for each post-processor chain:
    prior = builderArtifact
    for i, pp in chain:
        out, defaultKeep, force, err = pp.PostProcess(prior)
        if err != nil:     record error; skip the rest of this chain   # keep is never read
        if out == nil:     skip the rest of this chain                 # keep is never read

        keep = defaultKeep
        if user set keep_input_artifact:
            if defaultKeep && force && user == false: keep = true      # plugin wins
            else:                                     keep = user      # user wins

        if i == 0:                       # input is the builder artifact
            if keep: keepOriginal = true # destroy is deferred to the end of the build
        else:                            # input is the previous post-processor's output
            if keep: report prior
            else:    prior.Destroy()     # destroyed immediately

        prior = out
    report prior                         # the last output of each chain

if keepOriginal: report builderArtifact
else:            builderArtifact.Destroy()
```

### Resulting truth table

These cases assume `PostProcess` succeeded and returned a non-nil artifact.

| Plugin `keep` | Plugin `forceOverride` | User `keep_input_artifact` | Effective keep |
|---|---|---|---|
| `true` | `false` | unset | `true` |
| `true` | `false` | `true` | `true` |
| `true` | `false` | `false` | `false` |
| `true` | `true` | `false` | `true` (forced) |
| `false` | any | unset | `false` |
| `false` | any | `true` | `true` |
| `false` | any | `false` | `false` |

## Implications for post-processors

### 1. Pass-through post-processors must default `keep = true`

`ami-tag`, `ami-watermark` and `appstream-share` change the AMI in place and
return **the same artifact object** they received. For these post-processors,
the input and the output are the same AMI. So `keep = false` means "destroy the
AMI I just worked on":

- **First in a chain** (`i == 0`): the builder artifact is destroyed at the end
  of the build, unless another chain flagged it to be kept. The build output
  still lists an AMI that no longer exists.
- **Later in a chain** (`i > 0`): Packer calls `Destroy()` on the input
  straight away. That is the same AMI, so the next post-processor receives an
  AMI that has already been deleted.

These post-processors therefore return `keepInputArtifactBool = true` on every
path. A user can still opt out with `keep_input_artifact = false`.

One side effect: when a pass-through post-processor comes later in a chain
(`i > 0`), the same AMI can appear more than once in Packer's artifact list.
It is reported once as the kept input and once as the output. This only
affects reporting and does no harm.

### 2. Transforming post-processors can choose a default

`ami-copy` returns a **new** artifact containing the copied AMIs. Here keeping
or destroying the input (the source AMI) is a real choice, so `ami-copy` lets
the user pick with its own `keep_artifact` option (default `true`). It returns
`keepArtifactBool` on every path. If the user also sets Packer's
`keep_input_artifact`, Packer's setting wins.

The source AMI is destroyed **at most once**, and only **after `PostProcess`
returns**. That is after every region and account copy has finished.
`ami-copy` never deletes the source AMI itself. Its only delete is
`Artifact.Destroy` on the *copied* AMIs, and Packer calls that only if a later
post-processor discards `ami-copy`'s output.

### 3. Consuming post-processors should force keep

`ami-delete` deletes the AMIs itself and returns a new "deleted AMIs" artifact
with `keep = true, forceOverride = true`. If Packer were allowed to `Destroy()`
the input as well, it would try to deregister AMIs that are already gone and
report a cleanup error. `forceOverride = true` prevents that, even when a user
sets `keep_input_artifact = false`.

### 4. Error paths cannot protect the input

When `PostProcess` returns an error, Packer `continue`s past all keep handling
(build.go lines 399–402):

- If the failing post-processor is **first** in its chain, the builder artifact
  is destroyed at the end of the build, unless another chain kept it. That
  happens even if the post-processor returned `keep = true`, and even if the
  user set `keep_input_artifact = true`.
- If the failing post-processor is **later** in a chain, its input (the
  previous post-processor's output) is neither destroyed nor reported. It is
  left orphaned.

We still return the configured keep value on error paths so every path is
consistent and the code reads clearly. But **it has no effect**. To guarantee
an AMI survives a failure, put the post-processors in separate chains, or keep
the builder artifact in another chain.

Returning a `nil` artifact without an error also skips keep handling and stops
the chain.

### 5. Multiple chains

Keep decisions for the builder artifact are combined across chains. If **any**
first-position post-processor resolves `keep = true`, the builder artifact is
kept. It is destroyed only when **every** chain's first post-processor
resolved `keep = false`, or failed.

## Current post-processors

| Post-processor | Returns on success | Keep value | `forceOverride` |
|---|---|---|---|
| [`ami-tag`](./ami-tag/post-processor.go) | same artifact | `keepInputArtifactBool` (`true`) | `false` |
| [`ami-watermark`](./ami-watermark/post-processor.go) | same artifact | `keepInputArtifactBool` (`true`) | `false` |
| [`appstream-share`](./appstream-share/post-processor.go) | same artifact | `true` | `false` |
| [`ami-copy`](./ami-copy/post-processor.go) | new copied-AMI artifact | `keepArtifactBool` (`keep_artifact`, default `true`) | `false` |
| [`ami-delete`](./ami-delete/post-processor.go) | new deleted-AMI artifact | `true` | `true` |

## Checklist for new post-processors

1. Decide whether the post-processor **passes through**, **transforms** or
   **consumes** its input.
2. Pass-through: return a named `true` constant on every path, with
   `forceOverride = false`.
3. Transform: if users need control, add a `Trilean` option that defaults to
   `true`, resolve it once at the top of `PostProcess`, and return it on every
   path.
4. Consume: return `keep = true, forceOverride = true` so Packer does not try
   to destroy something that is already gone.
5. Don't rely on error-path keep values to protect resources.
6. Document the default in the post-processor's `docs/post-processors/*.mdx`.
