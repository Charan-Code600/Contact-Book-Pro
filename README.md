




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


<!-- ==================== Tech Stack ==================== -->

<a id="tech-stack"></a>

![4 Tech Stack](https://img.shields.io/badge/4-Tech%20Stack-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">

| Layer | Technology | Used for |
|:------|:-----------|:---------|
| **Language** | ![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) | Core logic and the command-line menu |
| **Library** | ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) | Reading and writing `contacts.csv` |
| **Standard Library** | ![os](https://img.shields.io/badge/Standard%20Library-4B8BBE?style=flat-square) | `os`, to check whether `contacts.csv` exists |
| **Storage** | ![CSV](https://img.shields.io/badge/Storage-contacts.csv-2B2B2B?style=flat-square) | Keeping contacts between runs |
| **Concepts** | Dictionaries · File handling · Input validation · Exception handling · Loops · Functions | Practised throughout the program |

</div>

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Installation ==================== -->

<a id="installation"></a>

![5 Installation](https://img.shields.io/badge/5-Installation-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">

**Requirements:** Python 3.x and the `pandas` library.

</div>

```bash
# 1. Clone the repository
git clone https://github.com/Charan-Code600/Contact-Book-Pro.git

# 2. Open the project folder
cd Contact-Book-Pro

# 3. Install pandas
pip install pandas

# 4. Run the program
python contact_book_pro.py
```

<div align="center">

If `python` is not recognised on your system, use `python3 contact_book_pro.py` instead.

</div>

> **Note:** `contacts.csv` is created automatically when you add your first contact. It is saved in the folder you run the program from, so run it from inside the project folder.

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== How to Use ==================== -->

<a id="how-to-use"></a>

![6 How to Use](https://img.shields.io/badge/6-How%20to%20Use-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">

| Step | What to do |
|:----:|:-----------|
| 1 | Run the program. If a `contacts.csv` file exists, the saved contacts load automatically |
| 2 | Enter `1` to add a contact: type a name and a number (digits only, at least 7) |
| 3 | If the name already exists, the program shows the old number and asks before overwriting |
| 4 | Enter `2` to show all contacts, or `3` to search by full name (upper or lower case both work) |
| 5 | Enter `4` to update: type the full name, then the new number |
| 6 | Enter `5` to delete: type the full name, then confirm with `yes` |
| 7 | Enter `6` for the total count or `7` to exit. Every change is saved immediately |

</div>

**How the data is stored** (`contacts.csv`):

```csv
Name,Number
Rahul Sharma,1589756985
Priya Patil,7896587855
```

The `Number` column is read and written as text, so a number that starts with `0` keeps its zero.

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Project Structure ==================== -->

<a id="project-structure"></a>

![7 Project Structure](https://img.shields.io/badge/7-Project%20Structure-FFB800?style=for-the-badge&labelColor=1a1a2e)

```text
Contact-Book-Pro/
├── contact_book_pro.py   # Main program
├── contacts.csv          # Created on the first save (not included in the repository)
└── README.md             # Project documentation
```

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Key Highlights ==================== -->

<a id="key-highlights"></a>

![8 Key Highlights](https://img.shields.io/badge/8-Key%20Highlights-FFB800?style=for-the-badge&labelColor=1a1a2e)

- **Data stays between runs:** every add, update and delete is saved to the CSV file at once
- **Leading zeros are safe:** numbers are read and written as text, not as integers
- **Duplicate protection:** adding a name that exists in any letter case asks before overwriting
- **Safe deletion:** a contact is removed only after you confirm with `yes`
- **Clear input checks:** an empty name, a short or non-digit number and a wrong menu option each show a clear message
- **Damaged file handling:** if `contacts.csv` cannot be read or its columns are missing, the program warns and starts empty instead of crashing

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Future Improvements ==================== -->

<a id="future-improvements"></a>

![9 Future Improvements](https://img.shields.io/badge/9-Future%20Improvements-FFB800?style=for-the-badge&labelColor=1a1a2e)

- [ ] Search by part of a name, so "rahul" finds "Rahul Sharma"
- [ ] Accept numbers with a `+` country code, spaces or dashes
- [ ] Sort contacts alphabetically when showing them
- [ ] Keep a backup copy instead of overwriting when `contacts.csv` cannot be read
- [ ] Add more fields such as email and address

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>


<!-- ==================== Author ==================== -->

<a id="author"></a>

![10 Author](https://img.shields.io/badge/10-Author-FFB800?style=for-the-badge&labelColor=1a1a2e)

<div align="center">

## Charan Aade
Python & Data Analysis Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/charanaade)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Charan-Code600)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:charanade66@gmail.com)
[![Fiverr](https://img.shields.io/badge/Fiverr-1DBF73?style=for-the-badge&logo=fiverr&logoColor=white)](https://www.fiverr.com/charan_aade)
[![Upwork](https://img.shields.io/badge/Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01ddc7e0a0b3bb9098)
</div>



