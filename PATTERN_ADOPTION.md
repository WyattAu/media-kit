# Pattern adoption

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/sniff.rs:45 (format derived from content bytes, not a trusted extension) |
| T13 | adopted | src/pipeline.rs:15 (declarative Op list), src/pipeline.rs:148 (run applies decode then transform then encode over byte slices) |
| P116 | partial | src/sniff.rs:45, src/pipeline.rs:91 (size limits), src/pipeline.rs:124 (EXIF strip) harden untrusted uploads on the media path; storage and import-path hardening is out of scope for this kit |
