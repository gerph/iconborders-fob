# Fob for RISC OS

An alternative RISC OS Wimp icon-border provider, with a sample of the
button styles it draws.

![Fob button borders in different states and styles](docs/Buttons.png)

```mermaid
flowchart LR
    client["Wimp icon redraw"] -->|calls| component["IconBorderFob"]
    component -->|plots| output["Fob button border"]
```

## Integration

The provider uses the icon flags, bounds and window background to select and
draw the button border. The example button sheet illustrates its supported
appearances.

See the [IconBorders overview](https://gitlab.gerph.org/riscos/riscos/-/tree/master/Sources/Desktop/IconBorders) for the wider component relationships.

## Documentation and source

- [docs/!ReadMe](docs/%21ReadMe)
- [docs/Buttons.png](docs/Buttons.png)
- [c/borders](c/borders)

## Building

In the RISC OS build environment, run this command from the component directory.

```sh
riscos-amu -f Makefile,fe1 ram
```

The 32-bit output is `rm32/IconBorderFob,ffa`.
