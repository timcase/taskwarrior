# WingTask Fork of Taskwarrior

This fork was created to allow extending Taskwarrior to support WingTask in a
more integrated way.

[Taskwarrior github repository](https://github.com/GothenburgBitFactory/taskwarrior)

## How this fork was created

1. The fork button was clicked on GitHub to create a copy of the Taskwarrior repository under timcase.
2. The develop branch is the main branch for taskwarrior and it was synced with the develop branch of the original repository, so that it is up to date with the latest changes from the original Taskwarrior project.
3. At the time of the fork the current version of Taskwarrior was v3.4.2, by viewing the [tag page](https://github.com/GothenburgBitFactory/taskwarrior/tags) we can see that the latest version is v3.4.2, so we know that the fork is up to date with the latest version of Taskwarrior. We also see that the latest commit for tag v3.4.2 was 48fb891, so we can check that the develop branch of the fork has this commit, which confirms that it is up to date with the latest version of Taskwarrior.
4. A fork of the develop branch was created using the commit 48fb891 as the base, and this new branch was named wingtask-v3.4.2. ```bash git checkout -b wingtask-v3.4.2 48fb891```
5. Patches were applied to the branch for the extended behavior of WingTask.

## Future updating

The wingtask-v3.6.0 branch was made this way, from wingtask-v3.4.2:

1. Fetch the upstream tags: `git fetch upstream --tags`.
2. Create the new branch from the release tag:
   `git checkout -b wingtask-vX.Y.Z vX.Y.Z`
3. Cherry-pick the fork commits from the previous WingTask branch, which
   are the commits on it after its upstream base:
   `git cherry-pick <first-fork-commit>^..wingtask-vA.B.C`
4. Resolve any conflicts so that parse stays read-only (it must never
   write a task) and the WingTask behavior is preserved.
5. Build, run `test/parse.test.py`, and update this README.
6. Apply any new extensions if needed.

## WingTask Integration

This needs to be done in the Dockerfile for production, and in Dockerfile.dev for development, the following code snippet can be used to install the forked version of Taskwarrior from source, this ensures that we have the latest version of Taskwarrior with our extensions for WingTask.

```bash
RUN cd /tmp && \
    git clone --depth 1 --branch wingtask-v3.6.0 https://github.com/timcase/taskwarrior.git && \
    cd taskwarrior && \
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && \
    cmake --build build && \
    cmake --install build && \
    cd / && \
    rm -rf /tmp/taskwarrior

```

Taskwarrior 3.6.0 needs Rust 1.94.1 or newer to build.

## Changelog

2025-12-16 Added a new read-only parse command that allows parsing a task without modifying it, this allows
           WingTask users to use taskwarrior syntax for creating tasks.
           Commits on wingtask-v3.6.0: ca2206488, b7db8d04c, 950d86118
2026-12-16 Rebased onto Taskwarrior 3.6.0 as wingtask-v3.6.0. parse now
           returns iter and iter_type as typed, with status "iterative"
           when iter is set. It never rejects them (bad values, a missing
           iter_type or date, or recur with iter): the caller validates
           them on save. Other parse output is unchanged from 3.4.2.
           Commit: 26b064f8a
