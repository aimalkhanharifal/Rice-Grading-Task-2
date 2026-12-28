Task 2: Rice Grading from a Tray Image

Project Description

This project is developed using C++. It reads rice grain measurements from a CSV file and classifies the rice objects according to their classes.

Technologies Used

- C++
- CSV File
- Cxxdroid

Features

- Reads rice object data from a CSV file.
- Stores rice length, width, and class using a C++ structure.
- Counts different rice categories.
- Calculates the broken rice percentage.
- Finds the shortest, longest, and average length of whole rice grains.

Dataset

File: "RS-1041_objects.csv"

Total objects: 125

Results

Category| Count
Whole| 80
Broken| 21
Cluster| 3
Discoloured| 6
Dust| 8
Edge| 5
Foreign| 2

Broken Percentage: 20.79%

Whole Grain Measurements:

- Shortest Length: 5.29 mm
- Longest Length: 6.53 mm
- Average Length: Approximately 5.85 mm

How to Run

1. Download the project files.
2. Keep "main.cpp" and "RS-1041_objects.csv" in the same folder.
3. Compile the C++ program.
4. Run the program to view the rice grading report.

Conclusion

The program successfully reads and classifies 125 rice objects. It identifies 80 whole grains and 21 broken grains, with a broken percentage of approximately 20.79%.
