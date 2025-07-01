# Part 1: Enabling Raw Mode
## Step 1: Set Up Your Program
If you're new to rust, you should start with something else. But to initialize your rust project, if you already made the directory, run `cargo init`. If you haven't yet made the project directory, run `cargo new [name]`.

When we're building a text editor, we generally want to read 1 character at a time. While this is possible, most shells will only send data as soon as enter is pressed. This is great for most programs, but if you are making a terminal-based text editor, you don't want this.

The goal for this is to use as little dependencies as possible, with as little code as possible, so almost everything will be written straight up. The one crate I will be using is the `crossterm` crate because it makes terminal control much easier. Going into raw mode requires intricate knowledge of the terminal which is out of the scope for this project, and a benefit of using a crate like `crossterm` is that I can also avoid directly using escape sequences. I will also be disabling all default features and only enabling what I need. While technically I don't *need* windows support, I will be including the `windows` feature of `crossterm`.

Here's my current `Cargo.toml`:
```toml
[package]
name = "tinyeditor"
version = "0.1.0"
edition = "2024"

[dependencies]
crossterm = { version = "0.29.0", default-features = false, features = [ "windows", "events" ] }
```