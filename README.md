# ARA 3154 · Depot balancing

![ARA 3154](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Move surplus between depots to cover shortages of the same item.

The original `agent.py`, `examples/`, `test_agent.py` and `.github/workflows/agent.yml` from the first version of this repository was **kept unchanged**; this complement adds the web interface, separated trilingual READMEs, changelog, license, banner and interface tests.

## Web interface

Open `index.html` in a browser (or the GitHub Pages site when published). Edit the rows, press **Calculate**, and read the decisions. Rows and language preference stay only in your browser (`localStorage`); no account and nothing is sent anywhere.

## Input fields

| JSON | Input fields | |
|---|---|---|
| `sku` | SKU | nonblank text |
| `depot` | Depot | nonblank text |
| `stock` | Stock | integer ≥ 0 |
| `target` | Target | integer ≥ 0 |

## Run

```sh
python agent.py --lang en examples/input.json
python agent.py --schema
python agent.py --lang en --jsonl < batches.jsonl
python -m unittest -v
node tests/run.mjs
```

## Bundled example decisions

[examples/input.json](examples/input.json) → [examples/expected.json](examples/expected.json)

```json
[
  {
    "sku": "X",
    "from": "A",
    "to": "B",
    "units": 3
  },
  {
    "sku": "X",
    "from": "A",
    "to": "C",
    "units": 2
  },
  {
    "sku": "X",
    "depot": "C",
    "unfilled": 1
  }
]
```

## GitHub Actions

In **Actions → Run agent → Run workflow**, choose the language and paste a JSON batch. Leave the field empty to run the example. Download the `decisions` artifact for the output.

## Honest limits

This is a small deterministic calculator, not a warehouse/inventory system: it does not connect to any ERP, carrier or marketplace, does not validate against real stock, and its decisions are only as good as the rows you type. Money values are integer cents where the field says so.
