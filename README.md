# GymMaxxer Desktop

**Train with purpose. Track your progress. Unlock your potential.**

GymMaxxer Desktop is a local-first fitness workspace built with Java 17, Swing and an embedded relational database. It brings workout logging, planning, progress visualization, goals and achievement-based motivation together in a dark desktop interface. The application UI is currently in German.

![GymMaxxer dashboard with demo data](docs/screenshots/dashboard.png)

## Features

- Nine views with consistent navigation: dashboard, workout logging, history, plans, calendar, progress, achievements, goals and profile.
- 31 predefined exercises and 93 bronze, silver and gold achievement definitions.
- Workout logs with weights and repetitions, editable entries, and personal goals.
- Automatic achievement recalculation and one-time unlock notifications.
- Local accounts with salted PBKDF2 password hashes and separate user data.
- A built-in demo workspace for exploring the application without registration.
- Offline operation; no web server, cloud account or internet connection required.

## Screenshots

| Progress | Achievements |
| --- | --- |
| ![Progress view](docs/screenshots/progress.png) | ![Achievements view](docs/screenshots/achievements.png) |

Screenshots show the built-in demo workspace, not real user information.

## Quick start

Install Java 17 or newer. Download or clone the repository, keep the `lib/` directory next to `GymMaxxer.jar`, then run from the project directory:

```sh
java -jar GymMaxxer.jar
```

Choose **Demo-Workspace öffnen** to explore the application immediately. Alternatively, register a local account.

## Build and test

With Java 17+ and Apache Ant installed:

```sh
ant jar
ant test
ant run
```

The automated test covers demo data, registration and login, user separation, achievement calculation, editing and deleting workouts, and persistence across restarts. The source compiled and the automated test passed under OpenJDK 21 on Linux. A NetBeans freeform project configuration is included but has not been verified in NetBeans.

## Project structure

```text
src/gymmaxxer/GymMaxxer.java  # Swing UI and workspace navigation
src/gymmaxxer/Database.java   # Storage, models and achievement logic
test/gymmaxxer/TestGym.java   # Automated integration test
lib/                         # Bundled HSQLDB and its license
nbproject/                   # NetBeans project configuration
docs/                        # Screenshots and original German documentation
build.xml                    # Apache Ant build
```

## Data and development status

The application stores data in `~/.gymmaxxer-desktop/GymMaxxer.*` by default. An optional first command-line argument changes the database path (without a file extension). Close the application before copying database files. It uses a separate database schema and does not import the original university project's database.

This is an early independent desktop implementation, not a production-ready service. No established download or user metrics are claimed. The bundled HSQLDB 1.8 dependency is outdated and should be upgraded and retested before wider distribution. The local database is not fully encrypted. Cloud sync, time-based exercises and an automated legacy import are not included. The UI currently uses German date formatting and a fixed dark theme.

## Licensing

The bundled HSQLDB library has its own license in `lib/HSQLDB-LICENSE.txt`. A license for the application source has not yet been selected. Do not assume that publishing the repository alone grants an open-source license.

[Original German documentation](docs/README.de.md)

**Upload status:** Documentation has been added; the source, binaries and screenshots are pending upload.
