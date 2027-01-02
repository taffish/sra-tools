# SRA Toolkit

The NCBI SRA Toolkit retrieves Sequence Read Archive runs and converts them to FASTQ or FASTA files.

SRA Toolkit is developed by the [SRA Toolkit project](https://github.com/ncbi/sra-tools/wiki). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `sra-tools` · `3.4.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/sra-tools/3.4.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/sra-tools) and [GHCR](https://github.com/taffish/sra-tools/pkgs/container/sra-tools).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

NCBI SRA Toolkit 3.4.1 defaults to `fasterq-dump`. Name the program before an accession.

- `prefetch` downloads runs. Discovery and inspection tools include `sra-search`, `sra-info` and `sra-stat`.
- `fastq-dump` and `sam-dump` export reads and alignments. `fasterq-dump` can require substantial scratch space.
- `vdb-config`, `vdb-validate` and `vdb-dump` handle configuration, validation and inspection.

Remote access requires a network connection, and protected runs need your own credentials. This image omits `fastq-load` and `kar`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install sra-tools 3.4.1-r1
```

## Quick Start

Use a public accession and a writable cache with enough free space. This example needs network access.

```sh
taf-sra-tools-v3.4.1-r1 prefetch SRR000001 --output-directory sra-cache
```

Find the accession under `sra-cache/`. FASTQ conversion is a separate step.

## Usage

Show the TAFFISH wrapper help:

```sh
taf-sra-tools --help
```

Show upstream help and versions:

```sh
taf-sra-tools -- --help
taf-sra-tools -- --version
taf-sra-tools fasterq-dump --help
taf-sra-tools prefetch --version
taf-sra-tools vdb-config --help
```

Download an accession, then convert it to FASTQ:

```sh
taf-sra-tools prefetch SRR000001 --output-directory sra-cache
taf-sra-tools fasterq-dump sra-cache/SRR000001 -O fastq_out -e 4
```

Convert directly from an accession when network access and NCBI resolution are
available:

```sh
taf-sra-tools fasterq-dump SRR000001 -O fastq_out -e 4
```

Use the legacy converter when needed:

```sh
taf-sra-tools fastq-dump --split-files SRR000001
```

Inspect configuration and make `prefetch` download into the current directory:

```sh
taf-sra-tools vdb-config --interactive
taf-sra-tools vdb-config --prefetch-to-cwd
```

Validate or inspect existing local SRA/VDB objects:

```sh
taf-sra-tools vdb-validate SRR000001.sra
taf-sra-tools vdb-dump SRR000001.sra --info
taf-sra-tools sra-info SRR000001 --format json
```

Option-leading shorthand uses `fasterq-dump` as the default upstream command:

```sh
taf-sra-tools -O fastq_out -e 4 SRR000001
```

For accession-first calls, prefer explicit command mode:

```sh
taf-sra-tools fasterq-dump SRR000001 -O fastq_out
```

Do not use `taf-sra-tools SRR000001` as the common form, because TAFFISH
command mode treats a first non-option argument as an executable inside the
container.

### Command Mode

This is a normal TAFFISH tool app with command mode enabled. The default wrapper
is intentionally thin:

```taf
<taf-app:container:ghcr.io/taffish/sra-tools:3.4.1-r1>
fasterq-dump ::*ARGV*::
```

The app keeps helper commands available in the same container:

```sh
taf-sra-tools prefetch --help
taf-sra-tools vdb-config --help
taf-sra-tools test-sra +s+c -X text
```

### TAFFISH help

```sh
taf-sra-tools-v3.4.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/sra-tools/3.4.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs And Runtime Notes

`prefetch` downloads SRA objects and dependencies, typically into the configured
SRA cache or the directory selected by `--output-directory` or
`vdb-config --prefetch-to-cwd`.

`fasterq-dump` writes FASTQ/FASTA output and may need substantial temporary
disk space. Use `-O` or `--outdir` for output, `-t` or `--temp` for temporary
files, and `-e` or `--threads` for thread count.

Protected accessions and controlled-access dbGaP data require user-provided
credentials such as an NGC/JWT file and normal NCBI authorization. This app does
not bundle credentials and smoke tests do not use external network access.

## Technical Details

Release: [v3.4.1-r1](https://github.com/taffish/sra-tools/tree/v3.4.1-r1) · [Package manifest](https://github.com/taffish/sra-tools/blob/fff86ff25f015bfa83b2d623b6a966ad2e2541f8/taffish.toml) · Image: `ghcr.io/taffish/sra-tools:3.4.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for the [NCBI SRA Toolkit](https://github.com/ncbi/sra-tools),
the command-line suite for downloading Sequence Read Archive runs, inspecting
SRA/VDB objects, and converting SRA data to FASTQ/FASTA-oriented outputs.

</details>

<details>
<summary>Package Identity</summary>

| Field | Value |
| --- | --- |
| name | `sra-tools` |
| command | `taf-sra-tools` |
| version | `3.4.1-r1` |
| kind | `tool` |
| container | `ghcr.io/taffish/sra-tools:3.4.1-r1` |
| upstream | SRA Toolkit `3.4.1` |
| runtime version | `fasterq-dump : 3.4.1` |

</details>

<details>
<summary>What This App Provides</summary>

This app uses NCBI's official `ncbi/sra-tools:3.4.1` container image as the
runtime base, pinned by manifest digest in the Dockerfile, and exposes the SRA
Toolkit command suite through TAFFISH command mode. The image includes core
public commands such as `prefetch`,
`fasterq-dump`, `fastq-dump`, `vdb-config`, `vdb-validate`, `vdb-dump`,
`sra-info`, `sra-stat`, `sra-search`, `sam-dump`, `srapath`, `test-sra`,
`abi-dump`, `illumina-dump`, `sff-dump`, `align-info`, `rcexplain`, `kdbmeta`,
`vdb-encrypt`, and `vdb-decrypt`.

The official image does not expose older or loader-style utilities such as
`fastq-load` or `kar`; they are not declared as part of this TAFFISH app.

</details>

<details>
<summary>Platform Notes</summary>

The image is intended for native `linux/amd64` and `linux/arm64` builds. It is
based on NCBI's official multi-architecture `ncbi/sra-tools:3.4.1` image.

</details>

<details>
<summary>Smoke Coverage</summary>

The app smoke metadata checks:

- public SRA Toolkit commands exist;
- `fasterq-dump`, `prefetch`, `fastq-dump`, `vdb-config`, `vdb-validate`, and
  `sra-info` report version `3.4.1`;
- core help paths for download, conversion, VDB inspection, and search run;
- `vdb-config --prefetch-to-cwd` writes an isolated user settings file;
- `test-sra +s+c -X text` reports the local SRA Toolkit release and config.

These checks validate the container, command suite, configuration path, and
offline diagnostics. They do not download public accessions, contact NCBI
services, or validate scientific correctness of every SRA parser path.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public Domain.

### Upstream

- Source: <https://github.com/ncbi/sra-tools>
- Documentation: <https://github.com/ncbi/sra-tools/wiki>
- Official container: <https://hub.docker.com/r/ncbi/sra-tools>
- License: Public Domain notice for NCBI-written code, with bundled third-party
  exceptions
- Citation metadata: NCBI SRA Toolkit and NCBI Sequence Read Archive; DOI
  `10.1093/nar/gkq1019`, PMID `21062823`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
