<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# nft-utils (v0.0.9) — Utility Functions & Path Extensions

nf-core's nf-test helpers for snapshots, file collection, output sanitization and nf-core module dependencies. Source: https://github.com/nf-core/nft-utils; docs: https://nf-co.re/nft-utils (check there for the full API and newer versions).

Variables starting with `user` stand for files, keys or locations supplied by the user or reported by nf-test. Establish them first; do not infer fixed folders from the examples.

## Path extensions

```groovy
assert path(userTextFile).md5 == "d41d8cd98f00b204e9800998ecf8427e"
assert path(userJsonFile).json.version == "1.0"
assert path(userYamlFile).yaml.params != null
assert path(userTextFile).lines.any { it.contains("PASS") }
assert path(userCompressedFile).linesGzip.size() > 100
```

## Snapshot helpers

- `removeNextflowVersion(file)` — drops the Nextflow entry from an nf-core versions YAML (it varies by environment). Accepts `*`/`?` wildcards; matches are merged; keys are returned sorted.
- `removeFromYamlMap(file, section [, subKey])` — removes a subkey, or the whole section if `subKey` is omitted. Wildcards supported.
  ```groovy
  assert snapshot(removeFromYamlMap(userYamlFile, sectionName, subkeyName)).match()
  ```
- `getAllFilesFromDir(dir, ...)` — lists files recursively. Requires an absolute path. Named options: `includeDir`, `ignore` (globs), `ignoreFile` (file of globs), `include` (globs), `relative` (return relative names; replaces a separate `getRelativePath(files, baseDir)` call).
  ```groovy
  def files = getAllFilesFromDir(userOutputLocation, includeDir: false,
      ignore: userIgnorePatterns, ignoreFile: userIgnoreRules, relative: true)
  assert snapshot(files).match()
  ```
- `getAllFilesFromChannel(channel)` — absolute file paths from channel output, skipping meta maps; add `.collect { file(it).name }` for names only.
- `listToMD5(list)` — one MD5 for a list, e.g. lines left after filtering unstable ones.
  ```groovy
  assert listToMD5(path(userTextFile).lines.findAll { !it.contains("timestamp") }) == "expected_md5_hash"
  ```
- `filterNextflowOutput(output)` — stabilizes `workflow.stdout`/`stderr`: drops blank lines, replaces timestamps (`[TIMESTAMP]`), process hashes (`[PROCESS_HASH]`), absolute paths (`[PATH]`) and version messages (`[VERSION]`), strips ANSI codes, and sorts `Staging foreign file`, `Submitted process`, `WARN:` and `ERROR:` lines. Options: `keepAnsi: true`, `ignore: [...]`, `include: [...]`, `sorted: false` (not recommended; flaky).
  ```groovy
  assert snapshot(filterNextflowOutput(workflow.stdout + workflow.stderr)).match()
  ```
- `sanitizeOutput(out [, unstableKeys: [...]])` — removes numbered keys for readable snapshots; `unstableKeys` snapshot file names instead of MD5s.
  ```groovy
  assert snapshot(sanitizeOutput(process.out, unstableKeys: ["zip"])).match()
  ```
- `curlAndExtract(url, destDir [, format])` — downloads and extracts zip/tar (gzip, bzip2, xz, lz4, lzma, lzop, zstd). Format comes from the URL unless given (e.g. `"tar.bz2"`). Use in `setup`, and delete the extraction location in `cleanup`.

## nf-core module dependencies

For tests in non-nf-core repositories that need nf-core modules:

```groovy
setup {
    nfcoreInitialise(userLibraryLocation)              // temporary library
    nfcoreInstall(userLibraryLocation, [
        "minimap2/index",                              // name only
        [name: "minimap2/align", sha: "5850432aab24a1924389b660adfee3809d3e60a9"],
        [name: "fastqc", remote: "https://github.com/nf-core-test/modules.git"],
    ])                                                 // skips already-installed modules
    nfcoreLink(userLibraryLocation, userModuleLocation) // symlink into modules dir
}
cleanup {
    nfcoreUnlink(userLibraryLocation, userModuleLocation)
    nfcoreDeleteLibrary(userLibraryLocation)
}
```
