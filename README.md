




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




<div align="center">
<table>
<tr><td align="left">

[![1 Overview](https://img.shields.io/badge/1-Overview-FFB800?style=for-the-badge&labelColor=1a1a2e)](#overview)
<br>
[![2 Demo](https://img.shields.io/badge/2-Demo-FFB800?style=for-the-badge&labelColor=1a1a2e)](#demo)
<br>
[![3 Features](https://img.shields.io/badge/3-Features-FFB800?style=for-the-badge&labelColor=1a1a2e)](#features)
<br>
[![4 Tech Stack](https://img.shields.io/badge/4-Tech%20Stack-FFB800?style=for-the-badge&labelColor=1a1a2e)](#tech-stack)
<br>
[![5 Installation](https://img.shields.io/badge/5-Installation-FFB800?style=for-the-badge&labelColor=1a1a2e)](#installation)
<br>
[![6 How to Use](https://img.shields.io/badge/6-How%20to%20Use-FFB800?style=for-the-badge&labelColor=1a1a2e)](#how-to-use)
<br>
[![7 Project Structure](https://img.shields.io/badge/7-Project%20Structure-FFB800?style=for-the-badge&labelColor=1a1a2e)](#project-structure)
<br>
[![8 Key Highlights](https://img.shields.io/badge/8-Key%20Highlights-FFB800?style=for-the-badge&labelColor=1a1a2e)](#key-highlights)
<br>
[![9 Future Improvements](https://img.shields.io/badge/9-Future%20Improvements-FFB800?style=for-the-badge&labelColor=1a1a2e)](#future-improvements)
<br>
[![10 Author](https://img.shields.io/badge/10-Author-FFB800?style=for-the-badge&labelColor=1a1a2e)](#author)

</td></tr>
</table>
</div>



<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>




<!-- ==================== Overview ==================== -->

<a id="overview"></a>

![1 Overview](https://img.shields.io/badge/1-Overview-FFB800?style=for-the-badge&labelColor=1a1a2e)


<div align="center">

### Keeping phone numbers in a notebook or scattered across chats makes them hard to find and easy to lose. This project is a small contact book that runs in the terminal: you can add, view, search, update and delete contacts, and every change is saved to a CSV file, so the data is still there the next time you run it. It was built to practise dictionaries, file storage with pandas, input validation and menu-driven programs.

</div>


<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>



<!-- ==================== Demo ==================== -->

<a id="demo"></a>

![2 Demo](https://img.shields.io/badge/2-Demo-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">
<i>Real output from two runs. In the first, contacts are added, a duplicate name and a short number are rejected, then one contact is searched, one updated and one deleted. In the second run, the saved contacts load again from the CSV file.</i>
</div>


```

           ╔══════════════════════════════════╗
           ║       CONTACT BOOK PRO           ║
           ╚══════════════════════════════════╝

**********************************************************

        Add Contact                     Enter  →  1
        Show Contacts                   Enter  →  2
        Search Contact                  Enter  →  3
        Update Contact                  Enter  →  4
        Delete Contact                  Enter  →  5
        Total Contacts                  Enter  →  6
        Exit                            Enter  →  7

***********************************************************


Choose: 1
------------------------------------
Add name: Rahul Sharma
Add Number: 1468759455
✅ Contact 'Rahul Sharma' added & saved!
------------------------------------

Choose: Priya Patil
❌ Invalid option! Choose between 1-7.

Choose: 1
------------------------------------
Add name: Priya Patil
Add Number: 7896587855
✅ Contact 'Priya Patil' added & saved!
------------------------------------

Choose: 1
------------------------------------
Add name: Amit Verma
Add Number: 5623489578
✅ Contact 'Amit Verma' added & saved!
------------------------------------

Choose: 1
------------------------------------
Add name: rahul sharma
⚠️  'Rahul Sharma' already exists with number 1468759455
Overwrite it? (yes/no): no
❌ Cancelled.
------------------------------------

Choose: 1
------------------------------------
Add name: Neha Joshi
Add Number: 123
❌ Invalid number! Must be digits only, at least 7 digits.
------------------------------------

Choose: 2
------------------------------------
Name: Rahul Sharma  |  Number: 1468759455
Name: Priya Patil  |  Number: 7896587855
Name: Amit Verma  |  Number: 5623489578
------------------------------------

Choose: 3
------------------------------------
Search contact name: priya patil
✅ Priya Patil: 7896587855
------------------------------------

Choose: 4
------------------------------------
Which contact to update?: rahul
❌ Contact not found!
------------------------------------

Choose: 4
------------------------------------
Which contact to update?: rahul sharma
New Number: 1589756985
✅ 'Rahul Sharma' updated!
------------------------------------

Choose: 5
------------------------------------
Delete contact name: amit verma
Are you sure you want to delete 'Amit Verma'? (yes/no): yes
✅ 'Amit Verma' deleted!
------------------------------------

Choose: 2
------------------------------------
Name: Rahul Sharma  |  Number: 1589756985
Name: Priya Patil  |  Number: 7896587855
------------------------------------

Choose: 6
------------------------------------
📇 Total Contacts: 2
------------------------------------

Choose: 7

👋 Bye!

# ---------- program started again (banner not repeated) ----------

✅ 2 contact(s) loaded!

Choose: 2
------------------------------------
Name: Rahul Sharma  |  Number: 1589756985
Name: Priya Patil  |  Number: 7896587855
------------------------------------

Choose: 7

👋 Bye!
```



<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>



<!-- ==================== Features ==================== -->

<a id="features"></a>

![3 Features](https://img.shields.io/badge/3-Features-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">


| Feature | What it does |
|:--|:--|
| ➕ **Add Contacts** | Saves a name and a number, and asks before overwriting a name that already exists |
| 📋 **Show All** | Lists every saved contact |
| 🔍 **Search** | Finds a contact by its full name, ignoring upper or lower case |
| ✏️ **Update** | Changes a contact's number using the same case-insensitive lookup |
| 🗑️ **Safe Delete** | Asks `yes` or `no` before removing a contact |
| 📇 **Total Count** | Shows how many contacts are saved |
| ✅ **Number Validation** | Accepts digits only, with at least 7 digits |
| 💾 **Auto Save and Load** | Every change is written to `contacts.csv` and loaded on the next run. Numbers are kept as text, so leading zeros stay |

</div>



<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>

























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


