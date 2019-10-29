### Print out address of something
```rust
fn main() {
    let x = 33;
    println!("{:p}", &x); // Note the {:p} placeholder.
}
```