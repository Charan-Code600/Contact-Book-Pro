




<!-- ==================== ANIMATED BANNER ==================== -->


<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=cylinder&color=0:0f2027,100:2c5364&height=160&section=header&text=Contact%20Book%20Pro&fontSize=44&fontColor=FFB800&animation=scaleIn&fontAlignY=42&desc=Python%20%7C%20Pandas%20%7C%20CSV%20Storage&descSize=18&descAlignY=68" width="100%"/>
</div>


<!-- ==================== Tagline ==================== -->

<div align="center">

### A command-line contact manager built with Python and pandas. Add, search, update and delete contacts, and everything is saved to a CSV file between runs.


</div>

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Open to Freelance Work ==================== -->

<p align="center">
    <img src="https://img.shields.io/badge/Status-Open%20to%20Freelance%20Work-brightgreen?style=for-the-badge&labelColor=1a1a2e" />
</p>


<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Badges ==================== -->

<div align="center">

# $\textsf{\color{#FFB800}{Badges}}$

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-2B2B2B?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-FFB800?style=for-the-badge)

</div>

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Table of Contents ==================== -->

<div align="center">

#  $\textsf{\color{#FFB800}{Table of Contents}}$

</div>









# 📒 Contact Book Pro

A Python contact management system with CSV storage — add, search, update, and delete contacts, with data automatically saved between runs.

## Features

- ➕ Add contacts (with duplicate detection — warns before overwriting an existing name)
- 👁️ Show all contacts
- 🔍 Case-insensitive search (e.g. searching "john" finds "John")
- ✏️ Update a contact's number (case-insensitive lookup)
- 🗑️ Delete a contact, with a confirmation prompt before deleting
- 📇 View total contact count
- ✅ Phone number validation — must be digits only, at least 7 digits
- 💾 Auto save & load from CSV — phone numbers are stored as text, so leading zeros are never lost
- ⚠️ Handles a missing, empty, or malformed `contacts.csv` gracefully

## Requirements

- Python 3.x
- pandas (`pip install pandas`)

## How to Run

```bash
python contact_book_pro.py
```

## How to Use

1. Run the program — if a `contacts.csv` already exists, your saved contacts load automatically.
2. Choose an option from the menu (1-7).
3. Names are matched case-insensitively for search, update, and delete — you don't need to type the exact casing.
4. Deleting a contact asks for confirmation first, so nothing is removed by accident.
5. Every change (add, update, delete) is saved to `contacts.csv` immediately.

## CSV Format

Contacts are automatically saved to `contacts.csv` in this format:

```
Name,Number
John,9876543210
Amit,0912345678
```

- The `Number` column is always stored as text, so numbers starting with `0` keep their leading zero.
- You don't need to create this file yourself — it's created automatically the first time you add a contact.

## Technologies Used

- Python
- Pandas
- CSV

## Author

**Charan Aade | Python Developer**




🔗 [GitHub](https://github.com/Charan-Code600)


