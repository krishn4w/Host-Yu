# Host-side verification

Executed `LC_ALL=C.UTF-8 LANG=C.UTF-8 bash tests/run-host-tests.sh` on 7 December 2026. Exit status 0. Ten Java test programs and two Python test programs passed. The default-locale run stopped in WorkspaceArchiveTest on a Unicode path; the UTF-8 rerun succeeded. No source changes were required. Android SDK/Gradle build and signed physical-device acceptance were not executed. The unsigned APK is not included.
