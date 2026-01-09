# Usage Guide

## Setting Up Printers

Before printing labels, you need to configure at least one printer.

### Add a Printer

1. Navigate to **Plugins > ZPL Labels > Printers**
2. Click **Add**
3. Fill in the printer details:
   - **Name**: A friendly name for the printer (e.g., "Lab Printer")
   - **Host**: IP address or hostname of the printer
   - **Port**: TCP port (default: 9100)
   - **DPI**: Printer resolution (203 or 300)
   - **Status**: Set to "Active" to enable printing

### Test Printer Connection

On the printer detail page, click **Test Connection** to verify network connectivity.

## Creating Label Templates

See [Label Templates](Label-Templates) for detailed information on creating custom templates.

## Printing Labels

### Single Cable Label

1. Navigate to a cable detail page in NetBox
2. Click the **Print Label** button in the top right
3. Select:
   - **Printer**: Choose the target printer
   - **Label Template**: Select your template
   - **Quantity**: Number of labels to print (1-100)
4. Preview the label on the right side
5. Click **Print**

### Bulk Printing

1. Navigate to **DCIM > Cables**
2. Select multiple cables using the checkboxes
3. Click **Print Labels** button
4. Select printer, template, and quantity per cable
5. Click **Print**

## Label Preview

The preview feature shows how your label will look before printing.

- Preview updates automatically when you select a template
- Click **Refresh Preview** to regenerate
- Click **Download ZPL** to download the raw ZPL code

## Print History

View all print jobs at **Plugins > ZPL Labels > Print Jobs**.

Each print job record shows:
- Cable that was printed
- Printer used
- Template used
- Quantity printed
- Success/failure status
- Timestamp
- User who printed

## Plugin Menu

Access the plugin through **Plugins > ZPL Labels**:

- **Printers** - Manage ZPL printers
- **Templates** - Manage label templates
- **Print Jobs** - View print history

## Cable Detail Page

On each cable detail page, you'll find:

- **Print Label** button in the header
- **Label Panel** on the right side showing:
  - Quick print options
  - Recent print jobs for this cable
