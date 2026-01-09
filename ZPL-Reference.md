# ZPL Reference

A quick reference for ZPL II (Zebra Programming Language) commands commonly used for cable labels.

## Essential Commands

| Command | Description | Example |
|---------|-------------|---------|
| `^XA` | Start label format | `^XA` |
| `^XZ` | End label format | `^XZ` |
| `^FO` | Field origin (x,y position) | `^FO20,10` |
| `^FD` | Field data (text content) | `^FDHello World^FS` |
| `^FS` | Field separator (end field) | `^FS` |

## Basic Label Structure

Every ZPL label follows this structure:

```zpl
^XA                    ; Start format
^FO20,10               ; Position at x=20, y=10
^ADN,36,20             ; Select font
^FDYour Text Here^FS   ; Print text
^XZ                    ; End format
```

## Font Commands

### `^AD` - Default Font Selection

```zpl
^ADN,height,width
```

- `N` = Normal orientation
- `R` = Rotated 90°
- `I` = Inverted 180°
- `B` = Bottom-up 270°

Common sizes:
- Small: `^ADN,18,10`
- Medium: `^ADN,25,12`
- Large: `^ADN,36,20`

### `^A0` - Scalable Font

```zpl
^A0N,height,width
```

Allows more precise sizing.

## QR Code

### `^BQ` - QR Code

```zpl
^FO50,50^BQN,2,4^FDLA,https://netbox.local/dcim/cables/1/^FS
```

Parameters: `^BQo,m,s`
- `o` = Orientation (N, R, I, B)
- `m` = Model (1 or 2, use 2 for modern)
- `s` = Magnification (1-10)

The data must be prefixed with error correction level:
- `LA,` = Low (~7% recovery)
- `MA,` = Medium (~15% recovery)
- `QA,` = Quartile (~25% recovery)
- `HA,` = High (~30% recovery)

## Barcode Commands

### `^BC` - Code 128 Barcode

```zpl
^FO50,50^BCN,100,Y,N,N^FD12345^FS
```

### `^BY` - Barcode Defaults

```zpl
^BY2,3,100    ; module width, ratio, height
```

## Graphics

### `^GB` - Graphic Box (Lines/Rectangles)

```zpl
^FO20,20^GB200,100,3^FS   ; Box: width=200, height=100, border=3
^FO20,50^GB200,3,3^FS     ; Horizontal line
^FO20,20^GB3,100,3^FS     ; Vertical line
```

### `^GF` - Graphic Field (Images)

For embedding bitmap images (advanced).

## Label Settings

### `^PQ` - Print Quantity

```zpl
^PQ5        ; Print 5 copies
^PQ10,2,1   ; Print 10 total, pause every 2, replicates of 1
```

### `^LH` - Label Home (Origin Offset)

```zpl
^LH20,10    ; Shift all coordinates by x=20, y=10
```

### `^LL` - Label Length

```zpl
^LL400      ; Label length in dots
```

### `^PW` - Print Width

```zpl
^PW400      ; Print width in dots
```

### `^PR` - Print Rate (Speed)

```zpl
^PR4,4      ; Print speed, slew speed
```

## Text Formatting

### `^FB` - Field Block (Word Wrap)

```zpl
^FO20,20^FB200,3,0,L,0^FDThis is a long text that will wrap to multiple lines^FS
```

Parameters: `^FBwidth,max_lines,line_spacing,justify,indent`

Justify options:
- `L` = Left
- `C` = Center
- `R` = Right
- `J` = Justified

### `^FT` - Field Typeset

Alternative to `^FO` with baseline positioning.

## Rotation

### `^FW` - Field Orientation (Default)

```zpl
^FWR    ; Rotate all following fields 90°
```

Options: N (normal), R (90°), I (180°), B (270°)

## Coordinate System

```
(0,0) ─────────────────────► X
  │
  │
  │
  │
  ▼
  Y
```

- Origin is top-left corner
- X increases to the right
- Y increases downward
- Units are dots (pixels)

### DPI Conversion

| DPI | Dots/mm | 1mm = | 10mm = |
|-----|---------|-------|--------|
| 152 | 6 | 6 dots | 60 dots |
| 203 | 8 | 8 dots | 80 dots |
| 300 | 12 | 12 dots | 118 dots |
| 600 | 24 | 24 dots | 236 dots |

**Formula:** `dots = mm × (DPI / 25.4)`

## Complete Example

```zpl
^XA

; Label settings
^PW300                          ; Print width 300 dots
^LL450                          ; Label length 450 dots

; Cable ID (large, bold)
^FO20,10
^ADN,30,15
^FDPATCH-SW-PP-01^FS

; QR Code with NetBox URL
^FO20,50
^BQN,2,4
^FDLA,https://netbox.local/dcim/cables/1/^FS

; Endpoint information
^FO150,50
^ADN,18,10
^FDFrom: switch-01^FS

^FO150,75
^ADN,14,8
^FD  GigabitEthernet1/0/1^FS

^FO150,100
^ADN,18,10
^FDTo: patch-panel-01^FS

^FO150,125
^ADN,14,8
^FD  Port 1^FS

; Print 2 copies
^PQ2

^XZ
```

## Testing ZPL

### Online Tools

- [Labelary Viewer](http://labelary.com/viewer.html) - Free online ZPL renderer
- [Labelary API](http://api.labelary.com) - REST API for ZPL rendering

### Command Line Test

Send ZPL directly to printer:
```bash
echo "^XA^FO20,20^ADN,36,20^FDTEST^FS^XZ" | nc -w 1 PRINTER_IP 9100
```

Test with Labelary API:
```bash
curl -X POST "http://api.labelary.com/v1/printers/12dpmm/labels/2x3/0/" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "^XA^FO20,20^ADN,25,12^FDTEST^FS^XZ" \
  --output preview.png
```

## Resources

- [Zebra ZPL II Programming Guide](https://www.zebra.com/content/dam/zebra/manuals/printers/common/programming/zpl-zbi2-pm-en.pdf)
- [Labelary ZPL Documentation](http://labelary.com/docs.html)
