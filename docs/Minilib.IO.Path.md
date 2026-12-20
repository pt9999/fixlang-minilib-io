# Minilib.IO.Path

Defined in minilib-io@0.11.0

File Path handling, such as joining paths and retrieving directory name.

## Values

### namespace Minilib.IO.Path

#### basename

Type: `Std::String -> Std::String`

Returns the last non-slash component. The trailing slashes are removed.

##### Parameters

- `path`: a path

##### Example

```fix
let name = basename("foo/bar/");
assert_eq(|_|"", "bar", name);;
let name = basename("foo/bar/baz");
assert_eq(|_|"", "baz", name);;
let name = basename("foo");
assert_eq(|_|"", "foo", name);;
let name = basename("/you/can/specify/absolute/path");
assert_eq(|_|"", "path", name)
```

#### dirname

Type: `Std::String -> Std::String`

`dirname(path)` returns the path with its last non-slash component and trailing slashes removed.
if `path` contains no `/`s, returns `"."`.

##### Parameters

- `path`: a path

##### Example

```fix
let dir = dirname("foo/bar/");
assert_eq(|_|"", "foo", dir);;
let dir = dirname("foo/bar/baz");
assert_eq(|_|"", "foo/bar", dir);;
let dir = dirname("foo");
assert_eq(|_|"", ".", dir);;
let dir = dirname("/you/can/specify/absolute/path");
assert_eq(|_|"", "/you/can/specify/absolute", dir)
```

#### is_path_sep

Type: `Std::U8 -> Std::Bool`

Checks if the byte is a path separator. Currently only '/' is supported.

##### Parameters

- `c`: a byte

##### Example

```fix
assert_eq(|_|"", true, is_path_sep('/'));;
assert_eq(|_|"", false, is_path_sep('\\'));;
assert_eq(|_|"", false, is_path_sep('a'))
```

#### join_paths

Type: `Std::Array Std::String -> Std::String`

Joins segments into a path.

Individual path segments are joined to form a single path.

Before joining, any existing path separators at the connection points are
removed; the segments are then joined with a path separator inserted between them.

##### Parameters

- `path_segments`: segments of a path

##### Example

```fix
let path = join_paths(["foo", "bar", "baz"]);
assert_eq(|_|"", "foo/bar/baz", path);;
let path = join_paths(["/usr/", "local", "bin/fix"]);
assert_eq(|_|"", "/usr/local/bin/fix", path)
```

#### relativize

Type: `Std::String -> Std::String -> Std::Result Std::ErrMsg Std::String`

Constructs a relative path from `base` to `target`.

`base` and `target` should have the same type (i.e. relative path or absolute path).
If only one of `base` and `target` is an absolute path, "different type of path" error is returned.

If `base` == `target`, then an empty string is returned.

##### Parameters

- `target`: a target path
- `base`: a base path

##### Example

```fix
let path = "/usr/".relativize("/usr/bin/ls");
assert_eq(|_|"", ok $ "bin/ls", path);;
let path = "/usr".relativize("/usr/bin/ls");
assert_eq(|_|"", ok $ "bin/ls", path);;
let path = "/usr/bin".relativize("/usr/bin/ls");
assert_eq(|_|"", ok $ "ls", path);;
let path = "/usr/local".relativize("/usr/bin/ls");
assert_eq(|_|"", ok $ "../bin/ls", path);;
let path = "foo/bar/baz".relativize("abc/def");
assert_eq(|_|"", ok $ "../../../abc/def", path);;
let path = "foo/bar/baz".relativize("foo/bar/baz");
assert_eq(|_|"", ok $ "", path);;
let path = "/an/absolute/path".relativize("a/relative/path");
assert_eq(|_|"", err $ "different type of path", path);;
let path = "a/relative/path".relativize("/an/absolute/path");
assert_eq(|_|"", err $ "different type of path", path)
```

## Types and aliases

## Traits and aliases

## Trait implementations