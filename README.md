# WIF weaving draft editing, drawdown and float checks

Edit threading and treadling in a four- or eight-shaft WIF. Check the weaving drawdown and repeat floats on both faces before committing the change.

## Which treadle will shorten this float?

Treadle 1 at pick 2 leaves an unbounded warp float. Treadle 4 passes the three-crossing limit on both faces. This example uses synthetic inputs.

[float-check.json](examples/verified/weaving/sample/float-check.json) · [edited.wif](examples/verified/weaving/sample/edited.wif) · [How to check both sides of a repeating draft and preserve unedited WIF bytes](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/skills-v0.1.6/examples/decisions/weaving) · [Check results](examples/verified/weaving/sample/workflow-result.json) · [How it works](examples/verified/weaving/README.md)

Search for treadling changes that meet float limits across repeat boundaries. Edit a four- or eight-shaft WIF while preserving metadata and color assignments.

agent-domain-weaving 0.1.0a6 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/weaving/README.md) · [Agent guide](skills/wif-weaving/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/weaving/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/result/version` is missing or differs from
`0.1.0a6`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/repeat-boundary.wif](packages/weaving/examples/repeat-boundary.wif) → sampler-draft.wif. Copy this synthetic four-shaft WIF 1.1 file byte for byte as sampler-draft.wif for inspect and import. Stop on a version mismatch or CLI error and replace IMPORT_REF with result.ref from the successful import before verify.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py weaving --plan
python tools/try_workflow.py weaving --verify examples/verified/weaving/sample
```

### Run from this source tree

With Python 3.12 and a trusted checkout, run these commands from its root. The first creates a new directory. All three run offline, without installing the package.

```sh
python -I -S -B tools/try_workflow.py weaving --checkout --out local-weaving
python -I -S -B tools/try_workflow.py weaving --verify local-weaving
python -I -S -B tools/try_workflow.py weaving --summary local-weaving
```

To work on your own inputs, use `python -I -S -B tools/source_cli.py weaving --help` and check the [supported profile](packages/weaving/README.md).

### Repeat the workflow with the release archive

Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py weaving --out trial-weaving
python tools/try_workflow.py weaving --verify trial-weaving
python tools/try_workflow.py weaving --summary trial-weaving
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Existing-tool integration example

[Bounded WIF exchange with Weave Generator](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/wif-interoperability/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/wif-interoperability) separately from this release snapshot.

## Supported inputs

- WIF 1.1 in ASCII or UTF-8 with an optional BOM, up to 1 MiB
- Four- or eight-shaft WIF with 1-8 treadles, up to 400 ends and 400 picks, explicit shed direction, dense assignments, one shaft per end and one treadle per pick, and RGB range 0,255
- Each axis has a valid default color or a complete explicit per-thread color list; supplied defaults remain validated.
- Up to three selected picks and four allowed treadles per pick for bounded search

## Compose operations

- Compare a source WIF with an export and an explicit list of intended edits.
- Experimental. Protect selected drawdown crossings during a treadling search.
- Search for treadling changes that meet float limits across repeat boundaries.
- Experimental — Edit a four- or eight-shaft WIF while preserving metadata and color assignments.
- Reassign the shaft for one warp end and update selected picks on the same candidate, then derive, validate and export.
- Check finite and repeat-boundary floats under a caller-defined policy before committing a treadling alternative.

The [CLI reference and worked examples](packages/weaving/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/weaving/src/agent_domain_weaving/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/platforms/weaving.md) describes release verification.

### Choose another workflow in these cases

- Liftplan, dual encoding, or translations
- Shaft counts other than four or eight, sparse assignments or multiple assignments per end or pick
- Inconsistent section declarations, missing or ambiguous shed direction, duplicate structural entries, unsupported encodings or color ranges
- Tasks requiring new draft generation, structural conversion, or physical loom control

## Install a verified release

Use an existing local export directory on a filesystem that supports hard links. Each axis needs a valid default color or a complete explicit per-thread color list.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_weaving-0.1.0a6-py3-none-any.whl
adp-weaving capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_weaving-0.1.0a6-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_weaving-0.1.0a6-py3-none-any.whl) | `d31c8fbbf80ce94af4b12287fa6592e99397c3534084b124538d693be2cbd98f` |
| [agent_domain_weaving-0.1.0a6.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_weaving-0.1.0a6.tar.gz) | `ed63e714737efd0b38e463f1ca76d5dda640faba989ff8676d8b1d9146a33067` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

Use an existing local export directory on a filesystem that supports hard links. Each axis needs a valid default color or a complete explicit per-thread color list. Start at the root of the checkout.

```sh
cd packages/weaving
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/weaving/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/weaving/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/weaving. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain weaving --output new-output-directory
```

The generated checkout is under weaving-wif in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/weaving/THIRD_PARTY_NOTICES.md)
