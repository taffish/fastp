# fastp

fastp trims adapters and filters short FASTQ reads, producing cleaned reads, an HTML quality report and JSON statistics.

fastp is developed by the [fastp project](https://github.com/OpenGene/fastp). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `fastp` · `1.4.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/fastp/1.4.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/fastp) and [GHCR](https://github.com/taffish/fastp/pkgs/container/fastp).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**fastp 1.4.0** runs as `fastp`. Choose a helper by name after the launcher.

- **Reports** — `fastp-report-offline` makes the HTML report usable without a network connection.
- **Batches** — `parallel.py` builds unquoted shell commands. Use simple, trusted paths without spaces or shell metacharacters.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

```sh
taf update
taf install fastp 1.4.0-r1
```

The shorter `taf install fastp` does not pin this release. Apptainer requires
native Linux. On macOS, use Docker or Podman, or run on a matching Linux
server and copy the HTML and JSON back for local viewing.

## Quick Start

Work in a fresh, writable directory containing `reads.fq`. fastp may overwrite
existing outputs; use new names or `--dont_overwrite`. The offline converter
requires a new output path, even if an existing path is a symlink.

```sh
taf-fastp-v1.4.0-r1 fastp -i reads.fq -o clean.fq -h fastp.html -j fastp.json -w 4
taf-fastp-v1.4.0-r1 fastp-report-offline fastp.html fastp.offline.html
```

Open `fastp.offline.html` in your local browser. The cleaned reads are in
`clean.fq`, the statistics in `fastp.json` and the original report in
`fastp.html`. The offline copy embeds the chart libraries. You do not need a
server, display, GPU, exposed port or browser inside the container.

## Usage

Write `fastp` after the TAFFISH launcher. In fastp, `-h` names the HTML
report; use `--help` for help. The unversioned command `taf-fastp` may select
a different installed version. Check it with `taf-fastp --version`.

### Process paired reads

Use matching read pairs in the same order. This example reads gzip or BGZF
files and writes two gzip files. Give each example a fresh output directory.

```sh
taf-fastp-v1.4.0-r1 fastp -i R1.fq.gz -I R2.fq.gz -o clean_R1.fq.gz -O clean_R2.fq.gz -h sample.html -j sample.json -w 4
```

### Stream reads

The shell opens `stream.clean.fq` before fastp runs. Choose a new filename for `>`;
`--dont_overwrite` cannot protect a file opened by the shell.

```sh
cat reads.fq | taf-fastp-v1.4.0-r1 fastp --stdin --stdout -h stream.html -j stream.json -w 1 > stream.clean.fq
```

### Use paths or titles with spaces

The launcher reconstructs shell arguments. Keep the inner literal quotes for
values containing spaces, as in these tested examples:

```sh
taf-fastp-v1.4.0-r1 fastp -i "'reads with spaces.fq'" -o "'clean with spaces.fq'" -h report.html -j report.json --report_title "'Tiny sample QC'" -w 1
taf-fastp-v1.4.0-r1 fastp-report-offline report.html "'offline report.html'"
```

### Process a batch

Keep `raw_fastq`, `clean_fastq` and `fastp_reports` separate. Specify both
`-o` and `-r` and use simple names without spaces or shell metacharacters:
`parallel.py` builds unquoted shell commands. For paths containing spaces,
call `fastp` directly as shown above.

```sh
taf-fastp-v1.4.0-r1 parallel.py -i raw_fastq -o clean_fastq -r fastp_reports -p 1 -a "'-w 2 --detect_adapter_for_pe'"
taf-fastp-v1.4.0-r1 fastp-report-offline fastp_reports/overall.html fastp_reports/overall.offline.html
```

Check each expected cleaned FASTQ and per-sample JSON. The upstream script
can return success and produce `overall.html` even when a child process fails.
TAFFISH does not change that behavior.

The converted aggregate's charts are self-contained; its per-sample `View`
links are not embedded reports. Keep the aggregate beside the original HTML
files to preserve these relative links. They open original CDN-dependent
reports; for offline per-sample viewing, convert that HTML separately and open
the new file, for example:

```sh
taf-fastp-v1.4.0-r1 fastp-report-offline fastp_reports/sample_pe.fq.html fastp_reports/sample.offline.html
```

<details>
<summary>Select a backend or mount shared reads</summary>

Use a fresh output directory for each example. Choose one backend:

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-fastp-v1.4.0-r1 fastp -i reads.fq -o clean.fq -h report.html -j report.json
TAFFISH_CONTAINER_BACKEND=podman taf-fastp-v1.4.0-r1 fastp -i reads.fq -o clean.fq -h report.html -j report.json
TAFFISH_CONTAINER_BACKEND=apptainer taf-fastp-v1.4.0-r1 fastp -i reads.fq -o clean.fq -h report.html -j report.json
```

For shared inputs outside the working directory, have an administrator
prepare `/srv/reads` once. Users need read and traversal permissions plus a
writable output directory of their own. Mount the input directory read-only:

```sh
TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="-v /srv/reads:/inputs:ro" taf-fastp-v1.4.0-r1 fastp -i /inputs/reads.fq -o clean.fq -h report.html -j report.json
TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="-v /srv/reads:/inputs:ro" taf-fastp-v1.4.0-r1 fastp -i /inputs/reads.fq -o clean.fq -h report.html -j report.json
TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--bind /srv/reads:/inputs:ro" taf-fastp-v1.4.0-r1 fastp -i /inputs/reads.fq -o clean.fq -h report.html -j report.json
```

The same bind can supply an adapter FASTA via `--adapter_fasta /inputs/adapters.fa`.

</details>

### Check versions and help

The first two commands describe the TAFFISH package. The rest query fastp,
the upstream batch script and the offline report converter.

```sh
taf-fastp-v1.4.0-r1 --help
taf-fastp-v1.4.0-r1 --version
taf-fastp-v1.4.0-r1 fastp --help
taf-fastp-v1.4.0-r1 fastp --version
taf-fastp-v1.4.0-r1 parallel.py -h
taf-fastp-v1.4.0-r1 fastp-report-offline --help
```

With the alias, `taf-fastp -- --version` also queries the default upstream command.

For the original help, run `taf-fastp-v1.4.0-r1 fastp --help`. See
[fastp 1.4.0-r1 on TAFFISH Hub](https://taffish.github.io/en/apps/fastp/1.4.0-r1/)
for structured guides, parameter descriptions and command previews where available.

## Inputs and Outputs

| Files | What to supply or expect |
| --- | --- |
| Input (`-i`, `-I`) | Plain, gzip or BGZF FASTQ; optional adapter FASTA with `--adapter_fasta`. |
| Cleaned reads (`-o`, `-O`) | Filtered FASTQ. A `.gz` suffix enables gzip compression. |
| Reports (`-h`, `-j`) | HTML and JSON per run. Set both paths to avoid default filenames. |
| Offline copy | A separate HTML file created by `fastp-report-offline INPUT OUTPUT`. |

Input pairing/order is the user's responsibility. Choose adapter, UMI, merge,
deduplication and filtering options according to the experiment; tiny smoke
tests do not qualify every scientific option combination. fastp is intended for
short reads; upstream's separate fastplong project targets long reads.

The converter leaves the original unchanged and atomically creates a new file.
It uses only the output directory for its temporary file. Only open reports
from trusted sources. Review sample names, command paths and read identifiers
before sharing a report.

Processing and offline conversion require no network access. The container
needs no runtime writes to `/opt`, `/usr` or the SIF root. Smoke tests use a
unique private directory under `/tmp`. Persistent files go to the working
directory or an explicit writable mount.

FASTQ and adapter FASTA are project-specific inputs. fastp includes small
compiled-in adapter strings. There is no external database or model to
install, fetch, discover or cache system-wide, and no need for root access
or repeated per-user downloads.

## Technical Details

| Field | Value |
|---|---|
| Package / command | fastp / taf-fastp |
| Version | 1.4.0-r1 |
| Image | ghcr.io/taffish/fastp:1.4.0-r1 |
| Native platforms | linux/amd64, linux/arm64 |
| Upstream | OpenGene/fastp v1.4.0 |
| Source commit | ee125a52fddae9d8189e13cd8a33ad04988a1351 |

[Upstream 1.4.0](https://github.com/OpenGene/fastp/releases/tag/v1.4.0)
fixes a reader/worker/writer backpressure deadlock with more than 32 worker
threads. Its queue limit now scales with worker count for single-end, paired-end
and interleaved input. Earlier BGZF/FIFO and batch-pairing fixes remain included.
This package does not patch fastp's algorithms or the upstream batch script.

The two-line entry contains a container tag and `fastp ::*ARGV*::`. Command
mode also exposes `parallel.py`, `python` and `python3`. The offline report
helper is a separate utility, not a replacement for fastp.

<details>
<summary>Static HTML, browser assets and checksums</summary>

Reports are static HTML, not a desktop or web service. Upstream source,
documentation, commands and companion links identify Galaxy as a separate
hosted integration. FastQC, MultiQC, fastplong and aligners are separate tools.

Original upstream per-sample HTML uses remote Plotly 1.2.0; parallel.py uses
remote Plotly, Chart.js and normalize CSS. Generate reports offline, then run
`fastp-report-offline` before viewing without network. It recognizes the
pinned upstream templates, verifies all packaged asset SHA256 values, embeds
the assets plus notices in a new file, and rejects unknown templates or
unexpected external runtime references. It does not change FASTQ, JSON,
statistics, figures' source data or the original report.

Pinned assets are Plotly 1.58.5 (both report types, the legacy plotly-latest
line), Chart.js 4.5.1 and modern-normalize 2.0.0. The converter replaces the
single-report 1.2.0 reference because its PNG export failed in the Chrome version tested;
the fixed 1.58.5 renderer passed button-driven PNG export in the earlier 1.3.7
packaging tests. This change affects only the converted HTML's rendering
library, not the data, analysis or original reports.
Original library notices are embedded with the converted report. Links to
upstream/citations remain normal user-initiated links.

</details>

<details>
<summary>Image contents, dependency versions and original notices</summary>

Debian 12-slim is pinned by multiarch digest. Source archives are SHA256-pinned:
fastp 1.4.0, ISA-L 2.31.0, libdeflate 1.25 and Highway 1.3.0.
ISA-L is a resolved shared library; libdeflate and Highway are statically linked.
A separate builder stage keeps compilers, headers and source trees out of the
runtime. Debug sections are stripped without deleting runtime symbols.
The runtime contains Python 3 for upstream parallel.py and the small
report/smoke helpers; no Conda, browser, GUI desktop or large reference bundle.

Original licenses and source identities live in `/usr/local/share/doc/fastp`.
`source-notices/src/` also preserves six unmodified source files containing
the bundled cmdline BSD-3-Clause notice (Hideyuki Tanaka) and the file-level
MIT notice (Shifu Chen). These come from the same checksum-pinned fastp archive,
not from a different cmdline release. `notices.sha256` binds all 11 original
notice files; smoke independently requires every member, rejecting missing
inventory rows, missing/corrupt files, duplicate entries and symlinks.
Browser assets, checksums and original notices are in
`/usr/local/share/fastp/report-assets`. Debian package copyright files under
/usr/share/doc remain intact. Apt lists are removed in the same install layer.
The measured native image sizes were 124,249,742 bytes (amd64) and 148,207,564 bytes
(arm64). Runtime profiles show /usr at 124 MiB and 147 MiB respectively;
report assets occupy 3.6 MiB and apt lists 4 KiB. No compiler or source build
tree remains. Full inspect/history/directory receipts are in maintainer evidence.

</details>

<details>
<summary>Build and check the package from source</summary>

Run these checks from the app checkout. The Docker example builds an arm64
image under the release tag; use an isolated build environment to avoid
replacing a local tag. The last command only simulates publication.

```sh
taf check
taf build
./target/taf-fastp-v1.4.0-r1 fastp --version
taf run -b docker -- fastp --version
docker build --platform linux/arm64 -f docker/Dockerfile -t ghcr.io/taffish/fastp:1.4.0-r1 .
taf publish --release --dry-run
```

The standard GitHub Action uses the app root (`.`) and native amd64 and arm64
runners. The workflow matches a fresh `taf new` byte for byte, with no
app-specific edits. Build-time checks cover version, help, dynamic library
resolution, original notices and one small single-threaded single-end case.
Browser rendering, thread limits, FIFO/BGZF and the full smoke suite are
runtime checks.

</details>

<details>
<summary>Runtime validation and limits</summary>

Manifest commands are independent fresh-container tests: existence, version,
help, linkage, SE, thread cap, stdin, gzip PE, concatenated BGZF, FIFO, batch
pairing, report conversion/error boundaries and notices. Release evidence
also covers normal/read-only Docker/Podman, actual read-only Apptainer SIF,
ordinary-user generated wrappers, actual shared read-only binds and host output
ownership. Browser interaction is checked separately. These are engineering tests, not full
scientific validation of every filter or sequencing technology.

Version 1.4.0-r1 passed native amd64 and arm64 root-context builds, 189 fresh
exact manifest probes and 105 generated-wrapper checks. Docker and Podman were
tested on both architectures, and native amd64 Apptainer used a read-only SIF
converted from the same OCI image. No additional platform-specific backend
dependencies were identified.
Source/image/SIF/wrapper/output hashes were independently checked. Earlier
1.3.7 results are not counted in the 1.4.0-r1 totals.

The browser tool denied local file access. Single-sample and batch reports
were handed to the maintainer for review of charts, interactions, PNG export
and `View` links. The 1.4.0-r1 test record does not establish that review’s
outcome. HTML generation, asset checksums and static checks do not establish
browser behavior.

The 33+ actual-worker regression also requires a host exposing at least 33 CPUs;
requesting more threads on a smaller host is clamped and does not validate that
exact case. The unmodified upstream queue-limit function passed arithmetic
boundary checks from 1 through 128 workers; this is not a high-core runtime test.

These local checks are separate from publication and subsequent GitHub
Actions, GHCR and Index checks.

</details>

## Troubleshooting

- **Missing charts offline:** open the converted report. `View` links in a batch report still point to the original per-sample files. Convert each sample separately for offline use.
- **Wide plots:** upstream single-sample reports may require horizontal scrolling on a narrow screen.
- **Missing batch output:** check the per-sample FASTQ and JSON files even if `parallel.py` exited successfully. Run the affected sample directly with `fastp` to see its error.

## License and Citation

Wrapper/helper code: Apache-2.0. Upstream fastp and libdeflate: MIT;
ISA-L: BSD-3-Clause; Highway: Apache-2.0/BSD-3-Clause notices retained.
The cmdline code bundled inside fastp retains its original BSD-3-Clause
copyright/conditions/disclaimer, and file-level MIT copyrights are retained
alongside fastp's top-level MIT license; they are not replaced by it.
Plotly, Chart.js and modern-normalize retain their original MIT notices.

- Chen 2025: doi:10.1002/imt2.70078; PMID:41112039.
- Chen 2023: doi:10.1002/imt2.107.
- Chen et al. 2018: doi:10.1093/bioinformatics/bty560; PMID:30423086.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
