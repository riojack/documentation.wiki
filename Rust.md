### Print out address of something
Reference: https://stackoverflow.com/a/27852760/425533
```rust
fn main() {
    let x = 33;
    println!("{:p}", &x); // Note the {:p} placeholder.
}
```