# The runner builds the load tests in release mode while the build still has
# network access, then runs them with no network (testing ADR 0006).
FROM rust:1.100-slim-trixie@sha256:391b75c3f92c9be38199a8c5b93a4e05394f1b33e288aac99f327706f918a578
WORKDIR /src
COPY . .
RUN cargo test -p rust-milter-load --release --locked --no-run
ENV CARGO_NET_OFFLINE=true
CMD ["cargo", "test", "-p", "rust-milter-load", "--release", "--locked", "--", "--ignored", "--test-threads=1", "--nocapture"]
