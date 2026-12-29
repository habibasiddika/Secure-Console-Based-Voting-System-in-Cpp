# Secure Console Voting System (C++)

A simple console-based voting application written in C++. I built this project to practice file handling, basic encryption, and user authentication in a real-world scenario. 

It allows an admin to manage voters and candidates while ensuring each registered voter can only cast their vote once.

## Features

- **Admin Panel:** Password-protected menu to add candidates, register voters, and check live results.
- **Voter Verification:** Requires a valid Voter ID and a 4-digit PIN to access the ballot.
- **PIN Security:** Voter PINs are hidden with asterisks (`*`) while typing and encrypted using a basic XOR cipher before being saved to the text file.
- **Duplicate Vote Prevention:** Once a voter casts a vote, their status is updated so they cannot vote again.
- **Data Persistence:** Uses standard C++ file handling (`fstream`) to save voter and candidate data in `.txt` files so nothing is lost when the program closes.

## Getting Started

### Prerequisites
- A C++ compiler (GCC/MinGW) or an IDE like Code::Blocks, Dev-C++, or VS Code.
- Windows OS (uses `<conio.h>` for masking password input).

### Running the Project

1. Download or clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open `main.cpp` in your IDE and click **Build and Run**, or compile it via terminal:
   ```bash
   g++ main.cpp -o voting
   ./voting
   ```

## Default Login

To set up the election for the first time, go to the **Admin Panel** from the main menu using the default password:
- **Admin Password:** `admin123`

*(Note: `voters.txt` and `candidates.txt` will be created automatically in the same folder once you add your first voter and candidate.)*

## Files

- `main.cpp` - Complete source code for the application.
- `voters.txt` - Stores voter IDs, names, encrypted PINs, and voting status.
- `candidates.txt` - Stores candidate details and total vote counts.
