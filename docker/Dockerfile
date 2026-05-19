ARG SRA_TOOLS_VERSION=3.4.1

FROM ncbi/sra-tools:3.4.1@sha256:4f048ba6754246e1ed7799a2c8ed469a38427f392e403ca08b93c4255104c9ce

ARG SRA_TOOLS_VERSION

RUN set -eux; \
    for cmd in \
        fasterq-dump \
        prefetch \
        fastq-dump \
        vdb-config \
        vdb-validate \
        vdb-dump \
        sra-info \
        sra-stat \
        sra-search \
        sam-dump \
        srapath \
        test-sra \
        abi-dump \
        illumina-dump \
        sff-dump \
        align-info \
        rcexplain \
        kdbmeta \
        vdb-encrypt \
        vdb-decrypt; do \
      command -v "$cmd" >/dev/null; \
    done; \
    fasterq-dump --version 2>&1 | grep -Fx "fasterq-dump : ${SRA_TOOLS_VERSION}" >/dev/null; \
    prefetch --version 2>&1 | grep -Fx "prefetch : ${SRA_TOOLS_VERSION}" >/dev/null; \
    fastq-dump --version 2>&1 | grep -Fx "fastq-dump : ${SRA_TOOLS_VERSION}" >/dev/null; \
    vdb-config --version 2>&1 | grep -Fx "vdb-config : ${SRA_TOOLS_VERSION}" >/dev/null; \
    vdb-validate --version 2>&1 | grep -Fx "vdb-validate : ${SRA_TOOLS_VERSION}" >/dev/null; \
    fasterq-dump --help 2>&1 | grep -F "fasterq-dump <accession>" >/dev/null; \
    prefetch --help 2>&1 | grep -F "Download SRA files and their dependencies" >/dev/null; \
    vdb-validate --help 2>&1 | grep -F "Examine directories, files and VDB objects" >/dev/null; \
    mkdir -p /tmp/taf-sra-home; \
    HOME=/tmp/taf-sra-home vdb-config --prefetch-to-cwd >/tmp/taf-sra-vdb-config.log 2>&1; \
    grep -F '/repository/user/ad/public/root = "."' /tmp/taf-sra-home/.ncbi/user-settings.mkfg >/dev/null; \
    grep -F '/tools/prefetch/download_to_cache = "false"' /tmp/taf-sra-home/.ncbi/user-settings.mkfg >/dev/null; \
    HOME=/tmp/taf-sra-home test-sra +s+c -X text 2>&1 | grep -F "NCBI SRA Toolkit release version: ${SRA_TOOLS_VERSION}." >/dev/null; \
    rm -rf /tmp/taf-sra-home /tmp/taf-sra-vdb-config.log

WORKDIR /root

ENTRYPOINT []
CMD ["/bin/sh"]

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=sra-tools
