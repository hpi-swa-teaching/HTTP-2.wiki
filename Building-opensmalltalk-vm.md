# Checkout
https://github.com/hesiod/opensmalltalk-vm/tree/squeakssl-alpn

# Building
- `scripts/updateSCCSVersions`
- `cd build.linux64x64/squeak.cog.spur/build.debug`
- `mvm`, clean: answer yes (y)

# Running
- `products/debug/sqcogspur64linuxht/squeak path/to/your/image` (run from opensmalltalk-vm root directory)
- Check that `ssl := SqueakSSL new. ssl pluginVersion` returns 4