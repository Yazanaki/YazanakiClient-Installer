# The Yazanaki Client's Horizon

Horizon instances in the Yazanaki Client run on a modified build of
[Horizon](https://github.com/horizon-rust/horizon), Minecraft rewritten in Rust.
It is not an official Horizon build, and the Horizon project does not support it.

The source is Horizon's at the commit in [`COMMIT`](COMMIT) plus the changes in
[`patches/`](patches). Both are under the GNU LGPL 3.0 or later ([`LICENSE`](LICENSE)),
like Horizon itself.

What is different:

- Built without Horizon's extras (its `horizon-extras` feature and its official
  parts): no cosmetics, emotes, logos, Horizon settings pages, Play with
  Friends, Discord presence or player count ping.
- Calls into mods no longer wake a helper thread each time, which cost FPS.
- The HUD is kept between frames with mods installed too, and drawn anew at most
  60 times a second. Mods' `gui_render_post` still runs in every frame.
- A mod is stopped after one second in a call instead of 100 ms.
- Auto reconnect, the old crouch pose and the light of burning arrows work in
  this build, for the Yazanaki menu to switch.
- The window and the program carry the Yazanaki Client's name and icon.

## Build it

The `Horizon engine` workflow does it. By hand, with the Rust version named in
Horizon's `tools/ci/rust-version`:

    git clone https://github.com/horizon-rust/horizon && cd horizon
    git checkout "$(cat ../engine/COMMIT)"
    git am ../engine/patches/*.patch
    cp -r ../engine/exporters exporters
    cargo build --release --locked --no-default-features --features audio,controllers -p horizon-game --bin horizon-client

`exporters/` holds Horizon's own compiled Java classes from its official build
of the same commit. Their source is `mods/horizon/src/test/java` in Horizon.
