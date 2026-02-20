<p align="center">
  <img src="https://img.icons8.com/color/96/warehouse.png" alt="logo" width="96"/>
</p>

<h1 align="center">📦 Automation Inventory</h1>

<p align="center">
  A Python script that processes Excel inventory data and generates supplier-level analytics.
</p>

---

## What It Does

- Counts **number of products per supplier**
- Calculates **total inventory value per supplier**
- Lists **products with inventory below 10**
- Writes a new Excel file with a computed **total value column**

## Tech Stack

- Python 3
- [openpyxl](https://openpyxl.readthedocs.io/) — Excel read/write

## Quick Start

```bash
pip install openpyxl
python main.py
```

The script reads `inventory.xlsx` and outputs `inventory_with_total_value.xlsx` with the calculated data.

## Project Structure

```
.
├── main.py                      # Main script
├── inventory.xlsx               # Source inventory data
├── inventory_solution.xlsx      # Reference solution
└── README.md
```

## License

Free to use for learning purposes.
