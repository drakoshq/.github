<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drakoshq/drakos/main/assets/logo/drakos-lockup-white.svg">
    <img alt="Drakos" src="https://raw.githubusercontent.com/drakoshq/drakos/main/assets/logo/drakos-lockup-black.svg" height="44">
  </picture>
</p>

<p align="center">Secrets and passwords for developers.<br>Agents add keys. Only you can read them.</p>

<p align="center">Windows · macOS · Linux</p>

Drakos is a local-first vault for API keys, tokens and passwords. AI coding agents can store new keys in it, but they can't read them back. Only you can.

- **Encrypted on your machine:** Argon2id, XChaCha20-Poly1305 and X25519, with the vault key held in your OS keychain.
- **Built for agents:** agents can add secrets to a project but never see their values.
- **Native desktop app:** Rust + Tauri.

**Status:** alpha, in active development. Nothing to install yet. Watch [drakoshq/drakos](https://github.com/drakoshq/drakos) for the first release.
