# AdGuard Home on Fly.io

Easily deploy AdGuard Home as a remote backup DNS (DoH/DoT) server using Fly.io’s free tier.

## Quick Deploy

### Prerequisites

- [Fly.io account](https://fly.io/)
- [Fly CLI](https://fly.io/docs/hands-on/install-flyctl/) installed
- Docker installed (optional, for local build)

### Steps

1. **Clone this repo**
   ```sh
   git clone https://github.com/darthvader666uk/adguardhome-fly.git
   cd adguardhome-fly
   ```

2. **Launch your Fly.io app**
   ```sh
   flyctl launch
   ```
   - Choose your region (e.g. `lhr`, `ams`, etc)
   - App name: e.g. `adguardhome-fly`

3. **Deploy**
   ```sh
   flyctl deploy
   ```

4. **Initial Setup**
   - Visit `https://<your-app-name>.fly.dev:3000` for AdGuard Home setup wizard.
   - Configure DoH/DoT on port 443.

5. **Secure Your Instance**
   - Remove port 3000 from `fly.toml` after setup for security.
   - Redeploy: `flyctl deploy`

6. **Use as DNS**
   - For DoH: `https://<your-app-name>.fly.dev/dns-query`
   - For DoT: `adguardhome-fly.fly.dev` (port 443)

## Notes

- Fly.io free tier provides enough resources for a light DNS backup.
- Only encrypted DNS (DoH/DoT) is supported—classic DNS (port 53) is not available.
- **AdGuard Home will store its config in a Docker volume**—data persists as long as the app is not destroyed.
- For configuration sync, manually export/import `AdGuardHome.yaml`.

## Security

- Use strong admin passwords!
- Remove port 3000 after initial setup.

## References

- [AdGuard Home Docs](https://github.com/AdguardTeam/AdGuardHome/wiki)
- [Fly.io Docs](https://fly.io/docs/)

<a href="https://www.buymeacoffee.com/darthvader666uk" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" style="height: 51px !important;width: 217px !important;" ></a>
