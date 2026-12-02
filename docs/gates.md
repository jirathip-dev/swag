# Gates

The gates run through gatekeeper, at the version pinned in `.gatekeeper/config.toml`; its packs own their own gates.
swag's own gate is `.gatekeeper/gates/test.toml`: every scheme parses as a blocks scheme and passes its gate, every
pack passes its pack check. The rules are in `.drover/rules.md`. `just check` runs every gate, the same command as CI.
