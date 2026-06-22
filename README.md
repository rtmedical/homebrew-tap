# RT Medical VPN — Homebrew tap

Cliente **RT Medical VPN** (NetBird rebrandado, pré-configurado para `vpn.rtmedical.com.br`).

## Instalar (macOS)
```
brew tap rtmedical/tap
brew install rtmedical-vpn
```

Depois conecte com:
```
rtmedical-vpn up        # abre login no Keycloak (sso.rtmedical.com.br)
rtmedical-vpn status
rtmedical-vpn down
```

> O download dos binários é servido pelo registry interno `pkg.rtmedical.ai` — é necessário estar na rede da RT Medical.
> A formula é atualizada automaticamente a cada release pelo CI (`release-macos.yml`).
