---
type: Investigation
title: 'German umlauts on Plasma Wayland: carrying an xmodmap setup past X11'
description: How to keep the German umlauts and compose key from an X11 xmodmap setup after moving to Plasma Wayland, comparing keyd, a custom XKB layout, the compose key and the input-remapping daemons.
tags:
- linux
- wayland
- kde
- plasma
- keyboard
- xkb
- keyd
- german
- input
status: stable
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-10T09:25:00Z'
sources:
- id: keyd-manual
  resource: https://raw.githubusercontent.com/rvaiya/keyd/master/docs/keyd.scdoc
  title: 'keyd(1) manual page'
  last_modified: '2025-12-19'
- id: keyd-repo
  resource: https://github.com/rvaiya/keyd
  title: 'rvaiya/keyd'
  last_modified: '2025-12-19'
- id: arch-keyd
  resource: https://archlinux.org/packages/extra/x86_64/keyd/
  title: 'Arch Linux extra: keyd'
  last_modified: '2026-02-14'
---
**Context** - a working `.Xmodmap` gave German umlauts and a compose key on X11, and stopped
being read after the switch to Plasma on Wayland. The question: **what reproduces that behaviour
now, given control of the whole stack below the keyboard firmware?**

- **Configuration read**: `/home/felix/.Xmodmap`, six lines
- **Environment**: Manjaro, Plasma on Wayland (KWin), `us` layout with the `euro` variant
- **Version read**: keyd 2.6.0, packaged as `extra/keyd 2.6.0-5`[^arch-keyd]

## The setup that stopped working

The X11 mapping used two mechanisms, both provided by xmodmap:

```text
keycode 66  = Mode_switch        # Caps Lock as Level3
keycode 38  = a A adiaeresis Adiaeresis
keycode 30  = u U udiaeresis Udiaeresis
keycode 32  = o O odiaeresis Odiaeresis
keycode 39  = s S ssharp
keycode 108 = Multi_key          # Menu key as Compose
```

Holding Caps Lock and pressing `a`, `u` or `o` produced the umlaut, and `s` produced `ß`; the
Menu key opened a compose sequence. Neither mechanism is read on Wayland.

## Why the file cannot be carried over

Wayland does not read xmodmap. Input arrives through libinput from evdev, and the symbols a key
produces are decided by xkbcommon, which the compositor (KWin here) consults. The xmodmap model
of assigning symbols to keycodes per X server does not exist in that path. A fix therefore sits
on one of two sides of the compositor: below it, at the kernel input layer, or inside it, as an
XKB layout the compositor already knows.

## The options

| Approach | Where it sits | Reproduces the xmodmap | Cost |
| --- | --- | --- | --- |
| keyd | kernel, evdev/uinput | yes, Caps Lock as a layer | a systemd daemon; umlauts need a compose file |
| Custom XKB layout | xkbcommon, selected in Plasma | mostly; Level3 moves to AltGr | an XKB symbols file installed system-wide |
| Compose key | xkbcommon compose | no; three keystrokes per umlaut | built in, no files |
| kanata, kmonad | kernel | yes | a second daemon and a harder config language |
| Input Remapper | kernel, with a GUI | mostly | compositor-dependent, GUI-managed |
| IBus, Fcitx5 | input method layer | yes | heavy for four characters, interferes with typing |

### keyd sits below the compositor

keyd reads evdev and writes a virtual uinput device, so the same mapping works in a TTY, under
X11 and under Wayland, and survives a compositor restart[^keyd-repo]. Its configuration is
INI-like, stored under `/etc/keyd/*.conf`, and its core idea for this case is a *layer*: a named
set of bindings that occludes the main one whilst a key is held, optionally emulating a
modifier[^keyd-manual].

The mapping closest to the old file makes Caps Lock activate a layer:

```ini
[ids]
*

[main]
capslock = layer(umlaut)

[umlaut:G]
a = ä
A = Ä
u = ü
U = Ü
o = ö
O = Ö
s = ß
```

