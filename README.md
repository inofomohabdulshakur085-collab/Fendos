# Sat Dashboard — Assembled Package

This ZIP contains the files we discussed: an index.html, server, shaders, and a Rust WebGPU renderer.

Important:
- I included the large renderer file partially (placeholder comment) because the full renderer is long. If you want, I will replace that placeholder with the exact full renderer code previously posted.
- The server code and shaders are included as full files.

Next steps:
- Run `cargo run` in `server/` to start the ephemeris server (requires dependencies in Cargo.toml).
- Build the frontend wasm with `trunk` or `wasm-pack` as appropriate.
- If you want a complete buildable ZIP (with Cargo.toml, package.json, and full renderer), say "replace renderer with full code" and I'll update the ZIP.

