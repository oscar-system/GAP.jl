# Maintainer README

Some information for maintainers of the GAP.jl packages

## Making releases

1. Switch to the `master` branch and `cd` into the root directory of the git repository.
   Create a new branch for the version bump and switch to it.

2. Update the version of the Julia and GAP packages by invoking the script
   `etc/update_version.sh` with the new version as argument. Example:
   `etc/update_version.sh 0.3.0` (by the way, this is a shell script which calls
   `perl` right now; it would make sense to rewrite it as a Julia script to avoid
   the need for perl).

3. Check that the `CHANGES.md` file is up to date; update it if necessary.

4. Push the new branch to GitHub and create a pull request for it. Wait for CI to pass and merge it.

5. Comment on the commit on GitHub with the message `@JuliaRegistrator register`
   ([see here for an example](https://github.com/oscar-system/GAP.jl/commit/159c6fd580e9d9cfbc1877a0856c4a5f9ecaba4d)).

The latter works because we have set up a GitHub Action for
[Julia TagBot](https://github.com/marketplace/actions/julia-tagbot) to tag and
make the release automatically.


## Using GAP.jl with a different version of GAP than what `GAP_jll` provides

This can be useful for various reasons, e.g.

- you need to test GAP.jl with a newer GAP version, perhaps even its master branch,
- you need to test with a newer Julia version that breaks binary compatibility,
- you need to test with a Julia debug build.

For this to work, follow these instructions:

1. Obtain a copy of the GAP sources, probably from a clone of the GAP git repository.
   Let's say this is in directory `GAPROOT`.

2. Compile GAP inside GAPROOT once (this is to ensure `build/c_oper1.c` and
  `build/c_type1.c` are present).

3. Build GAP with the Julia version of your choice by executing the `etc/setup_override_dir.jl`
   script. It takes as first argument the GAPROOT, and as second argument the place where
   the result shall be installed.

   To give a concrete example you could invoke

        julia --project etc/setup_override_dir.jl $GAPROOT /tmp/gap_jll_override

4. Use the `etc/run_with_override.jl` script with the exact same Julia executable.

        julia --project etc/run_with_override.jl /tmp/gap_jll_override

5. This configures the override in-process; pass code via `-e` or a script file.
   For example, `-e "using GAP"` loads GAP.jl with the override in effect.

NOTE: If the GAP kernel major version of the override differs from
`GAP_JLL_KERNEL_MAJOR_VERSION` in `src/GAP_pkg.jl`, the kernel extensions
from the `GAP_pkg_*_jll`s are not used. GAP packages then need kernel
extensions compiled in their own `bin` directories, otherwise they fail to
load. Outside of `etc/run_with_override.jl`, such a mismatch is an error.


## Directions for updating GAP.jl

`GAP.jl` depends on the GAP kernel, the GAP library,
and some glue code in the `JuliaInterface` GAP package,
which is located in the `pkg/JuliaInterface/` directory.
Additionally, there are various GAP packages that either
depend on a GAP kernel extension, or some binary that
is not part of GAP.

Compiled versions of each are distributed to users
as binary artifacts via the Julia "JLL" packages `GAP_jll`,
`GAP_lib_jll`, `GAP_pkg_juliainterface_jll`, and
various `GAP_pkg_*_jll` packages (where `*` stands for
the name of the GAP package written in all lowercase).

The build recipes for these JLL packages can be found here:

- <https://github.com/JuliaPackaging/Yggdrasil/blob/master/G/GAP/build_tarballs.jl>
- <https://github.com/JuliaPackaging/Yggdrasil/blob/master/G/GAP_lib/build_tarballs.jl>
- <https://github.com/JuliaPackaging/Yggdrasil/blob/master/G/GAP_pkg/GAP_pkg_juliainterface/build_tarballs.jl>
- <https://github.com/JuliaPackaging/Yggdrasil/tree/master/G/GAP_pkg>

### Updating the glue code in `juliainterface`

Suppose just the code in `juliainterface` was updated, without any changes to GAP itself.
Then `GAP_pkg_juliainterface_jll` needs to be rebuilt before the next GAP.jl release.
One can detect that such a rebuild is necessary when the CI job `treehash` in the GAP.jl
repository fails in a PR.

1. Merge that PR.

2. After the changes are merged (and before the next `GAP.jl` release), update
   the `GAP_pkg_juliainterface` build recipe with a new version number and using the
   latest commit SHA for the `master` branch of `GAP.jl`.
   > ex: <https://github.com/JuliaPackaging/Yggdrasil/pull/11582>

3. Wait for this to be merged into Yggdrasil, and then wait for the registry
   to pick up the new version of `GAP_pkg_juliainterface_jll`.
   > ex: <https://github.com/JuliaRegistries/General/pull/134045>

4. Bump the dependency in `GAP.jl` to whatever version number was used in Step 2.
   In this PR, the `treehash` CI job should succeed.
   > ex: <https://github.com/oscar-system/GAP.jl/pull/1200>

5. (Optional) Release a new `GAP.jl` (see above).


### Build against a new `libjulia` version

This needs to be done regularly, or as soon as some weird crashes start
happening on a new julia release or on julia nightly.

1. Wait for someone to update `libjulia_jll` to a new version.

2. Update the GAP build recipe by changing the `libjulia_jll` version number to the new one.
   There is usually no need to change any other version number in the recipe.
   However, if `libjulia_jll` changed its supported julia versions between the two versions,
   you need to increase the patch part of `version`.
   > ex: <https://github.com/JuliaPackaging/Yggdrasil/pull/11656>
   > ex: TODO add link for an example where `version` needed to be changed

3. Wait for the Yggdrasil merge, and wait for the registry.
   > ex: <https://github.com/JuliaRegistries/General/pull/134713>

4. Update the `GAP_pkg_juliainterface` build recipe by changing the `libjulia_jll` version number to the new one.
   There is usually no need to change any other version number in the recipe.
   However, if `libjulia_jll` changed its supported julia versions between the two versions,
   you need to increase the patch part of `offset`.
   > ex: <https://github.com/JuliaPackaging/Yggdrasil/pull/11659>
   > ex: TODO add link for an example where `offset` needed to be changed

5. Wait for the Yggdrasil merge, and wait for the registry.
   > ex: <https://github.com/JuliaRegistries/General/pull/134734>

6. In case you changed the `version` in step 2 or the `offset` in step 4,
   create a PR in `GAP.jl` to update the compat bounds for `GAP_jll` and/or
   `GAP_pkg_juliainterface_jll` accordingly.
   You can find the new version numbers in the registry PRs from steps 3 and 5.
   > ex: TODO add link for an example PR

### Updating GAP

After a new GAP version is released, the following steps are necessary to update
all of the JLL packages that depend on GAP.

1. Update the GAP build recipe with the new `upstream_version` and SHA256 of `gap-<version>-core.tar.gz`.
   Furthermore, update the `version`; usually this is the `upstream_version` component-wise
   multiplied by 100.
   > ex: <https://github.com/JuliaPackaging/Yggdrasil/pull/12345>

2. Wait for the Yggdrasil merge, and wait for the registry.
   > ex: <https://github.com/JuliaRegistries/General/pull/140789>

3. Update the GAP_lib build recipe with the new `upstream_version` and SHA256 of `gap-<version>.tar.gz`.
   Furthermore, update the `version`; usually this is the `upstream_version` component-wise
   multiplied by 100.
   > ex: <https://github.com/JuliaPackaging/Yggdrasil/pull/12346>

4. Wait for the Yggdrasil merge, and wait for the registry.
   > ex: <https://github.com/JuliaRegistries/General/pull/140790>

5. In Yggdrasil in the file `G/GAP_pkg/update.jl`, update the following variables:
   - `gap_upstream_version` to the new GAP version.
   - `gap_version` to the `version` from step 1. If the GAP release is ABI-compatible
     with the previous one, then this can remain unchanged.
   - `gap_lib_version` to the `version` from step 3. If the GAP release is ABI-compatible
     with the previous one, then this can remain unchanged.
   - juliainterface `upstream_version` to the version that the next release of `GAP.jl` (that contains
     the new GAP version) will have.
   Create a PR for this change.
   *Important:* Each commit message in this PR should contain `[skip build]`, while the PR description
   and merge commit message should instead contain `[skip ci]`. This avoids triggering unnecessary builds.

6. Run the `G/GAP_pkg/update.jl` script locally (see the top of that file for instructions).
   For each `GAP_pkg_*` folder that was updated, create a separate PR with the changes to that folder only.
   Wait for all of these PRs to be merged, and wait for the registry to pick up the new versions of all
   `GAP_pkg_*_jll` packages.

7. In `GAP.jl`, create a PR with the following changes:
   1. Run `julia --project=etc etc/update_artifacts.jl` with the new GAP version as argument to update the `Artifacts.toml` file.
      See the top of that script for instructions.
   2. Run `julia --project=etc etc/update_jll_versions.jl` with the new GAP version as argument to update the
      `GAP*_jll` compat bounds in `Project.toml`. It pins every JLL to the newest registered build of the
      package version shipped by this GAP release, so the registry must already have picked up all versions
      from step 6; whatever is still missing is reported instead of written. The script prints its proposal
      and only edits `Project.toml` when passed `--write`.
      See the top of that script for instructions.
   3. Update the compat bound for `GAP_pkg_juliainterface_jll` by hand, with a `=` prefix. You can find the
      new version number in the registry PR from step 6. The script skips it as long as the `version` in
      `Project.toml` still differs from the juliainterface `upstream_version` chosen in step 5.
   4. If the GAP release is not ABI-compatible with the previous one, update the minor part of the version
      of `GAP.jl` in its `Project.toml`
   5. If the GAP kernel major version (`kernel_major_version` in GAP's `configure.ac`) changed,
      update `GAP_JLL_KERNEL_MAJOR_VERSION` in `src/GAP_pkg.jl` accordingly.
   6. If the GAP release was created from a new release branch (e.g. `stable-4.15` instead of `stable-4.14`),
      then update occurrences in `.github/workflows/gap.yml` accordingly. Furthermore, rename the subfolders
      of `.github/workflows/GAP_patches/` accordingly.
   Wait for the PR to pass CI (including the `treehash` job) and merge it.
   > ex: <https://github.com/oscar-system/GAP.jl/pull/1274> for an ABI-compatible GAP update.
   > ex: <https://github.com/oscar-system/GAP.jl/pull/1244> for a non-ABI-compatible GAP update. Note
     that the version of `GAP.jl` was not updated here, since this was already done in a previous PR.

8. (Optional) Release a new `GAP.jl` (see above).

### Testing a GAP pre-release

To test a GAP pre-release against GAP.jl and Oscar.jl, build the JLLs from the
Yggdrasil recipes as in "Updating GAP", but deploy them locally instead of
registering them. Keep the changes for the final release on one branch per
recipe, and local-only changes in separate commits on top.

All JLLs are deployed to `Pkg.devdir()`, by default `~/.julia/dev`.
Deploying again for a later pre-release overwrites the JLLs there, but only
for the platforms built, so build the same platforms each time.

1. Update the GAP recipe as in step 1 of "Updating GAP". Choose a `version`
   below that of the final release, e.g. `400.1690.0` for `4.17.0-beta1`
   (the release gets `400.1700.0`). Then build it and turn the deployed
   `GAP_jll` into a git repository, so the `GAP_pkg_*` recipes can depend on it:

       cd G/GAP
       julia --project build_tarballs.jl --verbose --deploy=local
       cd ~/.julia/dev/GAP_jll && git init && git add -A && git commit -m "local build"

   After deploying again, commit again; the recipes use the committed state.

   Without a platform argument, this builds all platforms. For a quicker test,
   pass the host platform, e.g. `x86_64-linux-gnu-julia_version+1.12.0`.

2. Update and build the GAP_lib recipe the same way.

3. In `G/GAP_pkg`, update `update.jl` as in step 5 of "Updating GAP". In a
   local-only commit, set the `GitSource` in
   `GAP_pkg_juliainterface/build_tarballs.jl` to the GAP.jl commit to test
   (it must be pushed to GitHub), and replace the `GAP_jll` dependency in `common.jl` and
   `GAP_pkg_juliainterface/build_tarballs.jl` by

       Dependency(PackageSpec(name="GAP_jll", path=joinpath(Pkg.devdir(), "GAP_jll")))

   Then run `update.jl` and build each updated recipe. `G/GAP_pkg` has its
   own `Project.toml`, so pass the Yggdrasil root as project:

       cd GAP_pkg_foo
       julia --project=../../.. build_tarballs.jl --verbose --deploy=local

   `update.jl` skips recipes without a `gap_version`, e.g. `GAP_pkg_ace`;
   they don't depend on `GAP_jll` and need no rebuild.

4. In GAP.jl, apply steps 7.1 and 7.5 of "Updating GAP", and develop
   the JLLs:

       julia --project -e 'using Pkg; d = Pkg.devdir(); Pkg.develop([PackageSpec(path=joinpath(d, p)) for p in readdir(d) if startswith(p, "GAP")])'

   This adds a `[sources]` section to `Project.toml`; don't commit it.
   `etc/update_jll_versions.jl` only knows registered versions, so set the
   `GAP*_jll` compat bounds to the deployed versions:

       for d in ~/.julia/dev/GAP*; do
         p=$(basename $d)
         v=$(sed -n 's/^version = "\([^"+]*\).*"/\1/p' $d/Project.toml)
         op="~"; [ $p = GAP_pkg_juliainterface_jll ] && op="="
         sed -i "/^\[compat\]/,\$ s/^$p = .*/$p = \"$op$v\"/" Project.toml
       done

   Then run the GAP.jl tests:

       julia --project -e 'using Pkg; Pkg.test("GAP")'

5. Next to the clones of GAP.jl and Oscar.jl, run Oscar's test subsets in a
   temporary environment with both and the JLLs developed:

       for s in short long book; do
         OSCAR_TEST_SUBSET=$s julia --project=@temp -e '
           using Pkg
           d = Pkg.devdir()
           Pkg.develop([PackageSpec(path="GAP.jl"); PackageSpec(path="Oscar.jl"); [PackageSpec(path=joinpath(d, p)) for p in readdir(d) if startswith(p, "GAP")]])
           Pkg.test("Oscar"; test_args=["-j16"])'
       done
