# rune-xfce

Xfce for Rune: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

Widgets as GTK 3 draws them with its default theme, which is what an Xfce app gets unless a
distribution brings its own.

## An app

```rust
use rune_xfce::{App, Build, Button, El, label, window};

struct Hello(u32);

impl App for Hello {
    fn view(&self, b: &mut Build<'_, Self>) -> El {
        let count = label(b, format!("Pressed {} times", self.0));
        let button = Button::new("more", "More").on_press(|app: &mut Hello, _| app.0 += 1);
        let page = rune::col().px(18.0).py(18.0).gap(12.0).child(count).child(button.build(b));
        window(b, page)
    }
}

let mut hello = rune_xfce::testing::Tester::new(Hello(0), (400.0, 300.0));
hello.click("more");
assert!(hello.reads("Pressed 1 times"));
```

`cargo run --example xfce-gallery` shows the widgets.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | [rune-plasma](https://github.com/hanthor/rune-plasma) |
| COSMIC | [rune-libcosmic](https://github.com/hanthor/rune-libcosmic) |
| Niri | [rune-dux](https://github.com/hanthor/rune-dux) |
| Xfce | this one |
| Pantheon | [rune-pantheon](https://github.com/hanthor/rune-pantheon) |
| Shared by all | [rune-desktop](https://github.com/hanthor/rune-desktop) |

This was `crates/rune-xfce` in rune-adwaita, and its history came along.
