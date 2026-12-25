## 0.11.1
### Added
- fixproj.toml: Added cleanup_commands.
### Changed
- Incorporated `TEST[...]` syntax for some tests.
- Reorganized some tests.
- Updated some doctests.

## 0.11.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.16.0,
  minilib-binary@0.9.0, asynctask@3.0.0, time@2.0.1.
- Added some doctests.

## 0.10.1
### Changed
- Added `-s` option and `CFLAGS=-Wall` option to the `make` command that builds `lib.o`.
- Changed following test code.
  - platform_test.fix: Changed `println` to `eprintln` to avoid misarrangement of the test output.

## 0.10.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0,
  minilib-binary@0.8.0, asynctask@2.0.1.
- Reorganized imports using `fix edit explicit-import`.

## 0.9.2
### Changed
- Added indirect dependencies.

## 0.9.1
### Changed
- Merged PR#5 (thanks to tttmmmyyyy san).
  - Enabled multi-threading for this project's own tests.

## 0.9.0
### Changed
- Merged PR#4 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
- Upgraded to minilib-binary@0.7.0, asynctask@2.0.0.

## 0.8.5
### Changed
- Upgraded to minilib-binary@0.6.4, asynctask@1.1.5.
- Modified some code to remove the deprecation warnings.

## 0.8.3
### Changed
- Removed indirect dependencies.

## 0.8.2
### Changed
- Utilized minilib-common@0.12.3.

## 0.8.1
### Fixed
- Fixed potential dangling pointers. (`unsafe_from_c_str_ptr` -> `unsafe_from_c_str_ptr_io`)

## 0.8.0
### Changed
- fixproj.toml:
  - Bumped `fix_version` to 1.3.0.
  - Depends on minilib-common@0.12.0, minilib-binary@0.6.0.
  - Moved asynctask to test_dependencies.
  - Removed hashmap from dependencies.

## 0.7.1
### Added
- Minilib.IO.FileSystem: Added `lstat`, `is_symbolic_link`, `symlink`, `unlink_if_exists`.
### Changed
- Minilib.IO.FileSystem: Added a note about broken symlinks to the documentation for `file_exists`, `directory_exists`.

## 0.7.0
### Added
- Minilib.IO.FileSystem: Added `open_temp_file`, `with_temp_file`, `set_file_position`, `get_file_position`.
### Changed
- Functions that return IO/IOFail monads now use MonadIO/MonadIOFail.
- Improved error messages when an operation fails.

## 0.6.12
### Changed
- fixproj.toml: change versions of dependencies to "*"

## 0.6.10
### Added
- Minilib.IO.FileSystem: Added `chdir`, `getcwd`.
### Changed
- Minilib.IO.FileSystem: Changed most of `I32` to `CInt`.
- Minilib.IO.FileSystem: Updated documentation comments.
### Fixed
- Minilib.IO.FileSystem: Made most of `IO` and `IOFail` monads to be lazy.

## 0.6.9
### Changed
- Minilib.IO.Errno: `strerror_r` is now deprecated
- PR#3: update lib.c so that it can be compiled on macOS

## 0.6.7
### Changed
- adopt to type change in IOHandle::from_file_ptr
