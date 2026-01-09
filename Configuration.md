# Configuration

Plugin settings are configured in your NetBox `configuration.py` file.

## Plugin Settings

Add the following to `/opt/netbox/netbox/netbox/configuration.py`:

```python
PLUGINS_CONFIG = {
    'netbox_zpl_labels': {
        # Label preview backend options:
        # - 'labelary': Online API (http://labelary.com) - no setup required
        # - 'binarykits': Self-hosted Docker (yipingruan/binarykits-zpl)
        'preview_backend': 'binarykits',

        # URL for BinaryKits preview server (only used when preview_backend = 'binarykits')
        # Docker: docker run -d -p 4040:8080 --restart unless-stopped --name zpl-viewer yipingruan/binarykits-zpl
        'preview_url': 'http://localhost:4040',

        # Uncomment below and comment above to use Labelary online API instead:
        # 'preview_backend': 'labelary',
    }
}
```

## Settings Reference

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `preview_backend` | string | `'labelary'` | Preview rendering backend: `'labelary'` or `'binarykits'` |
| `preview_url` | string | `''` | URL for BinaryKits server (e.g., `'http://localhost:4040'`) |
| `default_dpi` | integer | `300` | Default printer DPI |
| `default_print_speed` | integer | `4` | Default print speed setting |
| `socket_timeout` | integer | `5` | Timeout in seconds for printer connections |

## Preview Backend Options

### Labelary (Online API)

[Labelary](http://labelary.com) provides a free online ZPL rendering service. No setup required.

**Pros:**
- No setup required
- Always up to date

**Cons:**
- Requires internet connection
- Depends on external service availability

```python
PLUGINS_CONFIG = {
    'netbox_zpl_labels': {
        'preview_backend': 'labelary',
    }
}
```

### BinaryKits.Zpl (Self-hosted Docker)

[BinaryKits.Zpl](https://github.com/BinaryKits/BinaryKits.Zpl) is an open-source ZPL renderer that can be self-hosted using Docker.

**Pros:**
- Works offline / air-gapped networks
- No external dependencies
- Full control over the service

**Cons:**
- Requires Docker setup

#### Docker Setup

```bash
docker run -d \
  -p 4040:8080 \
  --restart unless-stopped \
  --name zpl-viewer \
  yipingruan/binarykits-zpl
```

#### Configuration

```python
PLUGINS_CONFIG = {
    'netbox_zpl_labels': {
        'preview_backend': 'binarykits',
        'preview_url': 'http://localhost:4040',
    }
}
```

#### Verify Docker Container

Test the container is running:
```bash
curl -X POST http://localhost:4040/api/v1/viewer \
  -H "Content-Type: application/json" \
  -d '{"zplData":"^XA^FO50,50^ADN,36,20^FDTEST^FS^XZ","printDensityDpmm":12,"labelWidth":25.4,"labelHeight":38}'
```

## Apply Configuration Changes

After changing configuration, restart NetBox:

```bash
sudo systemctl restart netbox netbox-rq
```
