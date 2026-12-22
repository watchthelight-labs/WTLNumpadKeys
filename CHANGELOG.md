# Changelog

## Unreleased

- Without Accessibility access the tap waits and retries every 2 seconds instead of exiting. It used to exit with status 1, so launchd restarted it every 10 seconds and each start showed the Accessibility prompt again. The prompt is asked for once per start, and only when access is missing. If the tap still fails five tries after access shows as given, the program exits so that launchd starts it fresh. Not built or run on a Mac.

## 0.1.0 (2026-10-19)

- First release: numpad 1/5/2/3 become Left/Up/Down/Right through a session event tap, run by a user LaunchAgent.
- The mapping is a table at the top of the source.
- `build.sh` (universal, ad-hoc signed), `install.sh` and `uninstall.sh` for a per-user install without sudo.
