<div align="center">

# lib

**Shared Nix helpers for [viicslen-nix/nixos](https://github.com/viicslen-nix/nixos) and its subflakes.**

[![Nix flake](https://img.shields.io/badge/Nix-flake-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.wiki/wiki/Flakes)
[![nixpkgs unstable](https://img.shields.io/badge/nixpkgs-unstable-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://github.com/NixOS/nixpkgs/tree/nixos-unstable)
[![treefmt](https://img.shields.io/badge/lint-deadnix_·_statix_·_alejandra-41439A?style=flat-square)](https://github.com/numtide/treefmt-nix)

</div>

A flake whose main output is `lib`, a set of plain functions: option helpers,
module discovery, overlays, omniflake wiring, impermanence, containers, AI
skills and Wayland menus. Nothing here is a NixOS module; you call the
functions from your own flake or modules.

## Use it

```nix
inputs.viicslen-lib = {
  url = "github:viicslen-nix/lib";
  inputs.nixpkgs.follows = "nixpkgs";   # helpers then use your nixpkgs
};

outputs = {viicslen-lib, ...}: let
  vlib = viicslen-lib.lib;
in {
  packages = vlib.genSystems (system: {default = (vlib.pkgsFor system).hello;});
};
```

## What's in `lib`

| Attribute | Provides |
| --- | --- |
| `defaultSystems`, `genSystems` | The `nix-systems/default` list, and `genAttrs` over it |
| `pkgsFor`, `pkgFromSystem`, `callPackageForSystem` | nixpkgs per system, unfree allowed |
| `options` | `mkEnabledOption` (on by default), `mkDefaultAttrs`, `mkDefaultRecursive` |
| `discovery` | Find every `default.nix` (skipping `_` paths), build a nested tree |
| `overlays` | `pkgs.inputs.<flake>` and `pkgs.stable`-style channel overlays |
| `omni` | `mkInputs`: resolve omniflake pins into `inputs` |
| `containers` | Host option, mkcert domains, Traefik labels, `idmap` |
| `persistence` | Impermanence entries that apply only when impermanence is on |
| `skills` | Build, select and patch AI-agent skill sets |
| `umport` | Recursive `.nix` importer, from [yunfachi/nypkgs](https://github.com/yunfachi/nypkgs) |
| `wayland {pkgs, lib}` | `mkRecordCmd` (wl-screenrec), `mkMenu` (wlr-which-key) |
| `hosts`, `modules` | Legacy auto-wiring; nothing calls them any more |

A few helpers write option paths that are conventions of the nixos repo
(`modules.functionality.impermanence`, `modules.programs.mkcert`).

<details>
<summary><b>Examples</b></summary>

```nix
# Option helpers; the nixos repo extends lib with them
lib' = lib.extend (_: _: viicslen-lib.lib.options);
options.modules.foo.enable = lib'.mkEnabledOption "foo";

# Container labels
extraOptions = ["--network=local"] ++ vlib.containers.mkTraefikLabels {
  name = "qdrant"; host = "qdrant.local"; port = 6333;
};

# Patch an upstream skill; evaluation fails if a `from` is no longer there
vlib.skills.patchSkill "${skills-input}/tdd/SKILL.md" [
  { from = "anchor text upstream"; to = "replacement"; }
]

# Wayland
wl = vlib.wayland { inherit pkgs lib; };
wl.mkMenu [ { key = "q"; desc = "Stop"; cmd = "pkill -INT wl-screenrec"; } ]
```

</details>

## Working on it

```sh
nix fmt            # deadnix, statix, alejandra
nix flake check    # formatting and statix
```

Put a new helper in its own file and add it to `lib` in `flake.nix`, the only
entry point. In the nixos repo this flake is `flakes/lib`, consumed as
`viicslen-lib`, so hosts see a bump only after `just update-input viicslen-lib`.
