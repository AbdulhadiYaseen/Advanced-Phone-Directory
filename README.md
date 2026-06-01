# 📞 Advanced Phone Directory

An interactive, feature-rich C++ command-line application that manages a personal phonebook directory. It is built using **Data Structures** principles, incorporating linked lists for organization, hash-like indexing for direct access, a stack for recently deleted items, and file handling for persistent storage.

---

## 🌟 Key Features

*   **🔐 User Authentication System:**
    *   Secure **User Registration** and **Login**.
    *   Password masking (inputs are hidden using asterisk `*` symbols via `<conio.h>`).
    *   Automatic file creation (`<username>.csv`) for every registered user to isolate contact data.
*   **📇 Comprehensive Contact Management:**
    *   **Add Contact:** Store name, 11-digit phone number, city, address, and group details.
    *   **Display Contacts:** Neatly formatted listing of all active contacts.
    *   **Search Contact:** Quick contact lookup utilizing alphabetical indexing.
    *   **Update Contact:** In-place editing of contact details (name, number, city, address).
*   **🗑️ Recently Deleted (Recycle Bin) Feature:**
    *   Uses a **Stack** data structure to keep track of deleted contacts.
    *   Allows users to view recently deleted contacts chronologically (Last In, First Out).
*   **💾 Persistent Data Storage:**
    *   Automated reading/writing of user credentials to `users.txt`.
    *   Automated saving and loading of contacts to/from user-specific CSV files (`<username>.csv`).
*   **🎨 Dynamic Console UI:**
    *   Vibrant terminal colors utilizing `windows.h` console attributes.
    *   Smooth visual micro-transitions and typewriter-style text animations for loading pages.

---

## 🛠️ Data Structures Used

*   **Linked Lists:** Each character bucket in the PhoneBook (A-Z) maintains a singly linked list of `Contact` nodes to handle names sharing the same starting initial (Collision handling / Chaining).
*   **Stack:** A stack (`std::stack<Contact*>`) is implemented to temporarily hold deleted contact records for "Recently Deleted" auditing.
*   **Hash-Map/Bucket Indexing Array:** A static array of size 26 (`Contact* list[26]`) indexes contacts alphabetically by the first letter of their name for quick lookup ($O(1)$ initial bucket resolution).

---

## 📂 Project Structure

```
.
├── phoneDirectory.cpp    # Main C++ source code containing classes, logic, and UI
├── .gitignore            # Git exclusion configuration to ignore compiled files and local databases
└── README.md             # Project documentation and setup guide
```

---

## 🚀 Getting Started

### Prerequisites

To compile and run this application, you need a C++ compiler supporting standard libraries and Windows API (`<windows.h>`, `<conio.h>`).

> [!NOTE]
> This application uses Windows console-specific libraries (`windows.h` and `conio.h`) for terminal coloring, text positioning, and masked password inputs. It is optimized to run on Windows environments.

### Compilation & Execution

Using **MinGW (g++)**:

```bash
# Compile the program
g++ phoneDirectory.cpp -o phoneDirectory

# Run the application
./phoneDirectory
```

Using **Microsoft Visual Studio**:
1. Create a new empty C++ console application project.
2. Add `phoneDirectory.cpp` to the source files.
3. Build and run.

---

## 💻 Screenshots & Preview

When you launch the program, you are greeted with a beautiful typewriter-style welcome animation:

```
    DATA STRUCTURES PROJECT
        PHONE DIRECTORY

    -----TEAM MEMBERS ARE-----
     1. IBRAHIM AHMED (22K-4341)
     2. SAAD YOUSUF (22K-4572)
     3. ABDULHADI YASEEN (22K-4250)
```

---

## 📝 Authors

*   **Abdulhadi Yaseen** - [GitHub](https://github.com/AbdulhadiYaseen)
*   **Ibrahim Ahmed**
*   **Saad Yousuf**

---
Developed as a Data Structures Semester Project. 🚀
