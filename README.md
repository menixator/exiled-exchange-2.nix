# NixOS Flake for Exiled Exchange 2

Check [upstream project](https://github.com/Kvan7/Exiled-Exchange-2/) for more details. This is just a nix flake for it.

Tested with KDE 6

To run it as a once-off process:

```
nix run github:menixator/exiled-exchange-2.nix
```

Or add it to your `home.packages` or `environment.systemPackages`. The derivation should have a desktop file which will allow you to open it through the launcher

```nix
{exiled-exchange-2, pkgs, ...}: {
    home.packages  = [
        (exiled-exchange-2.packages.${pkgs.stdenv.hostPlatform.system}.default)
    ]
}
```

You might want to override the nixpkgs input as I won't be constantly updating this flake.

```nix
{
    inputs = {
        # or whatever nixpkgs version you primarily use
        nixpkgs = "github:nixos/nixpkgs/nixpkgs-unstable";
        exiled-exchange-2 = {
            url = "github:menixator/exiled-exchange-2.nix";
            inputs.nixpkgs.follows = "nixpkgs";
        };
    };
}
```


