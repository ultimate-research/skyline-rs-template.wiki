Random numbers in Rust are gotten using the [`rand` crate](http://docs.rs/rand). However, this involves some OS-specific functionality which doesn't currently support the switch officially. In order to add support for the switch, we need to add the following section to our `Cargo.toml`: 

```toml
[patch.crates-io]
getrandom = { git = "https://github.com/Raytwo/getrandom" }
```

Then, to actually use it, we add the `rand` crate to our dependencies:

```toml
[dependencies]
rand = "0.7.3"
```

Now, we use rand as we would in any other program:

```rust
let mut rng = rand::thread_rng();
let y: f64 = rng.gen(); // generates a float between 0 and 1
let z: u8 = rng.gen(); // generates a random 8 bit integer
```

For more information on using `rand`, see the [rust cookbook page](https://rust-lang-nursery.github.io/rust-cookbook/algorithms/randomness.html) or the [documentation](https://docs.rs/rand/) for it.