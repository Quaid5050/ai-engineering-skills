# Where tools leave caches outside the checkout

Read only the rows for tools the project uses. Check the path on this machine before acting: users and CI can move it. In every `rm` below, `<folder>` is a full absolute path you have just listed, in quotes and never empty. A check that fails, or that cannot see other processes (as in a sandbox), means "in use".

| Tool | Left behind | How to tell whose it is | Remove |
|---|---|---|---|
| Xcode (macOS) | `~/Library/Developer/Xcode/DerivedData/<name>-<hash>`, often several GB per checkout | `plutil -extract WorkspacePath raw <folder>/info.plist`; finished when that path was under this repository's worktree folder and is gone. Any other missing path may be a moved project or an unmounted disk | `rm -rf "<folder>"` |
| Xcode parallel tests (macOS) | Simulator copies in `~/Library/Developer/XCTestDevices` | Shared by all projects: only when `pgrep -x xcodebuild` and `pgrep -x Xcode` both exit 1 (tests started inside Xcode have no `xcodebuild` process) and `xcrun simctl --set testing list devices` shows none booted. Any other exit code means running or unknown | `xcrun simctl --set testing delete all` |
| Gradle | Idle daemons that hold memory | Last `Marking the daemon as idle` or `busy` in `~/.gradle/daemon/<version>/daemon-<pid>.out.log`. Logs outlive their daemons and process numbers get reused, so `ps -p <pid> -o command=` must also show `GradleDaemon` | `kill <pid>` when idle; read the log again just before. `gradle --stop` also stops other sessions' daemons |
| Docker Compose | Stacks of dead test runs | `docker compose ls -a` shows the config file of each stack, which does not prove it is dead: also check that no test run and no other checkout uses that project name | `docker compose -p <name> down`; add `-v` only for a throwaway test stack |
| Testcontainers | Containers of a killed run | Label `org.testcontainers.session-id`; confirm that no test process is running. The label does not name the project: when the image, mounts or start time do not tie it to this work, leave it and report it | `docker stop <id>` |
| Flutter | `flutter_tools.*` in the system temp folder | Older than a day, and not in use: `lsof +D "<folder>"` lists nothing and no `flutter run` or `flutter test` is running | `rm -rf "<folder>"` |

Keep by default, because all checkouts share them: `~/.gradle/caches`, `~/.pub-cache`, `~/.nuget/packages`, `~/.npm`, the pnpm store, `~/.m2`, `~/.cargo/registry`, Docker images and volumes. Volumes can hold data: delete them only on request. The one exception is the volumes of a throwaway test stack, removed with that stack (`down -v`).
