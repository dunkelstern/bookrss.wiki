You'll need rust nightly.

1. Install rustup:
```bash
curl https://sh.rustup.rs -sSf > rustup.sh
sh rustup.sh
```
2. Switch to rust nightly:
```bash
rustup install nightly
rustup default nightly
```
3. Install `diesel_cli` (You need sqlite development headers installed)
```bash
cargo install diesel_cli --no-default-features --features "sqlite"
```
4. Migrate the DB
```bash
diesel migration --database-url ./data/db.sqlite run
```
5. Build
```bash
cargo build
```