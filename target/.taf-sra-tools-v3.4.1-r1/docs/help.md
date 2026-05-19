taf-sra-tools 3.4.1-r1

TAFFISH wrapper for the NCBI SRA Toolkit command suite.

Usage:
  taf-sra-tools [TAF-APP-OPTION]
  taf-sra-tools fasterq-dump [FASTERQ-DUMP-ARGS...]
  taf-sra-tools prefetch [PREFETCH-ARGS...]
  taf-sra-tools [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Help and version:
  taf-sra-tools -- --help
  taf-sra-tools -- --version
  taf-sra-tools fasterq-dump --help
  taf-sra-tools prefetch --version
  taf-sra-tools vdb-config --help

Common workflows:
  taf-sra-tools prefetch SRR000001 --output-directory sra-cache
  taf-sra-tools fasterq-dump sra-cache/SRR000001 -O fastq_out -e 4
  taf-sra-tools fasterq-dump SRR000001 -O fastq_out -e 4
  taf-sra-tools fastq-dump --split-files SRR000001
  taf-sra-tools vdb-config --prefetch-to-cwd
  taf-sra-tools vdb-validate SRR000001.sra
  taf-sra-tools vdb-dump SRR000001.sra --info
  taf-sra-tools sra-info SRR000001 --format json
  taf-sra-tools test-sra +s+c -X text

Included public commands:
  fasterq-dump, prefetch, fastq-dump, vdb-config, vdb-validate, vdb-dump,
  sra-info, sra-stat, sra-search, sam-dump, srapath, test-sra, abi-dump,
  illumina-dump, sff-dump, align-info, rcexplain, kdbmeta, vdb-encrypt,
  vdb-decrypt

Command-mode note:
  The default upstream command is fasterq-dump, so option-leading shorthand can
  be used for fasterq-dump options:

    taf-sra-tools -O fastq_out -e 4 SRR000001

  For accession-first calls, prefer explicit command mode:

    taf-sra-tools fasterq-dump SRR000001 -O fastq_out

  Do not use "taf-sra-tools SRR000001" as the common form, because TAFFISH
  command mode treats a first non-option argument as an executable inside the
  container.

Notes:
  - prefetch and direct accession conversion require network access to NCBI
    services unless the SRA object is already local.
  - fasterq-dump may need substantial temporary disk space; use -O/--outdir for
    output and -t/--temp for temporary files.
  - protected or dbGaP accessions require user-provided credentials such as an
    NGC/JWT file; credentials are not bundled.
  - The official NCBI image does not expose fastq-load or kar, so they are not
    declared as part of this app.
  - Smoke tests are offline and cover versions, help, VDB config writing, and
    test-sra diagnostics, not public accession downloads.

Container:
  image: ghcr.io/taffish/sra-tools:3.4.1-r1
  base:  ncbi/sra-tools:3.4.1
  platforms: linux/amd64, linux/arm64

Upstream:
  source: https://github.com/ncbi/sra-tools
  docs:   https://github.com/ncbi/sra-tools/wiki
  license: Public Domain notice with bundled third-party exceptions
