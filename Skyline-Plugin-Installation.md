Note: it is recommended you use [sys-ftpd-light](https://github.com/cathery/sys-ftpd-light) open on port 5000 (the default). 

#### Installing Skyline

To install Skyline, go to its [Github page](https://github.com/shadowninja108/Skyline) and either build from source or download a latest release.

To build from source run the following command:

```
make clean && make send IP=X.X.X.X
```

where `X.X.X.X` is your switch's IP. Requires `sys-ftpd-light`.

#### Installing Plugins

First, to setup `cargo-skyline` for installing plugins, you need to set your switch IP, this allows you to wirelessly install mods to test quicker. Your switch IP is shared computer-wide for convenience purposes and can also be provided via `--ip X.X.X.X` for any command that uses it. To set your switch's ip use the following command:

```
cargo skyline set-ip X.X.X.X
```

To install a Rust plugin from source, us the following command from within its folder:

```rust
cargo skyline install
```

This will build your plugin if it does no already exist and install it to your switch over FTP.

---

While debugging your plugins, you might find it additionally useful to install and listen for logs in the same command. For that, `cargo-skyline` provides the following:

```
cargo skyline run
```

---

If you want to listen for logs from plugins already installed, use
```
cargo skyline listen
```