## Changing the ASCII logo
This is the part of the code where you can change the logo:
```rust
fn get_logo() -> Vec<&'static str> {
    vec![
        "           |     |",
        "            \\   /",
        "             \\_/",
        "        __   /^\\   __",
        "       '  `. \\_/ ,'  `",
        "            \\/ \\/",
        "       _,--./| |\\.--._",
        "    _,'   _.-\\_/-._  `._",
        "         |   / \\   |",
        "         |  /   \\  |",
        "        /   |   |   \\",
        "      -'    \\___/    `-",
    ]
}
```

You can also change the colors of the logo and text here:
```rust
fn get_color_code() -> &'static str {
    "\x1b[36m" // cyan
}

fn main() {
    let info = SystemInfo::new();
    let logo = get_logo();
    let color = get_color_code();
    let reset = "\x1b[0m";
```
