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

## Step 2: Disabling Raw Mode
I am starting with a basic `enable_raw_mode()` that, for now, just returns the original `termios` variable, which I later pass into a `disable_raw_mode()` function to disable it at the end.
```rust
use libc::termios as Termios;

fn enable_raw_mode() -> Termios {
    let mut termios: Termios = unsafe { std::mem::zeroed::<Termios>() };
    unsafe { libc::tcgetattr(libc::STDIN_FILENO, &mut termios); };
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

## Step 3: Disabling Canonical Mode
Next in the `enable_raw_mode()` function, I will disable the `ICANON` and `ECHO` flags, which will allow us to read from STDIN byte by byte, also without having what the user presses echoed back out to them.

Let's check out what we are receiving from STDIN now! `libc::iscntrl()` tells us whether a character is an ASCII control character. If it is, we skip printing the character and instead just print it's decimal value. For now, I have the `q` key set to quit.

```rust
use std::io::Read;
use libc::termios as Termios;

fn enable_raw_mode() -> Termios {
    let mut termios: Termios = unsafe { std::mem::zeroed::<Termios>() };
    unsafe { libc::tcgetattr(libc::STDIN_FILENO, &mut termios); };
    let original_termios: Termios = termios.clone();

    termios.c_lflag &= !(libc::ECHO | libc::ICANON);

    unsafe { libc::tcsetattr(libc::STDIN_FILENO, libc::TCSAFLUSH, &termios); };

    return original_termios;
}

fn main() {
    let original_termios = enable_raw_mode();

    let mut stdin = std::io::stdin();
    loop {
        let mut byte: [u8; 1] = [0];
        stdin.read_exact(&mut byte).unwrap();

        if byte[0] == 113 {
            break;
        } else if unsafe {libc::iscntrl(byte[0] as i32) != 0} {
            println!("{}", byte[0]);
        } else {
            println!("{} ({})", byte[0], char::from_u32(byte[0] as u32).unwrap());
        }
    }
    
    disable_raw_mode(original_termios);
}
```
## Step 4: Reading a UTF-8 Character
Some of you may have realized that we're assuming an ASCII byte (0-127) in char::from_u32(). This isn't the best solution, as you may have realized, so next we're going to read for a single UTF-8 character instead of a single byte.
```rust
fn read_utf8(stdin: &mut Stdin) -> char {
    let mut buf: [u8; 4] = [0, 0, 0, 0];
    stdin.read_exact(&mut buf[0..1]).expect("Failed to read from STDIN");

    let num_bytes = if buf[0] < 0x80 {
        1
    } else if buf[0] == 0xC0 {
        2
    } else if buf[0] == 0xE0 {
        3
    } else {
        4
    };

    if num_bytes > 1 {
        stdin.read_exact(&mut buf[1..num_bytes]).expect("Failed to read from STDIN");
    }

    let string = std::str::from_utf8(&buf[0..num_bytes]).expect("Invalid UTF-8 Sequence Read");

    string.chars().next().expect("Invalid UTF-8 Sequence Read")
}

fn main() {
    let original_termios = enable_raw_mode();

    let mut stdin = std::io::stdin();
    loop {
        let char: char = read_utf8(&mut stdin);

        if char.to_string() == "q".to_string() {
            break;
        } else if unsafe {libc::iscntrl(char as i32) != 0} {
            println!("{}", char as u32);
        } else {
            println!("{} ({})", char as u32, char);
        }
    }
    
    disable_raw_mode(original_termios);
}
```
If you want to read up on why I coded the `read_utf8()` function as I did, check out [the UTF-8 standard](https://datatracker.ietf.org/doc/html/rfc3629)
## Step 5: Turn Off More Flags
Here's a list of the flags I'm setting:
* `ISIG` (ctrl+c / z)
* `IXON` (ctrl+s / q)
* `IEXTEN` (ctrl+v)
* `ICRNL` (ctrl+m - `\r` --> `\n`)
* `OPOST` (`\n` --> `\r\n`)
* `BRKINT`, `INPCK`, `ISTRIP`, `CS8` (part of the raw mode tradition. these usually won't have a noticeable effect)
```rust
fn enable_raw_mode() -> Termios {
    let mut termios: Termios = unsafe { std::mem::zeroed::<Termios>() };
    unsafe { libc::tcgetattr(libc::STDIN_FILENO, &mut termios); };
    let original_termios: Termios = termios.clone();

    termios.c_iflag &= !(libc::BRKINT | libc::ICRNL | libc::INPCK | libc::ISTRIP | libc::IXON);
    termios.c_oflag &= !(libc::OPOST);
    termios.c_cflag |= libc::CS8;
    termios.c_lflag &= !(libc::ECHO | libc::ICANON | libc::IEXTEN | libc::ISIG);

    unsafe { libc::tcsetattr(libc::STDIN_FILENO, libc::TCSAFLUSH, &termios); };

    return original_termios;
}
```
And with that, we have enabled raw mode!
## Step 6: Clean Up
For this next step, I used rust's `Drop` trait to have raw mode automatically disable itself, even on panic.

Here is my final code for this part:
```rust
use std::io::{Read, Stdin};

use libc::termios as Termios;

struct RawModeGuard {termios: Termios}
impl Drop for RawModeGuard {
    fn drop(&mut self) {
        unsafe { libc::tcsetattr(libc::STDIN_FILENO, libc::TCSAFLUSH, &self.termios); };
    }
}

fn enable_raw_mode() -> RawModeGuard {
    let mut termios: Termios = unsafe { std::mem::zeroed::<Termios>() };
    unsafe { libc::tcgetattr(libc::STDIN_FILENO, &mut termios); };
    let original_termios: Termios = termios.clone();

    termios.c_iflag &= !(libc::BRKINT | libc::ICRNL | libc::INPCK | libc::ISTRIP | libc::IXON);
    termios.c_oflag &= !(libc::OPOST);
    termios.c_cflag |= libc::CS8;
    termios.c_lflag &= !(libc::ECHO | libc::ICANON | libc::IEXTEN | libc::ISIG);

    unsafe { libc::tcsetattr(libc::STDIN_FILENO, libc::TCSAFLUSH, &termios); };
    RawModeGuard { termios: original_termios }
}

fn read_utf8(stdin: &mut Stdin) -> char {
    let mut buf: [u8; 4] = [0, 0, 0, 0];
    stdin.read_exact(&mut buf[0..1]).expect("Failed to read from STDIN");

    let num_bytes = if buf[0] < 0x80 {
        1
    } else if buf[0] == 0xC0 {
        2
    } else if buf[0] == 0xE0 {
        3
    } else {
        4
    };

    if num_bytes > 1 {
        stdin.read_exact(&mut buf[1..num_bytes]).expect("Failed to read from STDIN");
    }

    let str = std::str::from_utf8(&buf[0..num_bytes]).expect("Invalid UTF-8 Sequence Read");
    str.chars().next().expect("Invalid UTF-8 Sequence Found")
}

fn main() {
    let _guard = enable_raw_mode();
    
    let mut stdin = std::io::stdin();
    loop {
        let char = read_utf8(&mut stdin);
    }
}
```