# Shopify Size Chart Checker

A small browser tool for cleaning and validating supplier size charts for pet clothing before pasting them into Shopify. Open `index.html` in a browser. The tool works offline and processes the data on your device.

1. Copy the supplier measurements in centimetres. Use four columns in this order: size, chest, back and neck. Paste tab-separated, semicolon-separated or pipe-separated rows.
2. Select **Check and format**. The tool flags duplicate sizes, missing dimensions and invalid measurements by line. It previews the table and formats the accepted rows.
3. Copy the result into the multi-line product metafield your Shopify theme reads. For a theme configured with `custom.tableau_des_tailles`, paste it into that field.

```text
Sample A | 44–49 | 31 | 28
Sample B | 50–56 | 35 | 33
```

The sample values are synthetic. Confirm the units and whether supplier measurements describe the garment or the animal before publishing a chart. The theme needs its own size chart renderer.

This is an early independent project. Feedback from merchants and theme developers is welcome. Planned improvements include inch conversion and a reusable Liquid example.

MIT licensed.
