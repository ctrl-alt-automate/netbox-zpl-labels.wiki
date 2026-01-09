# NetBox ZPL Labels Plugin

A NetBox plugin for generating and printing ZPL labels for cables documented in NetBox. Designed for Zebra thermal transfer printers (ZD421/ZD621 series) with self-laminating cable labels.

## Features

- **Print cable labels** directly from NetBox cable detail pages
- **Bulk printing** - print labels for multiple cables at once
- **Label preview** - see what your label looks like before printing
- **Customizable templates** - create your own ZPL label templates
- **QR codes** - include QR codes linking back to NetBox
- **Printer management** - manage multiple Zebra printers
- **Print history** - track all print jobs

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Usage Guide](Usage)
- [Label Templates](Label-Templates)
- [ZPL Reference](ZPL-Reference)

## Requirements

- NetBox 4.5 or higher
- Python 3.10+
- Zebra thermal printer with network connectivity (TCP port 9100)

## Supported Hardware

### Printers
- Zebra ZD421 (203/300 DPI)
- Zebra ZD621 (203/300 DPI)
- Other ZPL-compatible printers

### Label Media
- TE Connectivity Raychem SBP self-laminating labels
- Other ZPL-compatible label stock

## Support

- [GitHub Issues](https://github.com/ctrl-alt-automate/netbox-zpl-labels/issues)
- [GitHub Repository](https://github.com/ctrl-alt-automate/netbox-zpl-labels)
