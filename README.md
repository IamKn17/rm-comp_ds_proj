# Lost & Found C++ Console Application



## 1. Overview

This is a C++ console application that simulates a "Lost & Found" system. It allows users to:

- Report lost items, including details like category, location, and description.
- Report found items with the same level of detail.
- Validate phone numbers to ensure they are 10 digits.
- Save the reported items to .csv files (`lost_items.csv`, `found_items.csv`) for persistence.

The core of the application is a matching algorithm that calculates a weighted score between lost and found items. This score is based on:

- **Text Similarity** — Jaccard similarity of keywords in the description.
- **Category Match** — If the categories (e.g., *Electronics*) match.
- **Location Match** — If the locations (e.g., *Library*) match.

The program then displays the top `k` matches for a given lost item, sorted by their score.

---

## 2. How to Compile & Run

This program is written in standard C++. You can compile it with any modern C++ compiler (like `g++`, `clang++`, or MSVC).

**Using g++ (Recommended):**

1. Open your terminal or command prompt.
2. Navigate to the directory where the `.cpp` file is saved (e.g., `lost_and_found.cpp`).
3. Run the following command to compile:

```bash
g++ -std=c++11 lost_and_found.cpp -o lost_and_found
```

(Note: `-std=c++11` or higher is recommended for compatibility.)

To run the compiled program:

```bash
./lost_and_found
```

(On Windows, run `lost_and_found.exe`)

---
