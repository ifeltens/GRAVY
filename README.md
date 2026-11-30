# GRAVY

A short Python script that reads a table of protein sequences (CSV) and calculates the following properties for each one using [Biopython](https://biopython.org/):

| Output column | Description |
|---|---|
| `GRAVY` | Grand average of hydropathicity |
| `Isoelectric Point` | Theoretical pI |
| `Aromaticity` | Relative frequency of aromatic residues (Phe, Trp, Tyr) |
| `Instability` | Instability index |

The results are appended as new columns to your original table and saved as a new CSV. Your input file is never overwritten.

**Script:** `Feltenstein_GRAVY_pI_mass_calc.py`

---

## Requirements

- Python 3.8 or newer
- [pandas](https://pandas.pydata.org/)
- [Biopython](https://biopython.org/)

Install the dependencies with:

```bash
pip install pandas biopython
```

---

## Setup

### 1. Choose a folder on your C drive

Create (or pick) a folder anywhere on your C drive to hold your input and output files. The script is currently set up to use:

```
C:\Pycharm_Projects\
```

You can use any location you like, for example `C:\Users\YourName\Documents\GRAVY\`. Just make sure the folder exists before running the script.

### 2. Save your input file in that folder

Save your CSV file in the folder you chose. For example:

```
C:\Pycharm_Projects\20250722_HitReport_NoHistones.csv
```

Your CSV **must** contain a column named exactly `Sequence` (capitalization matters) with one protein sequence per row, written as standard single-letter amino acid codes.

Example:

| Accession | Sequence |
|---|---|
| P12345 | MKTAYIAKQRQISFVKSHFSRQ... |
| Q67890 | GSHMLEDPVDAFKKAEE... |

### 3. Update the file paths in the script

Open `Feltenstein_GRAVY_pI_mass_calc.py` and edit the two lines below. These are the only two lines you need to change.

**Input file** (near the top of the script):

```python
file_path = r'C:\Pycharm_Projects\20250722_HitReport_NoHistones.csv'
```

Replace the path with the location and name of **your** CSV file.

**Output file** (near the bottom of the script):

```python
output_file_path = r'C:\Pycharm_Projects\20250722_HitReport_NoHistones_finished.csv'
```

Replace this with where you want the results saved and what you want the new file to be called. The name must be different from your input file, otherwise the original will be overwritten.

> **Tip:** Keep the `r` in front of the quotes (e.g. `r'C:\...'`). This tells Python to read the backslashes in the path literally. Alternatively, use forward slashes: `'C:/Pycharm_Projects/myfile.csv'`.

---

## Running the script

From a terminal in the folder containing the script:

```bash
python Feltenstein_GRAVY_pI_mass_calc.py
```

Or open the script in PyCharm and click **Run**.

When it finishes you will see:

```
Calculations completed and saved to the new Excel file.
```

(The message says "Excel" but the output is a `.csv` file. It opens in Excel just fine.)

Your results will be in the output file you specified in Step 3.

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `FileNotFoundError` | The input path is wrong, or the file isn't saved in the folder you listed. Double-check the folder and file name, including the `.csv` extension. |
| `KeyError: 'Sequence'` | Your CSV has no column named exactly `Sequence`. Rename the column header in your file (or change `'Sequence'` in the script to match your column name). |
| Error about an invalid or unknown amino acid | A sequence contains characters outside the 20 standard amino acid letters (for example `X`, `B`, `Z`, `U`, spaces, or modification annotations). Clean the sequences before running. |
| `PermissionError` when saving | The output file is open in Excel, or the folder is protected. Close the file or choose a different output folder. |
| `ModuleNotFoundError` | A dependency is missing. Run `pip install pandas biopython`. |

---

## Notes

- All calculations are theoretical values based on the amino acid sequence only. They do not account for post-translational modifications.
- Branch: the script is on the `Training` branch of this repository.
