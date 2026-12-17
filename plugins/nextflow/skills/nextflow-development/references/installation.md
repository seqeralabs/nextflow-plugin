<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Installation

## Nextflow and Java

Install Nextflow per the [official guidance](https://docs.seqera.io/nextflow/install)
with a supported Java runtime, on the user's normal command path. Verify with
`nextflow -version` and `java -version`. If the Java version is wrong, select a
supported JDK via `JAVA_HOME` or the user's runtime manager.

## Docker

```bash
# Linux
sudo apt-get update && sudo apt-get install docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # then log out and back in (fixes "permission denied")
docker run hello-world          # verify
```

macOS: install Docker Desktop (https://docker.com/products/docker-desktop).

## Singularity (HPC)

```bash
sudo apt-get install singularity-container     # Ubuntu/Debian
conda install -c conda-forge singularity       # or via conda
```

If needed, set `NXF_SINGULARITY_CACHEDIR` to a user-selected writable cache.

## nf-core tools (optional)

```bash
pip install nf-core
nf-core list                       # available pipelines
nf-core launch rnaseq              # interactive parameter selection
nf-core download rnaseq -r 3.14.0  # offline use
```

## Verify

Run the selected pipeline's test profile with a user-selected output
destination and confirm its reports and completion status.
