# Changes in GAP.jl

## Version 0.18.0-DEV (released YYYY-MM-DD)

- **Breaking:** Update to GAP 4.17.0
- Update the GAP package distribution to 4.17.0

## Version 0.17.12 (released 2026-11-30)

- Declare compatibility with AbstractAlgebra 0.52
- Declare compatibility with Nemo 0.58
- Update the `guarana` GAP package to 0.96.4
- Speed up conversion of `Bool`s, wrapped Julia objects and component
  or positional GAP objects between GAP and Julia
- Updated for compatibility with Julia 1.15 nightly builds
- Several "behind the scenes" changes that should be invisible for most users

## Version 0.17.11 (released 2026-11-10)

- Updated for compatibility with Julia 1.14 and 1.15 nightly builds

## Version 0.17.10 (released 2026-10-26)

- Updated for compatibility with Julia 1.15 nightly builds
- Fix the Julia-based method for `Download` deleting an existing target
  file when a download fails
- Treat `maxTime := 0` in the Julia-based method for `Download` as "no
  timeout", as documented in GAP's utils package

## Version 0.17.9 (released 2026-10-18)

- Make iteration over GAP lists, iterators and collections allocation-free;
  `for x in obj`, `enumerate` and `zip` now cost the same as indexing

## Version 0.17.8 (released 2026-10-07)

- Declare compatibility with AbstractAlgebra 0.51
- Declare compatibility with Nemo 0.57
- Adjust some tests for compatibility with future GAP releases

## Version 0.17.7 (released 2026-09-24)

- Updated for compatibility with latest Julia nightly builds

## Version 0.17.6 (released 2026-09-10)

- Speed up `collect` and list comprehensions for GAP lists
- Avoid boxing immediate integers in wrapped GAP calls (reduces
  allocations and improves performance)
- Avoid `Core.Box` allocations in closures
- Several "behind the scenes" changes that should be invisible for most users
- Fix non-recursive conversion of GAP records to `Dict{Symbol,T}`: nested
  entries are now treated like those of lists, i.e. no further conversion
  happens once the target type is reached

## Version 0.17.5 (released 2026-08-24)

- Update to GAP 4.16.1

## Version 0.17.4 (released 2026-08-11)

- Update the `browse` GAP package from 1.8.22 to 1.8.23
- Update the `crisp` GAP package from 1.4.8 to 1.4.11
- Update the `irredsol` GAP package from 1.4.4 to 1.4.6

## Version 0.17.3 (released 2026-08-05)

- Honor `Overrides.toml` UUID/name overrides for `GAP_pkg_*` artifacts
  when locating GAP package directories
- Fix the download URL of the `crisp` GAP package.

## Version 0.17.2 (released 2026-06-21)

- Update the `alnuth` GAP package to 4.0.2

## Version 0.17.1 (released 2026-06-21)

- Update the `alnuth` GAP package to 4.0.1

## Version 0.17.0 (released 2026-06-18)

- **Breaking:** Update to GAP 4.16.0
- Update the GAP package distribution to 4.16.0
- Update the `utils` GAP package to 0.96
- Add conversion from Nemo type `AbsSimpleNumFieldElem` to GAP objects
- Improve handling of GAP errors substantially, so that the origin
  of a GAP error is reported more accurately in the Julia REPL.
- Add keyword argument `code_coverage` to `create_gap_sh`

## Version 0.16.7 (released 2026-06-09)

- Set a timeout of 30 seconds for GAP's `Download` function,
  except if the user's `gap.ini` file defines already a finite timeout value.
- Make the manual of the `JuliaInterface` GAP package available for interactive
  access from a GAP session.
- Provide conversion from Nemo types `fpMatrix` and `FpMatrix` to GAP objects
- Declare compatibility with AbstractAlgebra 0.50
- Declare compatibility with Nemo 0.56

## Version 0.16.6 (released 2026-04-30)

- Declare compatibility with AbstractAlgebra 0.49
- Declare compatibility with Nemo 0.55

## Version 0.16.5 (released 2026-04-23)