The `:G` suffix makes the layer emulate AltGr in the absence of an explicit binding, and the
`A = Ä` line is needed because shift has to be told the capital separately. Installation and
activation:

```bash
sudo pacman -S keyd
sudo keyd check            # validate every config before enabling
sudo systemctl enable --now keyd
```

### The Unicode caveat is the real cost

keyd does not emit `ä` as a keysym. It translates the UTF-8 character into a compose sequence
and emits that, which means the compose definitions shipped with keyd must be reachable and the
display server must be on the US layout[^keyd-manual]. The symlink is:

```bash
ln -s /usr/share/keyd/keyd.compose ~/.XCompose
```

The `us` layout with the `euro` variant already satisfies the layout requirement here. Two
warnings are worth carrying forward. GTK4 has crashed on the large `keyd.compose` file in the
past, and generated compose sequences are affected by modifiers in the ordinary way, which is
why a capital needs its own binding[^keyd-manual]. The first is a reason to test in a throwaway
window before relying on it. The second is already handled above.

A custom layout placed on the key itself would avoid the compose mechanism, but keyd's
right-hand values are key names or macros, not arbitrary symbols, so the compose route is what
keyd offers for characters outside the layout.

### Two things that go wrong quietly

keyd creates a virtual keyboard that libinput sees as an external device, which breaks
disable-while-typing on a trackpad. The fix is a libinput quirk:

```ini
[Serial Keyboards]
MatchUdevType=keyboard
MatchName=keyd*keyboard
AttrKeyboardIntegration=internal
```

A bad config can make the machine unusable. The panic sequence terminates keyd without a
reboot: press Backspace, Escape and Enter together[^keyd-manual]. Both of these are invisible
until they bite, so they belong in the adoption notes rather than a troubleshooting section.

### A custom XKB layout is the no-daemon route

An XKB symbols file adds a variant that carries the umlauts as real keysyms, so every app sees
them natively and no compose file is involved. The reliable path on Plasma is to install the
file under `/usr/share/X11/xkb/symbols/` and select the variant in System Settings; KWin does
not read `~/.xkb`, which is the usual reason a user-side layout appears to be ignored. The limit
is the modifier: the standard route uses AltGr for Level3, and turning Caps Lock into Level3
means either a custom modifier definition or losing Caps Lock. A minimal variant:

```xkb
partial alphanumeric_keys
xkb_symbols "umlauts" {
    include "us(basic)"
    key <AC01> { [ a, A, adiaeresis, Adiaeresis ] };
    key <AC02> { [ s, S, ssharp, ssharp ] };
    key <AC03> { [ d, D ] };
    // u on <AD07>, o on <AD09>
};
```

### The compose key on its own

Plasma exposes a compose key in System Settings under Input Devices, Keyboard, Advanced. It
works with no files and no daemon, but each umlaut costs three keystrokes (compose, then the
letter, then the accent), which is a different workflow rather than the same one. It is the
cheapest thing to try and the least likely to satisfy someone used to a held modifier.

## What the comparison settles

Two candidates actually reproduce the old behaviour. **keyd matches it exactly, including Caps
Lock as the modifier, at the price of a system daemon and the compose-file dependency. A custom
XKB layout produces native umlauts with no daemon but cannot keep Caps Lock as Level3 without
extra work.** Everything else either changes the workflow (compose), adds a heavier layer (IBus,
Fcitx5, kanata, kmonad) or is less predictable under a given compositor (Input Remapper).

The earlier investigation on this machine recommended keyd and stopped there. Adopting it means
testing the Unicode compose path first, since that is where the GTK4 crash and the US-layout
requirement live, and keeping the panic sequence at hand whilst the first config is loaded.

[^arch-keyd]: Arch Linux package page for `keyd`, version 2.6.0-5.
[^keyd-repo]: The keyd project, its README and release history.
[^keyd-manual]: The keyd manual page, sections on layers, Unicode support and actions.
