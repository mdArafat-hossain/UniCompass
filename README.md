# 🎓 UniCompass – University Recommendation System

**UniCompass** is a C++-based university recommendation system designed to help students find suitable universities in Bangladesh based on their budget, preferred district, and university type.

The system filters universities according to user preferences and uses **Merge Sort** to organize the results by global ranking or tuition fees, making university selection easier and more convenient.

## ✨ Key Features

- **Budget Filtering:** Find universities within your specified tuition budget.
- **District Filtering:** Search for universities in your preferred district.
- **University Type Filtering:** Choose between public, private, international, or all university types.
- **Ranking-Based Sorting:** Sort universities according to their global rankings.
- **Tuition Fee Sorting:** Arrange universities from lowest to highest tuition fees.
- **University Information:** View detailed information about each matching university.
- **University Summary:** Get an overview of matching universities, including the lowest and highest tuition fees, best ranking, and university-type distribution.

## 🛠️ Technologies Used

- **Programming Language:** C++
- **Standard:** C++11
- **Data Storage:** CSV (Comma-Separated Values)
- **Algorithm:** Merge Sort
- **Development Environment:** Code::Blocks

## ⚙️ How It Works

1. The user enters their preferred tuition budget.
2. The user specifies a preferred district.
3. The user selects a university type.
4. UniCompass filters the university dataset according to the provided preferences.
5. The user chooses a sorting method:
   - Overall Global Ranking
   - Lowest Tuition Fee
6. The system applies Merge Sort to organize the matching universities.
7. Finally, it displays the university details and a summary of the results.

## 📊 University Dataset

UniCompass uses a CSV file named `University_Information.csv` to store university information.

Each university record contains:

| Field | Description |
|---|---|
| University Name | Name of the university |
| District | University location |
| University Type | Public, private, or international |
| Available Courses | Courses offered by the university |
| Tuition Fee | Estimated undergraduate tuition fee |
| Scholarship Availability | Scholarship availability |
| Global Ranking | University's global ranking |
| Academic Calendar | Bi-semester, tri-semester, or both |
| Email | Official contact email |
| Phone Number | University contact number |
| Website | Official university website |

## 📁 Project Structure

```text
UniCompass/
│
├── Algorithms/
│   ├── Algorithms.cpp
│   └── Algorithms.h
│
├── Utilities/
│   ├── Utilities.cpp
│   └── Utilities.h
│
├── University_Information.csv
├── main.cpp
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- A C++ compiler (GCC / MinGW)
- C++11 or later
- Code::Blocks or any compatible C++ IDE

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/mdArafat-hossain/UniCompass.git
```

**2. Navigate to the project directory**

```bash
cd UniCompass
```

**3. Compile the project**

```bash
g++ -std=c++11 main.cpp Algorithms/Algorithms.cpp Utilities/Utilities.cpp -o UniCompass
```

**4. Run the program**

On Windows:

```bash
UniCompass.exe
```

On Linux:

```bash
./UniCompass
```

**Important:** Run the executable from the project root directory so that it can access `University_Information.csv`.

## 💻 Sample Interaction

```text
Welcome to UniCompass

Please tell us your preference

Budget : 1500000
District : dhaka
University type (public / private / international / all): private

Sort Universities by ,
1) Overall Ranking
2) Lowest Tuition Fee

Enter your choice: 1

========== UNICOMPASS ==========

Total Universities: [matching count]

University: [University Name]
District: [District]
University Type: [Type]
Available Course: [Courses]
Average Tuition Fee: [Tuition Fee]
Scholarship: [Availability]
Ranking: [Global Ranking]
Academic Calendar System: [Calendar]
Email: [Email]
Phone Number: [Phone]
Official Website: [Website]
```

## 🧠 Algorithms and Concepts

The project demonstrates the practical application of fundamental programming and algorithmic concepts:

- **Filtering:** Identifying universities that satisfy multiple user-defined conditions.
- **Merge Sort:** Sorting filtered university records based on ranking or tuition fees.
- **File Handling:** Reading and processing university information from CSV files.
- **String Manipulation:** Handling user input and university information.
- **Modular Programming:** Separating the main program, algorithms, and utility functions into different files.

## 🎯 Project Objective

The main objective of UniCompass is to simplify the university selection process by providing students with a structured way to explore universities based on their financial and geographical preferences.

It also demonstrates how data structures, algorithms, and file handling can be applied to solve a practical problem.

---

**Project:** UniCompass  
**Language:** C++  
**Course:** CSE 232 – Algorithms  
**Project Type:** Applied Problem Solving  
**Academic Term:** Fall 2026
