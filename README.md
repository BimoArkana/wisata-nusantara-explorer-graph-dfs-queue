# 🌴 Wisata Nusantara Explorer

## Implementation of Queue and Depth-First Search (DFS) on Indonesian Tourism Destination Graphs

### 📖 Overview

Indonesia is one of the countries with the richest tourism destinations in the world. With thousands of tourist attractions spread across different cities and provinces, travelers often face difficulties in determining which destinations to visit and how destinations are related to one another.

This project, **Wisata Nusantara Explorer**, implements fundamental data structures and algorithms to model and explore tourism destinations in Indonesia. The system utilizes **Graph**, **Queue**, and **Depth-First Search (DFS)** to organize destinations, create visit plans, and explore relationships among tourist attractions based on their categories and locations.

The project was developed using **Python** and applies Object-Oriented Programming (OOP) principles to represent tourism destinations as interconnected nodes within a graph structure.

---

## 🎯 Project Objectives

The objectives of this project are:

* Understand meaningful relationships between tourism destinations.
* Create destination visit lists for cities in Indonesia.
* Implement Queue as a visit scheduling mechanism.
* Implement DFS for destination exploration.
* Demonstrate the application of data structures in solving real-world tourism problems.

---

## 📊 Dataset

This project uses the **Indonesia Tourism Destination Dataset** obtained from Kaggle.

The dataset contains information such as:

* Destination ID
* Destination Name
* Category
* City
* Rating
* Ticket Price

Sample destinations include:

* Monumen Nasional
* Candi Borobudur
* Candi Prambanan
* Gunung Merapi
* Pantai Kuta Bali
* Gunung Rinjani
* Taman Nasional Komodo

---

## 🏗️ Data Structures Used

### 1. Graph

The graph structure is used to represent relationships between tourism destinations.

Each destination is modeled as a node containing:

* Place ID
* Place Name
* Category
* City
* Rating
* Price

Connections (edges) are created based on:

* Similar tourism categories
* Locations within the same city

---

### 2. Queue

Queue is used to manage tourism visit schedules.

Main operations:

* Enqueue
* Dequeue
* Peek
* Display Queue

The queue follows the FIFO (First In First Out) principle, ensuring destinations are visited in the order they were added.

---

### 3. Depth-First Search (DFS)

DFS is used to explore connected tourism destinations within the graph.

The implementation includes:

* Recursive DFS
* Iterative DFS using Stack

DFS allows the system to discover related destinations efficiently and perform deeper exploration of tourism networks.

---

## ⚙️ Features

✅ Build tourism destination graphs

✅ Connect destinations by category

✅ Connect destinations by city

✅ Queue-based destination visit planning

✅ DFS-based tourism exploration

✅ Search destinations by category

✅ Search destinations by city

✅ Display top-rated destinations

✅ Generate graph statistics

---

## 🛠️ Technologies Used

* Python
* Object-Oriented Programming (OOP)
* Graph Data Structure
* Queue (Deque)
* Depth-First Search (DFS)
* Kaggle Tourism Dataset

---

## 🔄 System Workflow

```text
Tourism Dataset
       │
       ▼
Create Destination Nodes
       │
       ▼
Build Graph Connections
(Category & City)
       │
       ▼
Queue Scheduling
       │
       ▼
DFS Exploration
       │
       ▼
Tourism Recommendations & Statistics
```

---

## 📂 Repository Structure

```text
wisata-nusantara-explorer/
│
├── wisata_nusantara_explorer.py
├── wisata_nusantara_explorer_report.pdf
├── wisata_nusantara_explorer_report.html
├── README.md
└── assets/
```

---

## 📈 Demonstration

The program demonstrates:

1. Building a tourism graph from destination data.
2. Creating relationships between destinations.
3. Managing visit schedules using Queue.
4. Exploring tourism destinations using DFS.
5. Displaying top-rated destinations based on ratings.
6. Generating graph information and statistics.

---

## 🧠 Concepts Demonstrated

This project showcases the implementation of:

* Graph Representation
* Adjacency Lists
* Queue Operations
* DFS Traversal
* Recursive Algorithms
* Iterative Algorithms
* Data Modeling
* Algorithm Design
* Object-Oriented Programming

---

## 🎓 Academic Context

This project was developed as a Final Project for the Data Structures course. The main focus is applying Queue and DFS algorithms to model and explore Indonesian tourism destinations through graph-based representations.

---

## 🚀 Future Improvements

Potential enhancements include:

* Interactive graphical user interface (GUI)
* Tourism recommendation system
* Route optimization algorithms
* Breadth-First Search (BFS) implementation
* Real-time tourism datasets
* Graph visualization tools

---

## 👨‍💻 Authors

Kelompok 6 RC

Data Structures Project

Institut Teknologi Sumatera (ITERA)

2026

---

## ⭐ Acknowledgements

* Kaggle Tourism Dataset
* Institut Teknologi Sumatera (ITERA)
* Data Structures Course
* Python Open Source Community
