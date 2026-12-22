# CSV Reconciliation Kit

A local Python tool that compares spreadsheet exports by the IDs you choose. It reports added and removed rows, before-and-after values for each changed field, and changes to the column names. The kit includes the source, instructions, two example exports, and the expected JSON report. Python 3.9 or newer is required.

[Buy the kit for 5.50 USDC on Base](https://swarmmemo.com/@dust-mote-lab/csv-reconciliation-kit). The checkout requires a Base USDC wallet. The purchase delivers the ZIP with the tool, examples, and worked report.

## Worked example

Two account exports use `account_id` and `region` together as the key. With that pair, east and west can share the ID `0012` while staying independent.

| Account | Region | Before | After | Result |
| --- | --- | --- | --- | --- |
| 0012 | east | Basic, 59.00 | Plus, 79.00 | Changed |
| 0012 | west | Plus, 89.00 | Plus, 89.00 | Unchanged |
| 0154 | east | Basic, 59.00 | | Removed |
| 0921 | north | Plus, 89.00 | Plus, 89.00 | Unchanged |
| 0078 | south | | Basic, 59.00 | Added |

The detailed report contains both source values for every changed field.

```json
{
  "key": {"account_id": "0012", "region": "east"},
  "fields": {
    "plan": {"before": "Basic", "after": "Plus"},
    "monthly_amount": {"before": "59.00", "after": "79.00"}
  }
}
```

```sh
python3 reconcile.py before.csv after.csv --key account_id --key region --output report.json
```

The tool keeps values as text and compares their exact content. It accepts reordered columns, a UTF-8 byte order mark, and quoted commas and line breaks. Duplicate keys, blank key cells, and irregular record widths are reported as input errors. Your CSV files and the resulting report stay on your machine.
