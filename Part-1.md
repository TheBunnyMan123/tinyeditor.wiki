# Part 1: Enabling Raw Mode
## Step 1: Set Up Your Program
If you're new to rust, you should start with something else. But to initialize your rust project, if you already made the directory, run `cargo init`. If you haven't yet made the project directory, run `cargo new [name]`.

When we're building a text editor, we generally want to read 1 character at a time. While this is possible, most shells will only send data as soon as enter is pressed. This is great for most programs, but if you are making a terminal-based text editor, you don't want this.

You will learn best by comparing your code to my code instead of just copying it letter by letter. I am starting my program with a `enable_raw_mode` function.
```rust
fn enable_raw_mode() {
    // TODO: Implement this
}

fn main() {
    enable_raw_mode();
}
```