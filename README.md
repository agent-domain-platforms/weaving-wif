# WIF weaving draft editing, drawdown and float checks

Edit threading and treadling in an existing four-shaft WIF 1.1 draft while preserving bytes outside the changed assignments. Derive a drawdown, audit floats on either face, and export the committed draft from a local JSON CLI.

agent-domain-weaving 0.1.0a4 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Existing-tool integration example

[Bounded WIF exchange with Weave Generator](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/wif-interoperability/) provides runnable source, tested versions and explicit interoperability limits. [Example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/wif-interoperability) is maintained in the canonical repository separately from this unchanged release snapshot. This is a maintainer-authored integration, not an official upstream extension or endorsement.

## Supported inputs

- WIF 1.1 in ASCII or UTF-8 with an optional BOM, up to 1 MiB
- Four-shaft WIF with 1-8 treadles, up to 400 ends and 400 picks, explicit shed direction, dense assignments, one shaft per end and one treadle per pick, and RGB range 0,255
- Each axis has a valid default color or a complete explicit per-thread color list; supplied defaults remain validated.

## Compose operations

- Reassign the shaft for one warp end and update selected picks on the same candidate, then derive, validate and export.
- Check finite and repeat-boundary floats under a caller-defined policy before committing a treadling alternative.

The [CLI reference and worked examples](packages/weaving/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/weaving/src/agent_domain_weaving/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/50ef91f22600faefcc280af56d37a431d22a3446/docs/platforms/weaving.md) describes release verification.

### Profile limits

- Liftplan, dual encoding, or translations
- Shaft counts other than four, sparse or zero loom assignments, or multiple assignments per end or pick
- Inconsistent section declarations, missing or ambiguous shed direction, duplicate structural entries, unsupported encodings or color ranges
- Tasks requiring new draft generation, structural conversion, or physical loom control

## Install a verified release

Use an existing local export directory on a filesystem that supports hard links. Each axis needs a valid default color or a complete explicit per-thread color list. The skills-v0.1.2 guide selects the same weaving 0.1.0a4 archive.

Download the wheel or npm archive and compare its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.6/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.6/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_weaving-0.1.0a4-py3-none-any.whl
adp-weaving capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_weaving-0.1.0a4-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.6/agent_domain_weaving-0.1.0a4-py3-none-any.whl) | `5b44644c0f97f2c3e21b5dc12bbe8ab5091ee0cee081cc6ea46e53792e6b337f` |
| [agent_domain_weaving-0.1.0a4.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.6/agent_domain_weaving-0.1.0a4.tar.gz) | `395b82a2ff6f7145c865611963d1ea4aa95d0841852804de2f3d99f9e8a557ed` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.6)

## Test this checkout

Use an existing local export directory on a filesystem that supports hard links. Each axis needs a valid default color or a complete explicit per-thread color list. The skills-v0.1.2 guide selects the same weaving 0.1.0a4 archive.

```sh
cd packages/weaving
python -m pip install .
python -m unittest discover -s tests -v
```

See the [package README](packages/weaving/README.md) for setup, the [domain index](capabilities.json) for machine-readable release information, and the [optional Skill](skills/wif-weaving/SKILL.md) for agent guidance.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/weaving. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain weaving --output new-output-directory
```

The generated checkout is under weaving-wif in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/weaving/THIRD_PARTY_NOTICES.md)