- Update the `AtlasRep` GAP package from 2.1.9 to 2.1.10

## Version 0.16.4 (released 2026-02-23)

- Change `GAP.Packages.test` to throw an exception in case of technical
  problems (the package cannot be loaded, its testfile cannot be read)
- Update the `HeLP` GAP package from 4.0 to 4.1
- Optimize conversion of GAP strings to Julia symbols
- Optimize conversion of `ZZRingElem` and `QQFieldElem` to GAP objects
- Optimize conversion of `MatElem` to GAP matrices in general, and even
  more so for `ZZMatrix`, `QQMatrix`
- Fix loading GAP.jl when its package directory is read-only

## Version 0.16.3 (released 2026-01-15)

- `create_gap_sh` now accepts an optional second argument
  to specify the name of the created script (defaulting to `gap.sh`).
- Update the `CrystCat` GAP package from 1.1.10 to 1.1.11
- Update the `Wedderga` GAP package from 4.11.1 to 4.11.2
- Update the `hap` GAP package from 1.70 to 1.74
- Add dependency on `polymake_jll` to provide a `polymake` executable
  for use by the `polymaking`, `hap`, and `hapcryst` GAP packages
- Fix `GAP.versioninfo` to correctly report all precompiled binaries
  of GAP packages that are available
- Declare compatibility with AbstractAlgebra 0.48
- Declare compatibility with Nemo 0.54

## Version 0.16.2 (released 2025-12-02)

- Declare compatibility with Nemo 0.53
- Optimize conversion from `Symbol` to `GapObj`

## Version 0.16.1 (released 2025-11-05)

- In the Nemo package extension, add `GAP.GapInt(::ZZRingElem)` as an alias
  for `GAP.GapObj(::ZZRingElem)`.
- Several "behind the scenes" changes that should be invisible for most users.

## Version 0.16.0 (released 2025-10-23)

- **Breaking:** Update to GAP 4.15.1.
- **Breaking:** Change the default behaviour of `gap_to_julia`
  w.r.t. the recursive conversion of subobjects.
  Now `gap_to_julia(T, obj)` converts subobjects of `obj` only until the
  result has the type `T`.
  In order to convert subobjects of `obj` recursively,
  one can call `gap_to_julia(T, obj; recursive = true)`.
  In earlier versions, recursive conversion was the default,
  and `gap_to_julia(T, obj; recursive = false)` was used to request
  non-recursive conversion.
- **Breaking:** Do not support the optional `GapCacheDict` argument for
  `GapObj` anymore, because recursive conversion to GAP is handled by
  `GAP.GapObj_internal` and does not involve calls to `GapObj`.
  We had always stated in the documentation that users should not enter
  this argument because it gets created automatically in recursive conversions.
- Add `GAP.@include(filepath)` as a counterpart to julia's `include(filepath)`,
  for reading GAP files into the GAP session.
- Fix `GAP.Packages.test` to work correctly when the package to be tested
  quits GAP with a boolean exit code.

## Version 0.15.4 (released 2025-10-15)

- Improve compatibility with latest Julia nightly builds.

## Version 0.15.3 (released 2025-09-24)

- Drop dependency on `Pkg`.
- `create_gap_sh` now expands `~` to the user's home directory in
  the provided path.
- Fix some edgecases in `GAP.Packages.versioninfo` when working with
  local GAP packages.
- Several "behind the scenes" changes that should be invisible for most users.

## Version 0.15.2 (released 2025-09-06)

- Declare compatibility with Nemo 0.52

## Version 0.15.1 (released 2025-09-06)

- Declare compatibility with AbstractAlgebra 0.47

## Version 0.15.0 (released 2025-08-26)

- Drop support for Julia 1.6 to 1.9; require Julia 1.10 or later.
- **Breaking:** Remove `julia_to_gap` (code which called it, say as
  `julia_to_gap(val)`, can instead use `GapObj(val)`; code that provided
  custom methods for it should instead use the `GAP.@install` macro).
