# Installation

## Prerequisites

- NetBox 4.5 or higher
- Python 3.10+
- Network access to your Zebra printer(s) on TCP port 9100

## Install from GitHub

### Production (stable)

```bash
cd /opt/netbox
source venv/bin/activate
pip install git+https://github.com/ctrl-alt-automate/netbox-zpl-labels.git
```

### Development (latest)

```bash
cd /opt/netbox
source venv/bin/activate
pip install git+https://github.com/ctrl-alt-automate/netbox-zpl-labels.git@dev
```

> **Note:** On systems where the venv is owned by root, prefix pip commands with `sudo`:
> ```bash
> sudo /opt/netbox/venv/bin/pip install git+https://github.com/ctrl-alt-automate/netbox-zpl-labels.git
> ```

## Enable the Plugin

Add the plugin to your NetBox configuration:

**`/opt/netbox/netbox/netbox/configuration.py`**

```python
PLUGINS = [
    'netbox_zpl_labels',
]
```

## Run Database Migrations

```bash
cd /opt/netbox/netbox
python manage.py migrate
```

## Restart NetBox

```bash
sudo systemctl restart netbox netbox-rq
```

## Verify Installation

1. Log into NetBox
2. Navigate to **Plugins > ZPL Labels** in the menu
3. You should see the plugin's menu items (Printers, Templates, Print Jobs)

## Upgrading

To upgrade to a newer version:

```bash
cd /opt/netbox
source venv/bin/activate

# Uninstall old version first (recommended to avoid caching issues)
pip uninstall netbox-zpl-labels -y

# Install new version
pip install --no-cache-dir git+https://github.com/ctrl-alt-automate/netbox-zpl-labels.git

# Run migrations (if any)
cd netbox
python manage.py migrate

# Restart NetBox
sudo systemctl restart netbox netbox-rq
```

## Uninstalling

```bash
cd /opt/netbox
source venv/bin/activate
pip uninstall netbox-zpl-labels -y
```

Then remove `'netbox_zpl_labels'` from `PLUGINS` in your configuration and restart NetBox.
