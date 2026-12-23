# Changelog

What changed in fay, newest first. Versions are the ones published on crates.io. 0.1.0 to 0.1.4 were all published on 2022-09-25 while the first version was being set up, so they share one section.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a Sponsor button (Buy Me a Coffee), a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [0.1.7] - 2022-12-07

### Added

- The menu title shows the version of fay you are running.

### Fixed

- A `cd` in a saved list now changes the folder for the commands after it.

## [0.1.6] - 2022-12-07

### Added

- Commands that ask for input work: the next lines in a saved list are typed in as answers.

### Changed

- Each command's output shows live while it runs.

## [0.1.5] - 2022-09-26

### Changed

- Uses a smaller JSON library, so fay is lighter.

## [0.1.4] - 2022-09-25

### Added

- First version: save a series of shell commands under one name and run them all by picking the name from a menu.
- Add, edit and delete saved command lists; empty names are refused.
- Works with bash or cmd on Windows, macOS and Linux; saved commands are kept in a plain JSON file.
- Docs: README with a demo and install steps for crates.io.
