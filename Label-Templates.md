# Label Templates

Label templates define the layout and content of your cable labels using ZPL (Zebra Programming Language).

## Creating a Template

1. Navigate to **Plugins > ZPL Labels > Templates**
2. Click **Add**
3. Fill in the template details:
   - **Name**: Template name (e.g., "SBP-Small")
   - **Description**: Optional description
   - **Width (mm)**: Label width in millimeters
   - **Height (mm)**: Label height in millimeters
   - **DPI**: Printer resolution (203 or 300)
   - **Is Default**: Check to make this the default template
   - **ZPL Template**: The ZPL code with variables

## Available Variables

Use these variables in your ZPL template with curly braces `{variable_name}`:

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{cable_id}` | Cable label/identifier | `PATCH-SW-PP-01` |
| `{cable_url}` | Full URL to cable in NetBox | `https://netbox.local/dcim/cables/1/` |
| `{term_a_device}` | Device name for termination A | `switch-01` |
| `{term_a_interface}` | Interface for termination A | `GigabitEthernet1/0/1` |
| `{term_b_device}` | Device name for termination B | `patch-panel-01` |
| `{term_b_interface}` | Interface for termination B | `Port 1` |
| `{length}` | Cable length with unit | `3m` |
| `{color}` | Cable color | `blue` |
| `{type}` | Cable type | `CAT6A` |
| `{description}` | Cable description | `Uplink to core` |
| `{date}` | Current date (ISO format) | `2026-01-09` |

## Example Templates

### Simple Text Label (No QR Code)

A compact label showing cable ID and endpoint information:

```zpl
^XA
^FO20,10^ADN,25,12^FD{cable_id}^FS
^FO20,40^ADN,18,10^FDA: {term_a_device}^FS
^FO20,60^ADN,18,10^FD   {term_a_interface}^FS
^FO20,85^ADN,18,10^FDB: {term_b_device}^FS
^FO20,105^ADN,18,10^FD   {term_b_interface}^FS
^XZ
```

### Label with QR Code

Include a QR code linking to the cable in NetBox:

```zpl
^XA
^FO20,10^ADN,30,15^FD{cable_id}^FS
^FO20,50^BQN,2,4^FDLA,{cable_url}^FS
^FO150,50^ADN,18,10^FDFrom: {term_a_device}^FS
^FO150,75^ADN,18,10^FD  {term_a_interface}^FS
^FO150,100^ADN,18,10^FDTo: {term_b_device}^FS
^FO150,125^ADN,18,10^FD  {term_b_interface}^FS
^XZ
```

### Minimal Label

For very small labels:

```zpl
^XA
^FO10,10^ADN,20,10^FD{cable_id}^FS
^FO10,35^ADN,14,8^FD{term_a_device} -> {term_b_device}^FS
^XZ
```

### Full Information Label

Complete label with all cable details:

```zpl
^XA
^FO20,10^ADN,30,15^FD{cable_id}^FS
^FO20,50^BQN,2,3^FDLA,{cable_url}^FS
^FO130,50^ADN,16,8^FDType: {type}^FS
^FO130,70^ADN,16,8^FDLength: {length}^FS
^FO130,90^ADN,16,8^FDColor: {color}^FS
^FO20,160^ADN,18,10^FDA: {term_a_device}^FS
^FO20,180^ADN,14,8^FD   {term_a_interface}^FS
^FO20,200^ADN,18,10^FDB: {term_b_device}^FS
^FO20,220^ADN,14,8^FD   {term_b_interface}^FS
^FO20,250^ADN,12,6^FD{date}^FS
^XZ
```

## Label Dimensions

Common label sizes for self-laminating cable labels:

| Label Type | Print Area | Total Height | For Cable Diameter |
|------------|------------|--------------|-------------------|
| SBP100143WE | 12.7mm | 36.5mm | 4-7.6mm |
| SBP100225WE | 19.1mm | 57.2mm | 6-12mm |
| SBP100375WE | 25.4mm | 95.3mm | 8-22mm |

## ZPL Coordinate System

- Origin (0,0) is the top-left corner
- Units are in dots
- At 300 DPI: 1mm = 11.8 dots
- Conversion formula: `mm × 11.8 = dots` (at 300 DPI)

### DPI to Dots Conversion

| DPI | Dots per mm |
|-----|-------------|
| 152 | 6 |
| 203 | 8 |
| 300 | 12 |
| 600 | 24 |

## Tips

1. **Test with Preview** - Always preview your template before printing
2. **Start Simple** - Begin with a basic template and add elements gradually
3. **Mind the Margins** - Leave some margin from edges for better print quality
4. **Font Scaling** - Adjust font size (`^ADN,height,width`) based on label size
5. **QR Code Size** - Minimum magnification of 3-4 recommended for reliable scanning

## See Also

- [ZPL Reference](ZPL-Reference) - Complete ZPL command reference
- [Labelary Viewer](http://labelary.com/viewer.html) - Online ZPL testing tool