- **Breaking:** Rewrite GAP to Julia conversion (similar to how we rewrote the
  Julia to GAP conversion in 0.12.0), in order to speed it up, reduce
  allocations, and make future improvements easier. This should not affect
  most code, but anyone implementing custom `gap_to_julia` methods should now
  instead define `gap_to_julia_internal` methods. For example, change

      GAP.gap_to_julia(::Type{MyType}, obj::GapObj; recursive::Bool = true) = ...

  to

      GAP.gap_to_julia_internal(::Type{MyType}, obj::GapObj, ::GAP.JuliaCacheDict,
                                ::Val{recursive}) where recursive = ...

  Other code should generally avoid using `gap_to_julia` and instead call
  explicit constructors. For example, instead of `gap_to_julia(Vector{Int},
  x)` write `Vector{Int}(x)`. And instead of `gap_to_julia(x)` (which
  "guesses") a conversion, use an explicit type conversion, so e.g. `Int(x)`
  or `Vector{Int}(x)` etc. -- this improves the readability of your code.
- Add a package extension for [Nemo.jl](https://github.com/Nemocas/Nemo.jl/)
  that defines conversion methods for some of its basic types to/from GAP.
- Improve support for upcoming Julia 1.13.
- Several "behind the scenes" changes that should be invisible for most users.

## Version 0.14.2 (released 2025-07-14)

- Declare compatibility with AbstractAlgebra 0.46

## Version 0.14.1 (released 2025-07-02)

- Fix bundled pre-build binaries for the `juliainterface` GAP package.

## Version 0.14.0 (released 2025-07-02)

- **Breaking:** GAP.jl no longer creates a GAP root on startup that its
  dependents can use. Instead, dependent packages should add their own GAP
  root using `GAP.Globals.ExtendRootDirectories`.
- **Breaking:** `GAP.sysinfo` now contains the data from the `sysinfo.gap`
  file that was bundled with the GAP installation, without any modifications
  by GAP.jl.
- **Breaking:** Remove hack that made sure that in GAP accessing `Julia.GAP`
  always returns the `GAP` package module, even when `GAP` was not loaded
  directly by the user (e.g. if it was loaded indirectly from `Oscar`). To
  access the `GAP` module reliably, use the GAP variable `GAP_jl` instead.
- **Breaking:** Remove the GAP filter `IsJuliaWrapper` and its special
  treatment. Its purpose was to automatically replace a GAP object by its
  `JuliaPointer` value when accessing the GAP object from the Julia side. The
  main drawback was that it was virtually impossible to deal with such a GAP
  object on the Julia side. For details, see
  <https://github.com/oscar-system/GAP.jl/issues/1193>.
- Add the GAP function `JuliaType`, for constructing parametrized Julia types in GAP
- Clarify licensing terms
- Several "behind the scenes" changes that should be invisible for most users

## Version 0.13.4 (released 2025-06-02)

- Update JLLs for compatibility with latest Julia nightly builds

## Version 0.13.3 (released 2025-05-16)

- Support AbstractAlgebra 0.45
- Support a timeout parameter for GAP's `Download`

## Version 0.13.2 (released 2025-04-29)

- Ensure compatibility with upcoming Julia 1.12
- Several "behind the scenes" changes that should be invisible for most users

## Version 0.13.1 (released 2025-02-07)

- Add precompiled binaries for the `semigroups` GAP package
- Update the `PackageManager` GAP package from 1.6.0 to 1.6.1
- Fix compatibility issues with upcoming Julia 1.12
- Add initial support for Julia 1.13
- Introduce a global variable `GAP_jl` on the GAP side, which points to the
  `GAP` module on the Julia side. `GAP_jl` is currently equivalent to
  `Julia.GAP`, but the latter may be removed in a future breaking release
- Several "behind the scenes" changes that should be invisible for most users

## Version 0.13.0 (released 2025-01-12)

- **Breaking:** Update to GAP 4.14.0
- **Breaking:** Require `gap_to_julia` methods to handle `recursive`
  keyword argument (e.g. by adding `; recursive::Bool = true` to the
  argument list and otherwise ignoring it)
- Add `GAP.versioninfo()`
- Add `GAP.Packages.build_recursive(name)`
- Add `GAP.Packages.test(name)`
- Change `GAP.Packages.build(name)` to no longer try to build the package if
  it is already installed
- Optimize conversion of GAP strings to Julia strings, symbols or `Vector{UInt8}`
- Use individual artifacts for each GAP package distributed with GAP,
  instead of a single huge "artifact" containing all of them and which
  has to be downloaded for each update (now we can update GAP packages
  individually)
- Use precompiled binaries for the following GAP packages:
  - 4ti2interface
  - ace
  - anupq
  - browse
  - caratinterface
  - cddinterface
  - cohomolo
  - crypting
  - curlinterface
  - cvec
  - datastructures
  - deepthought
  - digraphs
  - edim
  - ferret
  - float
  - fplsa
  - gauss
  - grape
  - guava
  - io
  - json
  - kbmag
  - normalizinterface
  - nq
  - orb
  - profiling
  - simpcomp
  - singular
  - zeromqinterface

## Version 0.12.3 (released 2025-01-01)

- Fix a potential crash that may happen while loading GAP.jl

## Version 0.12.2 (released 2024-12-14)

- Support AbstractAlgebra 0.44

## Version 0.12.1 (released 2024-12-09)

- Add `GAP.Packages.build(name)`
- Add iteration over GAP iterators
- Reintroduce `julia_to_gap` for backward compatibility
- Improve evalstr to show syntax warnings

## Version 0.12.0 (released 2024-09-25)

- Remove GAP function `JuliaModule` (use `Julia.MODULENAME` etc. instead)
- Remove GAP function `JuliaFunction` (use `Julia.FUNCNAME` etc. instead)
- Support keyword arguments in `CallJuliaFunctionWithCatch`
- Stop wrapping Julia modules on the GAP side in special objects
- Rewrite `julia_to_gap`, in order to
  - make the installation of new conversion methods from Julia to GAP
    simpler and safer and
  - restrict the necessity to create dictionaries to situations where
    recursive conversions make sense.
  For that, the function `GAP.GapObj_internal`, the macro `GAP.@install`,
  and the type `GapCacheDict` were introduced.
- Many internal changes and refactoring that should have no user facing effect
  but will simplify future updates

## Version 0.11.4 (released 2024-09-19)

- Support AbstractAlgebra 0.43

## Version 0.11.3 (released 2024-09-16)

- Fix the availability check in `Packages.install` to handle transitive dependencies
- Add dependency on AbstractAlgebra
- Replace banner hiding code with the improved version from AbstractAlgebra
- Adjust `show` method for GAP objects to make use of AbstractAlgebra pretty printing

## Version 0.11.2 (released 2024-09-10)

- Update to GAP 4.13.1
- Add `GetJuliaScratchspace` to `JuliaInterface`
- Enhance `Packages.install`
- Fix access to Julia docstrings from the GAP session
- Restore compatibility with Julia nightly (for now)
- Remove the GAP user preference `IncludeJuliaStartupFile`
  that was used to control whether `~/.julia/config/startup.jl`
  gets included by Julia when GAP is started together with Julia
  via a `gap.sh` script.
  In this situation, one can now use the environment variable
  `JULIA_STARTUP_FILE_IN_GAP`;
  if its value is `yes` then the startup file gets included, otherwise not.
- Various janitorial changes

## Version 0.11.1 (released 2024-06-06)

- Optimize conversion from `UInt` to `GapObj`
- Allow `GapInt(x)` as shorthand for producing a GAP integer
- Show an error when trying to load GAP.jl while multithreaded GC is enabled
- Support `gap_to_julia(::AbstractVector)`
- Enhance `@wrap` so that it can produce wrapper functions which coerce
  arguments to GAP objects (see its docstring for details and examples)
- Various janitorial changes

## Version 0.11.0 (released 2024-04-05)

- Update to GAP 4.13.0
- Removed bundled `etc/BuildPackages.sh` (no longer needed)
- Fix GAP help access for Julia nightly
- Various janitorial changes

## Version 0.10.3 (released 2024-03-01)

- Fix TAB completion for e.g. 'GAP.Globals.MTX.S' in Julia >= 1.11

## Version 0.10.2 (released 2024-01-26)

- Add `GAP.Packages.locate_package`
- Enhance `GAP.Packages.load` to accept a URL string for the `install`
  keyword argument (see its documentation for details)
- Change package downloader code to a custom Downloader object to
  work around certain technical issues in Julia 1.10 and upwards

## Version 0.10.1 (released 2023-12-29)

- Optimize GAP function calls
- Improve type stability in a bunch of places
- Enhance `GAP.Packages.install` to work right if multiple Julia processes
  invoke it to install the same package simultaneously
- Various janitorial changes

## Version 0.10.0 (released 2023-10-10)

- Add `hasbangindex`, `hasbangproperty`
- Change `hash(::GapObj)` to throw an error (no general non-trivial
  hashing is possible for general GAP objects)
- Remove support for conversion to `AbstractString` (it was not
  meaningful anyway, and hopefully nobody used it; but if you did, just
  convert to `String` instead for an identical outcome)
- Teach `InteractiveUtils.edit` about GAP function
- Add options to `GAP.Package.install` etc. to help debug issues with it
- Various janitorial changes

## Version 0.9.8 (released 2023-09-11)

- Allow GAP.Obj(x,true) for recursive conversion (#910, #925)
- Improve documentation on special GAP syntax (#922, #929, #932)
- Work around a potential crash when GAP launches subprocesses (#906)
- If the environment variable `GAP_BARE_DEPS` is set, then GAP skips loading
  any of its packages, except for JuliaInterface (#912)
- Various janitorial changes

## Version 0.9.7 (released 2023-06-26)

- Allow passing a path to `GAP.Packages.load` instead of a package name
- Quote `@gap` and `g_str` results, to make those macros useful in functions
  (not just in the REPL)
- Improve documentation of `evalstr_ex`, `evalstr`
- Reduce the occurrences of `evalstr` in docstrings
- Prevent a race condition when doing `@everywhere using GAP`
- Various janitorial changes

## Version 0.9.6 (released 2023-05-10)

- Fix compatibility issues with upcoming Julia 1.10-DEV
- Various janitorial changes

## Version 0.9.5 (released 2023-05-02)

- Allow iterating over Julia objects from within GAP
- Various janitorial changes

## Version 0.9.4 (released 2023-03-04)

- Tweak @gapattribute to not require `import GAP: @gapwrap`
- Update OSCAR URL

## Version 0.9.3 (released 2023-02-05)

- Update package archives to a newer version (corresponding to GAP 4.12.2 plus
  some updates). Among other things this should fix troubles using GAP.jl
  under WSL.
- Catch `Downloads.download` errors, for better feedback when trying to install
  GAP packages while offline
- Update bundled `BuildPackages.sh` script to match GAP 4.12.2
- Fix building digraphs and a few other GAP packages

## Version 0.9.2 (released 2022-12-02)

- Silence scary warning about missing compiler
- Prepare for an upcoming change to serialization in Julia 1.10
- `Packages.install` and thus also `Packages.load` with argument
  `install = true` admit prescribing a version number of the package
  to be loaded/installed
- Document `recursive` keyword argument for `GAP.Obj` and `GAP.GapObj`

## Version 0.9.1 (released 2022-11-23)

- Added a longer example for using GAP.jl, based around the Rubik's cube
- Fix some minor type stability issues

## Version 0.9.0 (released 2022-11-01)

- Update to GAP 4.12.1.

## Version 0.8.5 (released 2022-10-18)

- Better (?) fix for the race condition the previous release was supposed to address

## Version 0.8.4 (released 2022-10-12)

- Avoid a race condition when loading GAP.jl concurrently in multiple processes

## Version 0.8.3 (released 2022-10-10)

- Improve the `gap_to_julia` and `julia_to_gap` documentation by providing
  an explicit list of types for which conversions are provided in GAP.jl
  (this information was already available in GAP manual for `JuliaInterface`,
  but not on the Julia side)
- Use `Scratch.jl` for the GAP root directory to hopefully avoid issues on
  systems where the Julia depot is read-only
- Fix banner printing issues in Julia >= 1.8
- Install a `GAP.Globals.Download` method if possible (will have an effect
  once we start to ship the latest version of the GAP package `utils`)

## Version 0.8.2 (released 2022-08-05)

- Switch GAP.Packages test to use `fga` instead of `io`

## Version 0.8.1 (released 2022-06-10)

- Add `getbangindex`, `setbangindex!`, `getbangproperty`, `setbangproperty!`,
  helpers to access to internals of positional and component objects
- Optimize speed of calls to GAP function without arguments
- Fix `Packages.install` to deal with more kinds of download errors
  (e.g. when the user is offline)

## Version 0.8.0 (released 2022-04-21)

- Upgrade to newer GAP snapshot
- Give helpful error if `GAP_jll` is not available
- Allow assigning Julia variables in arbitrary Julia modules from GAP.
  For example `Julia.x := 1` sets the variable `x` in the `Main` module,
  as does `Julia.Main.x := 1`.
- Change `@gapattribute` to use prefixes `has_` and `set_` instead of
  `has` and `set`. So for example for `@gapattribute isfinite(obj) = ...`
  the tester function now is `has_isfinite` instead of `hasisfinite` and
  the setter function is `set_isfinite` instead of `setisfinite`.
- Remove `Base.big(obj::GapObj)`: nothing was using it and it does not really
  fit conceptually into this package.
- Implement tab completion on GAP prompts for Julia module members;
  so e.g. typing `Julia.GA` followed by a tab key press is completed to
  `Julia.GAP`, and `Julia.GAP.` then suggests the names of all members
  of the `GAP` module
- Fix a bug where a warning issued when no C/C++ compiler could be found
  was accidentally turned into an error that prevented loading GAP.jl.
  Note that installing certain GAP packages still requires a C/C++ compiler.

## Version 0.7.7 (released 2022-02-14)

- Add `quiet` argument to `Packages.load`
- Fix compatibility with Julia nightly
- Replace some calls to low-level GAP functions by high-level synonyms,
  for better compatibility with future GAP releases

## Version 0.7.6 (released 2022-02-07)

- Improve how we show the error message triggered by a user trying to
  load GAP.jl on native Windows (which isn't supported)
- Rewrite `@wrap`, `@gapwrap` and `@gapattribute` to be better compatible
  with future Julia versions.

## Version 0.7.5 (released 2022-01-24)

- Improve type stability of the code for converting from GAP to Julia objects;
  now in many cases code calling it will get precise information about the
  result type, enabling better optimizations
- Fixed a bug in `@gapattribute` that manifested in a runtime error

## Version 0.7.4 (released 2022-01-18)

- Better banner suppression logic
- Restore use of `GAP_pkg_juliainterface_jll` (accidentally broken in the
  previous release)

## Version 0.7.3 (released 2022-01-01)

- Restore compatibility with Julia nightlies

## Version 0.7.2 (released 2021-11-17)

- Use `GAP_pkg_juliainterface_jll` to install a compiled version of the
  bundled C code, thus for basic use of GAP.jl no C/C++ compiler is needed
  anymore; this also avoids compatibility issues when switching back and forth
  between Julia 1.6 and 1.7
- Add support for REPL tab completion on members of `GAP.Globals`; e.g. if you
  enter `GAP.Globals.MTX.Is` into the REPL and press the TAB key twice, you
  should be offered a list of members of the record `GAP.Globals.MTX` whose
  name starts with `Is`.
- Fix a bug where running GAP through Julia via a `gap.sh` wrapper created
  using `GAP.create_gap_sh` could produce an error (specifically when a `QUIT`
  statement is encountered while processing a GAP file by passing its path as
  argument to `gap.sh`)
- Fix printing of certain containers; e.g. `repr(GAP.GapObj[])` confusingly
  produced the string `"GAP_jll.MPtr[]"`; it now gives `"GapObj[]"` resp.
  `"GAP.GapObj[]"` (depending on whether `using GAP` or `import GAP` were
  used to load GAP.jl)

## Version 0.7.1 (released 2021-10-29)

- Fix compatibility with Julia 1.6.0 and 1.6.1. (Note that we recommend using
  Julia 1.6.3 or newer anyway)
- Improve the GAP.jl manual; in particular, it now includes the manual of the
  JuliaInterface GAP package
- Optimize conversion of Julia ranges to GAP
- Update to a slightly newer GAP 4.12dev snapshot

## Version 0.7.0 (released 2021-10-08)

This is the first release of the 0.7.x series. It contains the following breaking
changes compared to the 0.6.x release:

- Require Julia 1.6 or later.
- Remove `LoadPackageAndExposeGlobals`. If you are using this, see
  <https://github.com/oscar-system/GAP.jl/pull/696> for alternatives.
- Remove all `convert` methods. If you were using `convert(GapObj, val)`,
  you can use `GapObj(val)` or `julia_to_gap(val)` instead. If you were
  using `convert(T,gapobj)`, use `T(gapobj)` or `julia_to_gap(gapobj)`
  instead.
- Remove `GAP.gap_exe()`. Instead please use `GAP.create_gap_sh(path)`.
- Remove GAP function `IsArgumentForJuliaFunction`. No replacement should
  be necessary.
- Remove GAP function `ImportJuliaModuleIntoGAP`. As a replacement, use
  `JuliaEvalString("import MODULENAME")`.
- Restrict `GapObj` constructor by adding a return type annotation that
  ensures only values of type `GapObj` are returned. If you relied on this
  also returning `Int`, `Bool` or `FFE`, please use the `GAP.Obj` constructor
  instead. If you relied on also Julia objects being returned, you should
  probably revise your code; but if you determine that you still really
  *really* have to do this, you can by using `julia_to_gap`.

Other changes:

- Add `GapInt` type union
- Patch the GAP package manager to perform downloads via Julia's
  `Downloads.download` to avoid certain failure scenarios
- Add `@wrap` macro as an alternative to `@gapwrap` for certain use cases.
- Don't show the GAP banner if Julia is started with the `--quiet` flag
- Call the GAP AtExit handler when exiting Julia, so that e.g. the command
  line history is saved (if the user enabled this in their preferences) or
  temporary directories are removed.
- Many internal changes and refactoring


## Version 0.6.2 (released 2021-08-31)

- use latest versions of `GAP_jll`, `GAP_lib_jll`

## Version 0.6.1 (released 2021-08-19)

## Version 0.6.0 (released 2021-07-28)

## Version 0.5.2 (released 2021-02-14)

## Version 0.5.1 (released 2021-01-07)

## Version 0.5.0 (released 2020-12-11)

## Version 0.4.4 (released 2020-09-06)

## Version 0.4.3 (released 2020-08-04)

## Version 0.4.2 (released 2020-07-09)

## Version 0.4.1 (released 2020-05-21)

## Version 0.4.0 (released 2020-05-13)

- Add GAP.prompt() function which gives a GAP prompt inside Julia
- Add support for Julia keyword arguments on the GAP side
- Overload the Julia 'in' operator for GAP objects
- Add conversion constructors for various Julia types, to allow for more
  idiomatic Julia code accessing GAP objects
- Improve GAP <-> Julia conversion
- Show the GAP banner again by default, unless we are being loaded from Oscar.jl
- Switch to Julia "artifact" system for downloading the GAP sources,
  which can save time and disk space when rebuilding or reinstalling GAP.jl
- Complete overhaul of the build process for GAP, making it more robust
- Ensure that we link against the same GMP and readline as other components of
  OSCAR do
- Remove the implicit dependency on LinearAlgebra.jl
- Fix a bunch of minor bugs
- Various janitorial changes


## Version 0.3.5 (released 2020-03-22)
