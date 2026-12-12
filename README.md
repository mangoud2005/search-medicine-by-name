# Search Medicine by Name

A small desktop tool for pharmacy stock: load the ministry's Excel workbook, type a medicine name, and see how much of it each branch has, what it is worth, and the price.

Written for the Egyptian Health Insurance Organization's monthly stock sheets, which arrive as one Excel file with a separate sheet per governorate or zone.

## How it works

1. Click **open file** and pick the `.xlsx` workbook.
2. The app reads 24 named sheets and concatenates them into one table, then sorts it by medicine name.
3. Type a medicine name in the search box and click **search**. For every branch that stocks it you get the total quantity, the total value, the unit price and the month.

The sheet names are matched exactly, so the workbook has to use the same ones, in Arabic: القاهرة، شمال غرب الدلتا، شمال شرق، الجيزة، وسط الصعيد، جنوب الصعيد، كفر الشيخ، بنى سويف، القليوبية، البحيرة، الغربية، دمياط، المنيا، سوهاج، الشرقية، الفيوم، المنوفية، اسوان، مدينة نصر، 6اكتوبر، اورام م.نصر، الوادي الجديد، شمال سينا، البحر الاحمر.

The columns it relies on are `الدواء` (medicine), `الفرع` (branch), `الكمية` (quantity), `القيمة` (value), `السعر` (price) and `الشهر` (month).

## Run it

```bash
pip install pandas openpyxl
python main.py
```

Then use **open file** to load a workbook. `openpyxl` is needed for pandas to read `.xlsx` files.

## Stack

- Python 3
- pandas for reading and aggregating the workbook
- Tkinter for the window

## Notes

- The workbook is not part of this repository: it contains real stock and price data, so it is git-ignored (`*.xlsx`). Bring your own copy.
- The window is fixed at 1000x1500, which suits a large screen.

## Screenshots

![App](screenshot.png)
![Results](screenshot2.png)
