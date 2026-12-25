# Changelog

## 0.1.1

- Close unrelated parent file descriptors when spawning PTY children on macOS
  and Linux. Terminal programs and background descendants can no longer keep
  the embedding application's listening sockets or files open after it exits.
- Add regression coverage for descriptor inheritance.
