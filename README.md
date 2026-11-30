# Verdant Server

**English** · [Italiano](README.it.md)

A private server to sync Verdant between macOS and iOS over the local network or the FRITZ!Box WireGuard VPN.

The project is separate from the Apple app and ships as a Home Assistant app (add-on). It uses SQLite for data, the filesystem for photos, and keeps everything in the persistent `/data` volume managed by Home Assistant.

Photo sync covers each plant's main image, every growth-diary image, every health-check photo session and the fertilizer images. The database and the `/data/photos` folder are therefore backed up together whenever a Home Assistant backup includes Verdant Server.

## Structure

```text
VerdantServer/
├── verdant_server/
│   ├── config.yaml
│   ├── Dockerfile
│   ├── run.sh
│   ├── app/
│   └── tests/
├── README.md
├── README.it.md
└── LICENSE
```

## Initial API

- `GET /health`: server status, no authentication.
- `GET /v1/sync?since=0`: changes after a given sequence.
- `GET /v1/entities/{collection}`: list of non-deleted items.
- `PUT /v1/entities/{collection}/{id}`: create or update.
- `DELETE /v1/entities/{collection}/{id}`: soft delete.
- `PUT /v1/photos/{id}`: upload a photo.
- `GET /v1/photos/{id}`: download a photo.
- `GET /v1/sensors`: only the authorized Home Assistant sensors.
- `GET/PUT /v1/sensor-mappings`: mappings shared across locations and plants.

All `/v1` routes require `Authorization: Bearer <token>`.
The Home Assistant token stays inside the add-on and is never sent to Verdant clients.

The initial collections are `plants`, `fertilizers`, `care-events` and `growth-entries`. The `payload` field keeps the app's Codable model and lets the schema evolve without immediate destructive migrations.

## Local installation on Home Assistant OS

1. Install and configure the official **Samba share** or **Terminal & SSH** app.
2. Copy the `verdant_server` folder into `/addons/verdant_server` on the Home Assistant server.
3. Open **Settings → Apps → App store** and choose **Check for updates** from the menu.
4. Install **Verdant Server**.
5. Enter a long, random token in the configuration.
6. Add only the sensors meant for Verdant to `exposed_entities`:

   ```yaml
   exposed_entities:
     - sensor.balcone_temperature
     - sensor.balcone_humidity
     - sensor.gerbera_soil_moisture
   ```

   Only the `temperature`, `humidity`, `illuminance`, `moisture` and
   `conductivity` classes are accepted; all other entities are discarded.
7. Start the app and enable **Start on boot** and **Watchdog**.

The server listens on TCP port `8099`. Do not forward this port on your router: from outside the house it must be reached through WireGuard only.

## Local development

```bash
cd verdant_server
python3 -m unittest discover -s tests -v
```

To run the API outside Home Assistant you need the dependencies listed in `app/requirements.txt` and the `VERDANT_TOKEN`, `VERDANT_DATA_DIR` and `VERDANT_PORT` variables.

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Maurizio Antonio Sicoli.
