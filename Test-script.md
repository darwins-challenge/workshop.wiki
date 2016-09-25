In order to validate the correctness of the `workshop.tar.gz` the following test script should be followed.

1. Download [`workshop.tar.gz`](https://s3.amazonaws.com/darwins-challenge/workshop.tar.gz)
2. Extract it with the following command

```shell
tar xvfz workshop.tar.gz
```
3. Open `moonlander-game/index.html` in a browser. Proceed to land safely on the moon
* without an initial rotation
* with an initial rotation

4. Enter the `moonlander-ast-rust` directory and build the `evolve` example

```shell
cargo build --release --example evolve
```

5. Move over to `moonlander-visualisation` and run it

```shell
cargo run --release ../moonlander-ast-rust/target/release/examples/
```

6. Open `localhost:8080` in the browser and start a run of evolutions. Check that programs perform correctly.

7. Move over to `nadezhda` and run

```shell
cargo run 5 100
```

It should find a source of food, with a program with a net result of 5 steps forward.

7. Check that `flymetothemoon.pdf` is presented among the extracted files.