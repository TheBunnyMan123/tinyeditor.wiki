# Part 1: Entering Raw Mode
## Step 1: Setting Up
If you're new to rust, you should start with something else. But to initialize your rust project, if you already made the directory, run `cargo init`. If you haven't yet made the project directory, run `cargo new [name]`.

When we're building a text editor, we generally want to read 1 character at a time. While this is possible, most shells will only send data as soon as enter is pressed. This is great for most programs, but if you are making a terminal-based text editor, you don't want this.

The goal for this is to use as little dependencies as possible, with as little code as possible, so I will be writing everything from scratch. I will, however, be depending on the `libc` crate, which binds to the system's standard C library.

Sadly, I am not going to go out of my way to support windows, because it requires a completely different way to enable raw mode, and probably other things too. If you are on windows and want to follow this, [set up and use a WSL environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment).

Here's my current `Cargo.toml`:
```toml
[package]
name = "tinyeditor"
version = "0.1.0"
edition = "2024"

[dependencies]
libc = "0.2.174"
```

## Step 2: Enabling raw mode
I am starting with a basic `enable_raw_mode()` that, for now, just returns the original `termios` variable, which I later pass into a `disable_raw_mode()` function to disable it at the end.
```rust
use libc::termios as Termios;

fn enable_raw_mode() -> Termios {
    let mut termios: Termios = unsafe { std::mem::zeroed::<Termios>() }
    unsafe { libc::tcgetattr(libc::STDIN_FILENO, &mut termios); }
    let original_termios: Termios = termios.clone();

    return original_termios;
}

fn disable_raw_mode(original_termios: Termios) {
    unsafe { libc::tcsetattr(libc::STDIN_FILENO, libc::TCSAFLUSH, &original_termios); }
}

fn main() {
    let original_termios = enable_raw_mode();
    
    disable_raw_mode(original_termios);
}
```