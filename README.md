# augment research foundry

Building secure, privacy-preserving infrastructure — tools that give people control over their own data.

## Projects

### [TGCryptFS](https://github.com/arf-io/tgcryptfs)

An encrypted filesystem that stores your files in your own Telegram account. Files are encrypted locally before anything touches a network. Telegram receives only random binary blobs — no filenames, no sizes, no structure. Mount it and it looks like a normal folder.

It solves a specific problem: you need cloud storage that is genuinely private, not "private by policy" but private by design — where the service provider cannot read your files even if compelled to. TGCryptFS achieves this by using Telegram purely as a dumb block store. The encryption happens on your machine, under keys that only you hold.

Features include a dead man's switch that can automatically destroy volume keys if you fail to check in, multi-factor key protection (TOTP, Touch ID, hardware binding), volume sharing via post-quantum key exchange, and a REST API for programmatic access.

[→ Read more](https://github.com/arf-io/tgcryptfs)

---

*research is messier than it looks. we build tools to make the infrastructure invisible.*
