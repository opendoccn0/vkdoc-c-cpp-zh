![](images/979-8-8688-0802-9_CoverFigure.jpg)

ISBN 979-8-8688-0801-2e-ISBN 979-8-8688-0802-9 [https://doi.org/10.1007/979-8-8688-0802-9](https://doi.org/10.1007/979-8-8688-0802-9) © Mahmmoud Mahdi 2025 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

Apress titles may be purchased in bulk for academic, corporate, or promotional use. eBook versions and licenses are also available for most titles. For more information, reference our Print and eBook Bulk Sales web page at [http://​www.​apress.​com/​bulk-sales](http://www.apress.com/bulk-sales).

*To my dear father, may God forgive him.*

![](images/623387_1_En_BookFrontmatter_Figg_HTML.png)

Introduction

Welcome to *Data Structures in Depth Using C++*, a comprehensive guide designed to help you master the fundamental and advanced concepts of data structures and algorithms. This book is your gateway to understanding how to efficiently organize, manage, and manipulate data to solve complex computational problems. Whether you are a student, educator, or professional, this book will equip you with the knowledge and skills to implement and optimize data structures using C++, one of the most powerful and widely used programming languages in the software industry.

The content below already serves as the introduction, addressing what the book is about, its target audience, the structure, and learning outcomes. It includes:

Who This Book Is For

Structure of the Book

Learning Outcomes

## Who This Book Is For

This book is intended for **students**, **educators**, and **professionals** alike who wish to deepen their understanding of data structures and algorithms using C++. Whether you’re a beginner looking to get started with the basics or an experienced developer aiming to refine your skills, this book offers something valuable for every reader. The content is particularly suited for those preparing for technical interviews, academic examinations, or looking to enhance their problem-solving abilities in software development.

## Structure of the Book

The book is structured to take the reader on a journey from the basic concepts to the more advanced topics in data structures. Each chapter follows a structured approach: The chapters are organized as follows: **By reading this book, you will:**

*   Gain a deep understanding of data structures and their implementation in C++

*   Learn how to optimize data handling and storage for efficient software performance

*   Develop the ability to solve complex programming problems using appropriate data structures

*   Understand best practices in data structure design and performance analysis

*   **Chapter 1: Introduction** – Covers the fundamentals of data structures and algorithms, their significance, and the interplay between them

*   **Chapter 2: Primary Building Blocks** – Discusses the principles of software design, data structure interfaces, and the use of templates

*   **Chapter 3: Arrays and Dynamic Arrays** – Focuses on array structures, including static and dynamic arrays, their implementation, and optimization techniques

*   **Chapter 4: Linked List** – Explores singly- and doubly-linked lists, their memory management, and performance analysis

*   **Chapter 5: Stack and Queue** – Introduces stack and queue structures, including array-based and linked list implementations, and their performance considerations

*   **Chapter 6: Hash Tables** – Discusses hashing techniques, hash functions, and hash table implementation strategies

*   **Chapter 7: Trees** – Delves into binary trees, binary search trees, and AVL trees, covering their properties, operations, and performance analysis

*   **Chapter 8: Graphs** – Covers graph theory, graph representations, and advanced operations like traversals and graph algorithms

*   **Chapter 9: Specialized Data Structures and Techniques** – Introduces advanced data structures like heaps, skip lists, and space-efficient linked lists

*   **Chapter 10: Applications and Real-World Examples** – Provides case studies and real-world examples that demonstrate the application of data structures in practical scenarios, such as task scheduling, social network analysis, and library management systems

*   **Introduction:** Each chapter begins with an overview of the data structure, including its definition, characteristics, and common use cases.

*   **Implementation:** This section provides a step-by-step guide to implementing the data structure using C++. The code examples are thoroughly explained, ensuring that readers understand every line of code.

*   **Performance Analysis and Optimization:** This section analyzes the efficiency of the data structures and explores techniques to optimize their performance.

*   **Exercises:** To reinforce learning, each chapter concludes with a set of exercises, ranging from basic to challenging, designed to test the reader’s understanding and encourage further exploration.

The chapters are organized as follows:

## How to Use This Book

Each chapter includes detailed explanations, code snippets, and exercises to reinforce learning. The code examples are designed to be run in a standard C++ development environment, and the exercises at the end of each chapter provide opportunities to test your understanding. Whether you are reading sequentially or jumping to specific topics, this book aims to provide both theoretical insights and practical skills. Use the exercises to practice and the case studies to see how these data structures are applied in real-world scenarios.

## Final Remarks

*Data Structures in Depth Using C++* is more than a textbook; it is a practical guide designed to help you transition from understanding basic concepts to mastering advanced data structures. The book encourages experimentation with code, exploration of exercises, and deeper engagement with C++ programming. By the end, you will have built a strong foundation in data structures, preparing you for advanced studies or professional development in computer science.

Enjoy your journey into the world of data structures with C++!

Acknowledgments

The journey of writing this book has been a rewarding and enlightening experience, and it would not have been possible without the support and encouragement of many individuals who contributed in various ways.

I would like to express my deepest gratitude to my family for their unconditional love, patience, and support. Your encouragement has been my greatest motivation throughout this process, and I am forever grateful for your belief in me.

A special thanks to Dr. Wael Said, whose insightful reviews and constructive feedback greatly enriched the quality of this book. Your expertise and guidance were invaluable in refining the content and ensuring its accuracy.

A special acknowledgment goes to my outstanding student, Fatma Omara, whose meticulous revisions and thoughtful suggestions greatly improved the clarity and coherence of the material. I am also deeply thankful to Menna Jaheen for her creative contributions to the book’s visual appeal, particularly her work on the engaging cartoon graphics. I would also like to extend my heartfelt appreciation to the team at Apress. Managing Director, Welmoed Spahr, Acquisitions Editor, Melissa Duffy, Development Editor, James Markham, and Coordinating Editor, Gryffin Winkler, your professionalism, dedication, and attention to detail were instrumental in bringing this book to life. I am deeply thankful for your guidance and support throughout the publishing process.

Finally, I wish to thank you, the reader, for choosing this book. I hope it serves as a valuable resource on your journey to mastering data structures and algorithms in C++. Your enthusiasm for learning inspires the creation of works like this, and I am honored to be a part of your educational journey.

Thank you all for your support.

Acronyms

ADT

Abstract Data Type

API

Application Programming Interface

ASCII

American Standard Code for Information Interchange

AVL

Adelson-Velsky and Landis

BFS

Breadth-First Search

BST

Binary Search Tree

DLList

Doubly-Linked List

DFS

Depth-First Search

FIFO

First In, First Out

GUI

Graphical User Interface

IDE

Integrated Development Environment

LIFO

Last In, First Out

LR

Left Rotation

LRR

Left-Right Rotation

OOP

Object-Oriented Programming

RLR

Right-Left Rotation

RR

Right Rotation

SEList

Space-Efficient List

SLList

Singly-Linked List

UML

Unified Modeling Language

About the Author About the Technical Reviewer

# 1. Introduction

![](images/623387_1_En_1_Chapter/623387_1_En_1_Figa_HTML.png)

**Objectives**

In this chapter, I will introduce you to the world of data structures and algorithms, laying the foundation for understanding how these elements are pivotal in crafting efficient software solutions. Together, we will explore

*   The **basic concepts** of data structures and how they are utilized to organize and store data efficiently

*   The **distinction between data structures and algorithms**, illustrating their interdependence and individual roles in problem-solving

*   **Core algorithms** and their functioning, setting the stage for deeper dives into algorithmic strategies and complexities

*   **Algorithm analysis and design techniques**, including an introduction to complexity analysis, to equip you with the skills necessary to evaluate and choose the right algorithmic approach

By the end of this chapter, you will have a solid understanding of the foundational concepts of data structures and algorithms, preparing you to delve deeper into more complex structures and computational strategies in the subsequent chapters.

## 1.1 Introduction

In this section, I’ll introduce you to the core concepts of data structures and algorithms, the fundamental elements in computer science and software engineering. We’ll explore what data structures and algorithms are, their interplay, and why understanding this relationship is critical for creating efficient and effective software solutions.

### 1.1.1 What Are Data Structures and Algorithms?

**Data structures** are essential constructs that organize and store data within a computer’s memory. They form the backbone of effective software development, enabling efficient data management to facilitate easy access, modification, and maintenance. Unlike file organization, which arranges data on disk storage, or data warehousing and databases, which are designed for large-scale data storage and retrieval across multiple platforms, data structures are primarily concerned with the optimization of performance and efficiency for specific algorithmic requirements in real-time processing environments. The design and selection of data structures are critical, focusing on leveraging the characteristics of memory usage to enhance application performance.

An **algorithm** is a finite sequence of well-defined, computer-implementable instructions, typically used to solve a class of problems or to perform a computation. Algorithms are essential for specifying how tasks are executed and in what order. They take one or more inputs, process them through a series of steps, and produce an output or a solution to the problem.

### 1.1.2 Interplay Between Data Structures and Algorithms

Data structures are the building blocks of algorithms, and the choice of a data structure can significantly impact the performance of an algorithm. In some cases, using the wrong data structure can make an algorithm unusable.

The relationship between data structures and algorithms can be likened to a “well-oiled machine”: *data structures* provide the framework or the infrastructure, much like the gears and cogs in a machine, while *algorithms* act like the engine that drives these components to solve problems efficiently (see Figure [1.1](#623387_1_En_1_Chapter.xhtml#Fig1)). This synergy ensures that the overall system (or the solution developed) operates smoothly and effectively, maximizing performance and minimizing resource usage.

**Illustrating the Relationship**

*Imagine a scenario where workers (representing data structures) are tasked with organizing and storing boxes in a warehouse. Alongside, a spider handler (symbolizing an algorithm) navigates through the warehouse, solving problems and collaborating with workers to optimize the arrangement and retrieval of boxes.*

![](images/623387_1_En_1_Chapter/623387_1_En_1_Fig1_HTML.jpg)

Figure 1.1

Illustration of a spider handler (algorithm) solving problems and collaborating with workers (data structures) to efficiently organize and access data

Data structures and algorithms complement each other, with the efficacy of data handling and processing relying on their synergistic relationship.

Refer to Table [1.1](#623387_1_En_1_Chapter.xhtml#Tab1) for a side-by-side comparison of algorithms and data structures, which will help you understand their unique characteristics and how they complement each other in the realm of computing.

### 1.1.3 The Significance of Data Structures

Data structures play an indispensable role in computer science and software development, transcending simply data storage to encompass efficient organization and management of data. These structures are crucial for enabling quick data access and manipulation, thereby forming the bedrock upon which algorithms operate. This, in turn, significantly influences the performance and scalability of software solutions.

The significance of data structures manifests in three key areas:

*   **Enable Efficient Data Storage and Retrieval:** Data structures allow data to be stored in a way that enables fast retrieval. This is essential for managing and accessing information effectively.

*   **Facilitate Algorithm Design:** Efficient data structures are the foundation of many algorithms. They allow one to design and implement algorithms that perform tasks more quickly and with fewer resources.

*   **Key to Solving Complex Problems:** Many real-world problems require complex data manipulation. Effective data structures provide the tools to solve these problems efficiently.

Table 1.1

Comparison Between Algorithms and Data Structures

| **Aspect** | **Algorithm** | **Data Structure** |
| --- | --- | --- |
| Definition | A step-by-step procedure or formula for solving a problem | A particular way of organizing and storing data in a computer so that it can be accessed and modified efficiently |
| Purpose | To outline the process of solving a specific problem or performing a computation | To efficiently manage and organize data to enhance the performance of algorithms |
| Focus | Process and steps to achieve a task or solve a problem | Organization, management, and storage of data |
| Examples | Sorting algorithms (quick sort, merge sort), search algorithms (binary search, linear search) | Arrays, linked lists, trees, hash tables, stacks, queues |
| Operations | Executed to perform a task like searching, sorting, processing information | Include operations like insertion, deletion, traversal, and accessing data |
| Performance Measure | Time complexity and space complexity (efficiency of the algorithm) | Time complexity of operations (how quickly data can be accessed or modified) |

### 1.1.4 Selecting the Appropriate Data Structure

Choosing the right data structure is a decision that can greatly influence the efficiency of your software. We will discuss the key factors to consider when selecting a data structure, ensuring you make informed decisions that enhance your application’s performance and manageability.

There are many different types of data structures, each with its strengths and weaknesses. Choosing the right data structure for a particular application requires careful consideration of the following factors:

*   **Access Patterns:** How often will the data be accessed? Will it be accessed randomly, sequentially, or both?

*   **Insertion and Deletion Frequency:** How often will new elements be added to the data structure? How often will elements be removed?

*   **Memory Constraints:** How much memory is available to store the data?

*   **Performance Requirements:** How important are fast access times? How important is it to have efficient insertion and deletion operations?

Understanding these considerations helps in developing software that is both efficient and effective, capable of solving complex problems with optimal resource utilization. Once a data structure is chosen, its implementation should be both efficient and easy to understand.

## 1.2 Types of Data Structures

Data structures are essential for organizing, managing, and storing data in a computer. They are categorized into primitive and composite types, each serving specific computational purposes.

As you can see in Figure [1.2](#623387_1_En_1_Chapter.xhtml#Fig2), data structures are divided based on their complexity and the operations they support, ranging from simple primitive types to more complex composite structures.

Data structures can be categorized into several types depending on their characteristics and functionality. Below is a detailed examination of these types.

![](images/623387_1_En_1_Chapter/623387_1_En_1_Fig2_HTML.jpg)

Figure 1.2

Types of data structures

**Primitive Data Structures**

In programming, you’ll frequently encounter basic types essential for handling data. To give you a clear picture of these types, I’ve detailed them in Table [1.2](#623387_1_En_1_Chapter.xhtml#Tab2), which includes examples to illustrate their practical applications.

Table 1.2

Examples of Primitive Data Structures in C++

| **Type** | **Use** | **Example** |
| --- | --- | --- |
| Integer | For whole numbers | `int age = 30` |
| Float | For single-precision floating numbers | `float temperature = 26.3f` |
| Double | For double-precision floating numbers | `double balance = 98765.43` |
| Char | For character representation | `char initial = ’A’` |
| Boolean | For true or false values | `bool isFullTime = true` |
| Pointer | For memory address referencing | `int* ptr = &age` |

As you can see in Table [1.2](#623387_1_En_1_Chapter.xhtml#Tab2), primitive data structures are the building blocks of data handling in programming, with each serving a specific and essential function in software development.

**Composite Data Structures**

Composite or non-primitive data structures build on the basics to enable more complex and efficient data organization. These structures can be broadly classified by their organization style:

*   **Linear:** Data elements are stored in a sequential manner, facilitating ordered access. Common examples are arrays, stacks, queues, and linked lists.

*   **Nonlinear:** Data elements are structured in a nonsequential arrangement, often to reflect hierarchical or interconnected relationships. This category includes trees, graphs, and sets.

Understanding the diverse types and functionalities of data structures allows you as a developer to choose the most suitable options to effectively address specific computational challenges and optimize the performance of applications.

## 1.3 Fundamentals of Algorithms

In this section, I will guide you through the realm of algorithms, differentiating between straightforward programming challenges and complex algorithmic problems. We’ll explore various algorithm design strategies and delve into common types of algorithmic problems that you might encounter.

### 1.3.1 Distinguishing Programming and Algorithmic Problems

Let’s begin by understanding the key differences between simple programming tasks and more complex algorithmic problems.

**Simple Programming Problems**

Simple programming tasks are often characterized by

*   **Ease of Implementation:** Solutions are usually straightforward, requiring basic programming skills.

*   **Direct Approach:** Problems can often be solved through a linear process or direct methods without the need for complex algorithms.

*   **Limited Optimization:** These problems typically have a clear solution path, leaving little scope for significant performance improvements.

*Examples:*

*   A script to calculate the sum of two numbers.

*   A script to convert temperature from Celsius to Fahrenheit.

*   Using a loop, print the first ten natural numbers.

**Algorithmic Problems**

In contrast, algorithmic problems require a more in-depth approach:

*   **Complex Solution Paths:** Finding a solution requires abstract thinking and strategic planning, often without a clear-cut path.

*   **Execution Challenges:** Implementing solutions to these problems can be complex and requires advanced algorithmic strategies to optimize performance.

*   **Optimization Opportunities:** There is a significant scope to improve solutions, enhance efficiency, and reduce resource consumption.

*   **Algorithm Development:** Such problems may necessitate the development of bespoke algorithms or the innovative adaptation of existing ones.

*   **Efficiency Analysis:** A key element is the evaluation and enhancement of the algorithm’s efficiency to guarantee its scalability and performance.

*Examples:*

*   Design an algorithm to sort a large dataset efficiently.

*   Find the shortest path in a graph, such as querying the quickest route between two cities.

Given the importance of each difference, you can use the best method for such a problem, whether a simple programming task or a complex algorithmic challenge.

### 1.3.2 Algorithm Design Strategies

Developing effective algorithms is essential to solving challenging problems. Here are some of the basic strategies:

*   **Brute Force:** Finding the best solution to the problem by testing all possible solutions

*   **Divide and Conquer:** Breaking down the original problem into smaller subproblems until they can be solved, then merging the solutions

*   **Greedy Method:** Choosing the best choice available at each step, aiming to find the best or a near-optimal solution

*   **Dynamic Programming:** Solving overlapping subproblems once and reusing their solutions

*   **Iterative Enhancement:** Gradually improving an available solution through repeated changes

*   **Backtracking:** Exploring all potential solutions systematically and discarding paths that fail to meet the criteria

*   **Branch and Bound:** Systematically exploring subproblems to find the optimal solution while pruning non-promising paths

*   **Randomized Algorithms:** Using randomness in decision-making to simplify and speed up complex problems

*   **Heuristic Algorithms:** Employing practical methods that may not guarantee an optimal solution but provide acceptable outcomes

These strategies are not stand-alone and can be combined to create efficient algorithms for solving complex computational problems. For example, dynamic programming can complement divide and conquer techniques, or heuristics can be used to improve greedy methods.

When choosing an algorithm design strategy, several factors should be considered:

*   **Problem Nature:** The inherent characteristics and constraints of the problem

*   **Solution Requirements:** The desired accuracy and optimality of the solution

*   **Computational Resources:** The available time and memory for executing the algorithm

*   **Scalability:** The algorithm’s ability to handle increasing input sizes efficiently

*   **Ease of Implementation:** The complexity of implementing the algorithm and the possibility of errors

By carefully evaluating these factors, you can choose the strategy or combination of strategies that is most appropriate to effectively meet the computational challenge at hand.

### 1.3.3 Common Algorithmic Problem Types

An understanding of different algorithmic problems is crucial for applying the appropriate algorithmic strategy. Here are some common types:

*   **Sorting:** Organizing data in a specified order, such as numerical or alphabetical

*   **Searching:** Identifying the existence or position of an element within a data structure

*   **String Manipulation:** Performing operations on strings, such as matching, searching, and transformation

*   **Graph Theory:** Solving problems involving nodes and the connections between them

*   **Combinatorial Logic:** Dealing with the selection and arrangement of items from a set based on specified rules

*   **Geometrical Computation:** Addressing issues related to spatial figures, measurements, and properties

*   **Numerical Analysis:** Engaging in methods and operations involving numerical calculations

## 1.4 Analyzing Algorithm Efficiency

In this section, I will introduce you to the concept of algorithm analysis, where we delve into understanding how algorithms perform in terms of resource usage, specifically time and space. Let’s explore how to evaluate and choose the most efficient algorithm for a given problem.

### 1.4.1 Understanding Algorithm Analysis

**Algorithm analysis** is the process of evaluating algorithms based on their resource consumption, focusing on time and space requirements. The goal here is to select the most efficient algorithm for our needs, ensuring optimal performance in our applications.

### 1.4.2 Evaluating Algorithms

When we talk about evaluating an algorithm, two primary aspects come into play:

1.  **Time Efficiency:** This refers to how quickly an algorithm can solve the given problem.

2.  **Space Efficiency:** This concerns the amount of memory required by the algorithm to execute.

Beyond performance, we also look into potential for enhancement:

1.  **Lower Bounds:** What are the theoretical limitations on an algorithm’s efficiency for this problem?

2.  **Optimality:** Is there a possibility to devise an algorithm that surpasses current time and space efficiencies?

### 1.4.3 Analyzing Time Efficiency

In our journey to understand algorithms, it’s crucial to delve into how time efficiency is evaluated. Let me guide you through this process, focusing on the basic operations and their impact on the algorithm’s running time.

**Calculating Running Time**

The running time *T*(*n*) of a program that implements an algorithm can be estimated using the formula:

![$$\displaystyle \begin{aligned} {} T(n) \approx c_{op} \times C(n) \end{aligned} $$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_Equ1.png)

(1.1)

Here’s what each term in Equation [1.1](#623387_1_En_1_Chapter.xhtml#Equ1) represents:

*   *c*[*op*]: The time taken by the basic operation of the algorithm

*   *C*(*n*): The count of how often this basic operation is executed for an input size *n*

This calculation is pivotal as it helps us understand the time it takes for an algorithm to run and allows us to gauge its efficiency effectively.

### 1.4.4 Understanding Growth Orders

Growth order is a framework that helps us articulate how an algorithm’s time complexity escalates with increasing input size. It’s about comprehending the scalability of algorithms and their behaviors in extensive problem contexts.

Key considerations in growth order include

*   The scalability of algorithm performance on enhanced hardware or with larger input sizes

*   The implications of increasing the problem size on the algorithm’s execution time

Recognizing these factors is essential in identifying the primary elements that influence algorithm efficiency, which is crucial for real-world applications.

### 1.4.5 Evaluating Algorithm Performance

To gain a well-rounded understanding of an algorithm’s performance, we explore it under different conditions:

*   **Worst-Case** (*C*[*worst*](*n*)): This scenario assesses the maximum resource usage across all possible inputs of size *n*.

*   **Best-Case** (*C*[*best*](*n*)): Conversely, this scenario evaluates the minimum resource usage for any input of size *n*.

*   **Average-Case** (*C*[*avg*](*n*)): This considers the expected resource usage across a spectrum of inputs of size *n*.

These perspectives offer a comprehensive view of an algorithm’s efficiency and are instrumental in crafting robust and scalable algorithmic solutions.

### 1.4.6 Asymptotic Growth Orders

We use asymptotic notations such as *O*(*g*(*n*)), *Θ*(*g*(*n*)), and *Ω*(*g*(*n*)) to generalize the growth patterns of algorithms, focusing on the leading factors that affect their scalability with large inputs. These notations are indispensable for contrasting different algorithms and understanding their relative efficiencies.

**Asymptotic Efficiency Classes**

The concept of asymptotic efficiency classes categorizes algorithms based on their growth behavior, shedding light on their scalability. Table [1.3](#623387_1_En_1_Chapter.xhtml#Tab3) outlines these classes, offering a glance at how different algorithms perform as their input size expands.

Table 1.3

Summary of Asymptotic Efficiency Classes

| **Class** | **Name** | **Examples** |
| --- | --- | --- |
| 1 | Constant | Operations with fixed execution time |
| ![$$\log n$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq1.png) | Logarithmic | Searching in a sorted array |
| *n* | Linear | Traversing an array or list |
| ![$$n \log n$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq2.png) | Linearithmic | Merge sort or heap sort |
| *n*² | Quadratic | Nested loops on two-dimensional array |
| *n*³ | Cubic | Nested loops on three-dimensional array |
| 2^(*n*) | Exponential | Solving subsets or combinations |
| *n*! | Factorial | Determining all permutations |

In essence, understanding the asymptotic growth orders and efficiency classes is crucial for predicting how an algorithm will perform, especially as we deal with increasingly large datasets or complex problem domains.

## 1.5 Summary

In this chapter, I introduced you to the basics of data structures and algorithms, crucial for building efficient software. We explored what data structures are and how they help in organizing data, alongside the concept of algorithms as processes for solving problems.

The relationship between data structures and algorithms was highlighted, showing how the choice of data structure can affect the efficiency of an algorithm. We looked at different types of problems and how various algorithmic approaches address them, setting the foundation for more advanced topics to come.

We also touched on the importance of algorithm analysis and different strategies used in algorithm design, preparing you for deeper discussions in the following chapters. Moving forward to the next chapter, we will delve into the foundations of data structure design. You will uncover the principles guiding the design of robust and efficient data structures, such as modularity, encapsulation, and abstraction.

**Problems**

**Discussion**

**Understanding Data Structures and Algorithms**

1.  Define an algorithm and explain its key characteristics. Provide an example of a real-world problem that can be solved using an algorithm.

2.  Distinguish between simple programming problems and algorithm problems. Describe the characteristics of each and give an example of a problem for each category.

3.  Discuss the importance of recognizing the distinctions between simple programming problems and algorithm problems when approaching problem solving. How can understanding these distinctions improve problem-solving strategies?

4.  Categorize the following problems into the appropriate problem types:
    *   Sorting a list of names

    *   Finding the shortest path in a network

    *   Checking if a given string is a palindrome

    *   Determining the prime factors of a number

    Justify your categorization.

**Analyzing Algorithm Efficiency**

1.  What is the primary objective of algorithm analysis, and why is it essential in the field of computer science?

2.  Explain the distinction between time efficiency and space efficiency in algorithm analysis. Provide examples to illustrate each concept.

3.  Describe the importance of lower bounds and optimality in algorithm analysis. How do they relate to evaluating algorithm performance?

4.  What are the two main approaches to evaluating algorithms and how do they differ? Provide scenarios in which each approach is particularly useful.

5.  Arrange the following classes of algorithms in ascending order of their growth rates, from the lowest growth rate to the highest:
    *   ![$$O(\sqrt {n})$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq3.png)

    *   *O*(*n*)

    *   *O*(2*n*)

    *   *O*(*n*²)

    *   ![$$O(\log n)$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq4.png)

    *   ![$$O(n\log n)$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq5.png)

    *   *O*(2^(*n*))

**Multiple Choice Questions**

1.  Which of the following data structures is linear?
    1.  Tree

    2.  Graph

    3.  Stack

    4.  Set

2.  What is the purpose of the Big-O notation in algorithm analysis?
    1.  To represent the best-case scenario

    2.  To indicate the exact running time of an algorithm

    3.  To describe the upper bound on the growth rate of an algorithm

    4.  To measure the space complexity of an algorithm

3.  In the context of algorithm efficiency, what does *O*(*N*²) represent?
    1.  Linear time complexity

    2.  Quadratic time complexity

    3.  Logarithmic time complexity

    4.  Constant time complexity

4.  In the context of algorithmic complexity, what does “space complexity” refer to?
    1.  The amount of memory an algorithm uses

    2.  The number of operations an algorithm performs

    3.  The time it takes for an algorithm to execute

    4.  The size of the input data

5.  Which of the following is an example of an algorithm with exponential time complexity?
    1.  *O*(*N*²)

    2.  *O*(2^(*N*))

    3.  ![$$O(\log N)$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq6.png)

    4.  ![$$O(N \log N)$$](images/623387_1_En_1_Chapter/623387_1_En_1_Chapter_TeX_IEq7.png)

6.  What is the primary purpose of analyzing the time complexity of algorithms?
    1.  To determine the amount of memory used by an algorithm

    2.  To compare the performance of different algorithms

    3.  To measure the speed of an algorithm on a specific machine

    4.  To identify the best-case scenario for an algorithm’s execution time

7.  What is the significance of algorithm analysis in the context of data structures?
    1.  To design algorithms for data manipulation

    2.  To evaluate the efficiency of algorithms in terms of time and space

    3.  To implement data structures in a programming language

    4.  To analyze the theoretical properties of data structures

8.  What does “order of growth” refer to in the analysis of algorithm efficiency?
    1.  The actual running time of an algorithm

    2.  The space complexity of an algorithm

    3.  The rate at which the algorithm’s performance grows with input size

    4.  The number of operations performed by the algorithm

9.  In the context of algorithm efficiency analysis, what do best-case, average-case, and worst-case scenarios represent?
    1.  Different types of algorithms

    2.  Different input scenarios that affect algorithm performance

    3.  Various stages of algorithm execution

    4.  Different measures of space complexity

10.  Why is the understanding of asymptotic order of growth important in algorithm analysis?
    1.  To measure the actual running time of an algorithm

    2.  To compare the efficiency of different algorithms

    3.  To focus on the dominant term that determines algorithm performance with large inputs

    4.  To analyze the best-case scenario of algorithm execution

11.  What is the primary importance of data structures in computer science?
    1.  To determine the time complexity of algorithms

    2.  To analyze the space efficiency of algorithms

    3.  To organize and manage data for efficient access and modification

    4.  To evaluate the worst-case scenario of algorithm execution

12.  What is the primary purpose of theoretical analysis of time efficiency in algorithm design?
    1.  To determine the best-case scenario

    2.  To evaluate the worst-case scenario

    3.  To understand the mathematical properties of algorithm performance

    4.  To analyze the time complexity under different input scenarios

13.  When analyzing the order of growth in algorithm efficiency, why is it important to consider the asymptotic order of growth rather than the exact running time?
    1.  Asymptotic analysis provides a more accurate representation of real-world performance.

    2.  Asymptotic analysis focuses on the dominant term that determines performance with large inputs.

    3.  Exact running time is difficult to calculate in most cases.

    4.  Exact running time is only relevant for small input sizes.

14.  In the context of data structures, why is understanding the best-case, average-case, and worst-case scenarios important for algorithm analysis?
    1.  To identify the most common use case for the data structure

    2.  To analyze the time and space complexity of algorithms under different conditions

    3.  To determine the types of data structures suitable for a specific problem

    4.  To evaluate the speed of data structure operations in a controlled environment

# 2. Primary Building Blocks

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figa_HTML.png)

**Objectives**

In this chapter, I will guide you through the foundational principles of data structure design and the essential interfaces that facilitate efficient and effective data management. Here are the key objectives we aim to achieve:

*   **Explore Design Principles:** Understand the core principles of software design, such as modularity, encapsulation, and abstraction, and their impact on data structure development.

*   **Discover Data Structure Interfaces:** Learn about the significance of interfaces in data structures, focusing on how they abstract the functionality and provide a blueprint for implementation.

*   **Implement Core Interfaces:** Delve into the `IList` and `ISet` interfaces, understanding their operations, usage, and how they enforce a structured approach to data management.

*   **Advanced Structure Interfaces:** Investigate the `ITree` interface, exploring how trees organize and manage hierarchical data efficiently.

By the end of this chapter, you should have a comprehensive understanding of the principles that guide the design of efficient data structures and the interfaces that form the backbone of these structures.

## 2.1 Principles of Software Design

In software development, design principles are fundamental to constructing robust, maintainable, and scalable systems. These guidelines shape the architectural and operational framework, ensuring the software’s functionality, efficiency, and adaptability:

*   **Cohesion and Coupling:** I emphasize designing with high cohesion within components and loose coupling between them to simplify management and enhance scalability.

*   **Abstraction and Encapsulation:** Abstraction reduces complexity by revealing only the necessary operations, while encapsulation safeguards the internal state of components, thus promoting integrity and security.

*   **Separation of Concerns:** By decomposing the system into distinct, functional sections, complexity is reduced, enabling focused improvement and clearer understanding of each part.

*   **Design Patterns:** Utilizing established design patterns offers efficient solutions to common design challenges, providing structured templates for system architecture.

These principles are essential for developing software that is not only functional but also efficient and manageable over time.

The development of an efficient data structure library relies on a solid grasp of object-oriented programming (OOP) concepts. OOP provides a robust framework, emphasizing code reusability, maintainability, and scalability – qualities particularly advantageous in the realm of data structures where functions often share commonalities.

## 2.2 Data Structure Interfaces

Data structure interfaces define standardized operations across various data structures, bridging the gap between a data structure’s capabilities and an algorithm’s requirements:

*   **Consistency:** Interfaces guarantee uniform access and manipulation across different data structures, enhancing system coherence.

*   **Interoperability:** By enabling various data structures to be used interchangeably, interfaces promote flexibility in algorithm design.

### 2.2.1 Benefits of Using Interfaces

Employing interfaces in data structure design offers significant benefits:

*   **Abstraction:** Interfaces separate operational definitions from their implementations, focusing on available operations rather than their internal mechanics.

*   **Reusability:** Through interface standardization, various implementations of the same data structure can be interchanged seamlessly, simplifying code adaptation and enhancement.

*   **Testability:** Defined interfaces facilitate straightforward testing by enabling the creation of tests that specifically target the operations of the interface.

Interfaces play a key role in the development of extensible and maintainable software architectures, streamlining the management, testing, and evolution of data structures.

### 2.2.2 Interface vs. Implementation

In the context of data structures, understanding the roles of interfaces is crucial. Distinguishing between interface and implementation is key in software design:

*   The **interface** acts as a contract outlining accessible operations, dictating how the functionalities of a data structure or component are presented and used within the system.

*   The **implementation** involves the specific logic and data management that execute these operations, adaptable without impacting the predefined interface.

This distinction significantly enhances the software’s adaptability and maintainability, allowing for modifications in the implementation without disrupting the system’s interface interactions.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig1_HTML.jpg)

Figure 2.1

Illustration of different worker characters in a store, each organizing boxes in unique ways, representing the concept of data storage interfaces (how data should be stored) and implementations (the actual method of storing). This analogy helps to understand that while the interface (the storage requirement) remains constant, the implementation (how the workers store the boxes) can vary

As illustrated in Figure [2.1](#623387_1_En_2_Chapter.xhtml#Fig1), the workers depict various implementation strategies of a storage interface. Each worker handles the boxes differently, symbolizing the flexibility in implementing the data storage methods while adhering to the specified storage interface. This reflects the principle that different implementations can fulfill the requirements of a single interface, highlighting the separation between what needs to be done and how it can be done.

### 2.2.3 Interface Example

To deepen our understanding of interfaces, let us explore the `IExecuter` interface, which represents a task execution contract:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaaa_HTML.png)

This interface requires an `execute()` method, embodying a single responsibility: to execute an action.

**Interface and Virtual Functions** The use of the `virtual` keyword in C++ signifies that the method `execute()` is meant to be overridden in derived classes. This is a fundamental aspect of interfaces in C++: they define a set of virtual functions without providing their implementations.

**Pure Virtual Functions**

A function declared as `virtual ... = 0` is known as a *pure virtual function*. This declaration makes the class abstract, meaning that it cannot be instantiated directly. In our `IExecuter` interface, the `execute()` method is a pure virtual function, indicating that any concrete class that implements this interface must provide its own implementation of the `execute()` method.

Now, let us examine how different classes can implement this interface to fulfill specific roles. When classes like `LogExecuter` and `CalExecuter` implement the `IExecuter` interface, they provide specific behaviors for the `execute()` method, tailored to their respective functionalities:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaab_HTML.png)

The `IExecuter` interface and its implementations by classes like `LogExecuter` and `CalExecuter` demonstrate the practical application of interfaces, virtual functions, and pure virtual functions in C++. This architecture facilitates polymorphic behavior and abstraction, which are cornerstones of effective object-oriented design and software engineering principles.

## 2.3 Templates

In this section, we will explore the concept of templates in C++, a fundamental feature that facilitates generic programming. Templates allow you to define functions and classes with placeholder types, making it possible to create flexible and reusable data structures and algorithms. This section will cover the basics of templates, their role in type abstraction, and their benefits in software design.

### 2.3.1 Templates and Type Abstraction

Templates in C++ provide a mechanism for type abstraction, allowing the creation of generic and reusable code components. This feature aligns with the principle of abstraction in software design, as it lets you define a template for a data structure or algorithm without specifying the exact data type. This abstraction leads to several important capabilities, which can be utilized in different ways:

*   **Generic Data Structures:** With templates, you can design data structures that are type independent, such as lists, trees, and graphs, which can then be instantiated with any data type.

*   **Compile-Time Polymorphism:** Templates enable compile-time polymorphism, allowing functions and classes to operate with different data types without sacrificing performance.

The use of templates directly contributes to the reusability and flexibility of code, key aspects of efficient software design:

*   **Code Reusability:** Templates allow for the writing of a single generic code segment that can be reused with different data types, reducing code duplication and errors.

*   **Design Flexibility:** They provide the flexibility to create data structures and algorithms that can be adapted to various needs and data types without changing the underlying codebase.

### 2.3.2 Template Usage in Practical Scenarios

Templates are not just theoretical constructs; they have practical applications in everyday programming tasks. For instance, consider a generic function to swap two values:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaac_HTML.png)

This `Swap` function exemplifies how templates can be used to create flexible and reusable code segments that can operate on a wide range of data types.

Consider a generic C++ template for a simple Node class, which is a building block for many data structures like linked lists and trees:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaad_HTML.png)

This `Node` class uses templates to allow for storage of any data type, making it a versatile component in various data structures. Here, `T` represents the data type stored in each node, and `next` points to the subsequent node in the structure, illustrating a basic linked list node.

Templates, as demonstrated in the `Node` class, provide the flexibility to work with different data types, facilitating the creation of generic and reusable data structures. They embody the concept of type abstraction and compile-time polymorphism, essential for efficient and scalable software design.

### 2.3.3 Templates in Interface Design

In the context of data structure interfaces, C++ templates play a crucial role in defining flexible and robust interfaces. Specifically, templates offer the following benefits:

*   **Interface Standardization:** Templates contribute to the standardization of interfaces, enabling the consistent definition of operations across diverse data structures.

*   **Efficient Implementation:** By facilitating type-safe implementations at compile time, templates help in creating efficient and error-free data structures.

### 2.3.4 Considerations and Best Practices

While leveraging the power of templates, it is vital to follow best practices to maximize their benefits and minimize potential drawbacks, such as

*   Avoid overengineering: Use templates judiciously to keep the codebase simple and maintainable.

*   Optimize for readability and maintenance: Ensure that template use does not obscure the code’s logic and intent.

Some best practices include

*   Use templates only when necessary, and prefer non-template versions for simple cases.

*   Keep template implementations concise and well documented.

*   Consider the impact of templates on compile time and executable size, especially in large projects.

## 2.4 Core Data Structure and Interfaces

In this section, we explore the foundational interfaces that define the operations of core data structures, such as Lists and Sets, which are essential in computer science and software development.

### 2.4.1 List Data Structure

Before delving into the specifics of the `IList` interface, it is essential to comprehend the List as a fundamental data structure in computer science. A List is an ordered collection of elements, where each element can be accessed and manipulated based on its position within the collection.

Lists are characterized by the following properties:

*   **Ordered Collection:** The elements in a List are arranged in a specific sequence, allowing for ordered data manipulation and retrieval.

*   **Dynamic Size:** Lists are dynamic and can grow or shrink, accommodating the addition and removal of elements.

*   **Element Access:** Lists provide the ability to access, insert, and remove elements at specific positions, facilitating versatile data management.

Understanding these characteristics of Lists lays the foundation for exploring how they are represented and managed through interfaces in software development.

Figure [2.2](#623387_1_En_2_Chapter.xhtml#Fig2) depicts the conceptual model of a List, illustrating how elements are indexed and arranged.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig2_HTML.jpg)

Figure 2.2

Conceptual illustration of a List: a sequence indexed by 0, 1, 2, …, `n`− 1

#### List Interface: `IList`

The `IList` abstract template class represents a list of elements of type `T`. It provides a set of abstract member functions for accessing, modifying, and managing the elements of the list. The concrete subclasses of `IList` must implement these abstract member functions to provide the actual implementation of the list operations.

In Figure [2.3](#623387_1_En_2_Chapter.xhtml#Fig3), we unravel the `IList` interface further, demonstrating fundamental operations such as `topFront`, `topBack`, `pushFront`, `pushBack`, `popFront`, `popBack`, `insertAt`, and `removeAt`.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig3_HTML.jpg)

Figure 2.3

Operational visualization of an `IList`, highlighting essential methods

The code block below defines the `IList` interface template:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaae_HTML.png)

The class has the following abstract member functions:

*   `getSize()`: Retrieves the number of elements currently stored in the list

*   `isEmpty()`: Returns `true` if the list is empty and `false` otherwise

*   `clear()`: Removes all elements from the list and resets its size to zero

*   `print()`: Prints the elements of the list

*   `get(size_t index)`: Returns the element at the specified position in the list

*   `set(size_t index, const T item)`: Sets the value of the element at the specified position to the specified element

*   `operator[](size_t index)`: Returns a reference to the element at the specified index

*   `indexOf(const T item)`: Returns the position of the first occurrence of the specified element in the list or –1 if the element is not present

*   `insertAt(size_t index, const T item)`: Inserts the specified element into the list at the specified position

*   `removeAt(size_t index)`: Removes the element at the specified position from the list

*   `pushFront(const T item)`: Adds the specified element to the front of the list

*   `pushBack(const T item)`: Adds the specified element to the end of the list

*   `popFront()`: Removes and returns the element from the front of the list

*   `popBack()`: Removes and returns the element from the end of the list

*   `topFront()`: Returns the element at the front of the list without removing it

*   `topBack()`: Returns the element at the back of the list without removing it

Figure [2.4](#623387_1_En_2_Chapter.xhtml#Fig4) is a UML class diagram that presents the relationship and structure of the `IList` interface.

The `IList` interface provides a comprehensive set of operations for managing lists, enabling developers to build various data structures and algorithms with ease. Concrete subclasses of `IList` can specialize the interface to suit specific needs while adhering to the fundamental principles of ordered list management.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig4_HTML.jpg)

Figure 2.4

The `IList` UML class diagram showing the interface’s blueprint

### 2.4.2 Sets Data Structure

Sets, in computer science, represent a collection of unique elements, where each element occurs only once. Unlike arrays or lists where order and element duplication are significant, Sets focus on the presence or absence of values, making them ideal for operations involving uniqueness and membership determination.

Characteristics of Sets include

*   **Uniqueness:** Sets do not allow duplicate elements, ensuring that each element in the set is distinct.

*   **Unordered:** The elements in a set do not have a defined order, which differentiates sets from sequence-based data structures like arrays or lists.

*   **Efficient Membership Checking:** Sets provide efficient operations to check whether an element is present, making them ideal for applications like data deduplication, membership testing, and set-based operations (union, intersection, difference).

Figure [2.5](#623387_1_En_2_Chapter.xhtml#Fig5) provides an illustration of key operations on an `ISet`, showcasing operations such as `add` and `remove`.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig5_HTML.jpg)

Figure 2.5

Key operations on a Set, illustrating the process of adding and removing elements

#### Sets Interface: `ISet`

The `ISet` interface abstracts the functionality of a mathematical set into a series of operations that can be performed on any set data structure.

This interface defines the essential operations for managing a set, including adding and removing elements, checking for their existence, and determining the set’s size.

The `ISet` interface provides a concise set of operations for managing unordered sets, enabling developers to implement and utilize various algorithms and data structures efficiently.

**Essential Operations**

The `ISet` interface mandates the implementation of fundamental set operations, facilitating the essential characteristics of Sets:

*   **Addition and Removal:** These operations modify the Set’s contents, adhering to the uniqueness property.

*   **Membership Testing:** Determines if an element is part of the Set, enabling efficient lookup.

*   **Size and Clear:** Provide information about the Set’s size and allow for resetting its contents.

The code block below defines the `ISet` interface template, laying out the contractual methods that a concrete set implementation must fulfill:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaaf_HTML.png)

Outlined below are the core operations defined in the `ISet` interface:

*   `getSize()`: Retrieves the number of elements currently stored in the set

*   `isEmpty()`: Returns `true` if the set is empty and `false` otherwise

*   `clear()`: Removes all elements from the set and resets its size to zero

*   `print()`: Prints the elements of the set

*   `add(x)`: Adds the element *x* to the set if not already present. Returns `true` if *x* was added to the set and `false` otherwise

*   `remove(x)`: Removes the element *x* from the set. Returns `true` if *x* was removed from the set and `false` otherwise

*   `contains(x)`: Asserts the presence or absence of the element *x* in the set

Complementing the operational definitions, Figure [2.6](#623387_1_En_2_Chapter.xhtml#Fig6) presents the `ISet` UML class diagram, which encapsulates the interface’s structure and provides insights into its integration with implementing classes.

## 2.5 Advanced Data Structure Interfaces

After exploring the core interfaces, we delve into more complex data structures, focusing on hierarchical and linked structures.

### 2.5.1 Tree Data Structure

Trees are a fundamental data structure in computer science, used to represent hierarchical relationships and structures. Trees are essential in representing hierarchical data, such as file systems, organizational structures, and decision processes. Unlike arrays and linked lists, which are linear, trees are hierarchical and branch out in multiple directions. A tree consists of nodes connected by edges, and it has a unique starting node called the root.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig6_HTML.jpg)

Figure 2.6

The `ISet` UML class diagram showing the interface’s blueprint

As illustrated in Figure [2.7](#623387_1_En_2_Chapter.xhtml#Fig7), a typical tree structure consists of several key components such as the root, nodes, edges, and leaves.

Understanding these fundamental aspects of Trees is vital for comprehending their role in organizing and storing data in a hierarchical manner.

#### Tree Terminology

Characteristics of Trees include

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq1_HTML.gif)**:** The fundamental unit of a tree, containing data and links to other nodes

*   **Edge:** The connection between two nodes

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq2_HTML.gif)**:** The topmost node of a tree, with no parent

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq3_HTML.gif)**:** A node with no children

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq4_HTML.gif)**:** The length of the path from the root to the node

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq5_HTML.gif)**:** The length of the longest path from the node to a leaf

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq6_HTML.gif)**:** A tree formed by a node and all its descendants

*   ![](images/623387_1_En_2_Chapter/623387_1_En_2_IEq7_HTML.gif)**:** A node with at least one child

#### Types of Trees

Trees come in various forms, each serving specific purposes in computer science:

*   **General Trees:** Trees where nodes can have any number of children, useful in representing non-binary hierarchical structures

*   **Binary Trees:** Trees where each node has at most two children, commonly used in sorting and searching algorithms

*   **Balanced Trees:** Trees that maintain a low height even as they grow, critical to optimizing search operations in large datasets

*   **Binary Search Trees:** A specialized binary tree in which nodes are organized in an ordered manner, facilitating efficient searching, insertion, and deletion

*   **AVL Trees, Red-Black Trees:** Examples of self-balancing binary search trees, ensuring that the tree remains efficient for operations regardless of the data inserted

*   **Other Tree Types:** Additional types such as Trie, Segment Tree, or B-tree, each having unique characteristics and applications

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig7_HTML.jpg)

Figure 2.7

Illustration of tree structure and terminology

#### Tree Interface: `ITree`

The `ITree` interface abstracts the concept of a tree into a series of operations that can be performed on any tree data structure, ensuring a standardized way of interacting with and managing hierarchical data.

This interface defines essential operations for tree manipulation, including node addition and removal, tree traversal, and search functionalities.

*   **Node Addition and Removal:** Functions like `insert()` and `remove()` facilitate the dynamic structure of the tree, allowing nodes to be added or removed.

*   **Traversal Operations:** Methods such as `traverse()` enable the examination of all nodes in the tree, following specific orders like pre-order, in-order, or post-order.

*   **Search and Query:** Operations like `find()` and `getSize()` are used to locate nodes and determine the tree’s properties, respectively.

*   **Clear Operation:** The `clear()` method allows for the complete removal of all nodes from the tree, effectively resetting it.

These operations are critical for managing and interacting with tree data structures, allowing for flexible implementation while maintaining the fundamental characteristics of a tree.

Here is a template declaration for the `ITree` interface, which outlines the basic structure and essential operations of a tree:

![](images/623387_1_En_2_Chapter/623387_1_En_2_Figaag_HTML.png)

Outlined below are the core operations defined in the `ITree` interface:

*   `getRoot()`: Retrieves the root node of the tree

*   `insert(const T value)`: Inserts a node with the specified value into the tree, returning `true` if successful

*   `remove(const T value)`: Removes the node with the specified value from the tree, returning `true` if successful

*   `find(const T value)`: Searches for a node with the specified value and returns it

*   `traverse()`: Performs a traversal of the tree, such as pre-order, in-order, post-order, or level-order, and applies a function or action to each node

*   `getSize()`: Returns the total number of nodes in the tree

*   `getSize(N* node)`: Returns the number of nodes in the subtree rooted at the specified node

*   `isEmpty()`: Indicates whether the tree is empty (i.e., contains no nodes)

*   `depth(N* node)`: Calculates the depth of a specified node in the tree

*   `height()`: Determines the height of the tree, defined as the length of the longest path from the root to a leaf

*   `height(N* node)`: Determines the height of the specified node

*   `clear()`: Removes all nodes from the tree, effectively resetting it to an empty state

Complementing the operational definitions, Figure [2.8](#623387_1_En_2_Chapter.xhtml#Fig8) presents the `ITree` UML class diagram.

In this interface, `Node<T>` represents a generic node in the tree, which contains data of type `T`. The `ITree` interface provides a foundation for implementing various types of tree, such as binary trees, AVL trees, or B-trees, offering a standardized approach to tree operations and management.

## 2.6 Summary

In this chapter, we explored the foundational principles of data structure design, beginning with essential software design principles and progressing to the details of data structure interfaces. We highlighted the importance of templates in C++ for crafting generic and reusable components, enabling the development of flexible data structures such as lists and sets.

We examined the core data structure interfaces, focusing on the mechanics and applications of `IList` and `ISet`. This was followed by a discussion on advanced data structure interfaces, particularly the `ITree` interface, which underscored the dynamic nature of hierarchical data management.

![](images/623387_1_En_2_Chapter/623387_1_En_2_Fig8_HTML.jpg)

Figure 2.8

The `ITree` UML class diagram showing the interface’s blueprint

By encapsulating the principles, interfaces, and practical implementations of data structures, this chapter lays the groundwork for a more detailed exploration of each data structure in the subsequent chapters. This foundational knowledge equips you with the understanding needed to utilize and adapt these structures in various software design contexts.

**Problems**

**Discussion**

1.  What is the primary purpose of using data structure interfaces, and how do they contribute to software design?

2.  Explain the concept of template in C++ and discuss how it facilitates generic programming in data structure implementation.

3.  How can the principles of software design such as encapsulation and abstraction be applied in the context of data structure interfaces?

**Multiple Choice Questions**

1.  Which of the following best describes the purpose of data structure interfaces?
    1.  To provide specific implementation details of data structures

    2.  To define a set of operations that can be performed on a data structure

    3.  To increase the computational complexity of data structures

    4.  To serve as the actual storage mechanism for data elements

2.  What does the principle of abstraction in software design primarily focus on?
    1.  Removing all details from a class to make it abstract

    2.  Providing a simple interface to complex underlying structures

    3.  Encouraging direct interaction with the data structure’s internals

    4.  Ensuring that all data structures are concrete and well-defined

3.  In the context of C++ templates, what is template specialization?
    1.  Creating a unique template that cannot be reused

    2.  Adapting a generic template to serve a specific type more efficiently

    3.  Removing all templates from the code to reduce complexity

    4.  Copying the same template multiple times for different data types

4.  Which of the following is true about the `ISet` interface in data structure design?
    1.  It allows duplicate elements in the set.

    2.  It orders elements based on their insertion sequence.

    3.  It ensures that each element in the set is unique.

    4.  It only supports numeric data types.

5.  What is the primary benefit of using templates in data structure design?
    1.  To reduce the execution time of the program

    2.  To increase the size of the compiled binary

    3.  To provide type independence and reusability in code

    4.  To eliminate the need for virtual functions in classes

# 3. Arrays and Dynamic Arrays

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figa_HTML.png)

**Objectives**

In this chapter, I will guide you through the essential topics of pointers and arrays in C++. You will discover the pivotal roles these structures play in memory management and data manipulation. Here are the key objectives we will cover:

*   **Pointer Review:** I will review the fundamental concept of pointers in C++, emphasizing their importance in memory management and data manipulation.

*   **Array Features and Disadvantages:** You will learn the features of arrays as data structures and understand their advantages and disadvantages, especially in terms of memory usage and runtime performance. We will also look into their operational costs in different scenarios.

*   **Dynamic Array Operations:** I will explain the operations associated with dynamic arrays, such as insertion, deletion, and access. You will understand how dynamic arrays resize to accommodate growing data.

*   **Resize Implementation:** You will study the details of how dynamic arrays are resized, including strategies to minimize data copying and optimize the resizing process.

## 3.1 Arrays and Pointers

In this section, you will learn about **arrays** and **pointers**, two fundamental concepts in programming. **Arrays** are *ordered collections of elements of the same data type*, allowing for efficient storage and access of multiple values. **Pointers**, on the other hand, are variables that *store memory addresses* and are crucial for memory management and data manipulation.

### 3.1.1 Arrays

An **array** is a structured collection of elements, each of the same data type, allocated in a contiguous block of memory. The consistent size of elements and their sequential arrangement allow for efficient indexing and access using a simple mathematical calculation. We represent arrays visually to enhance understanding; Figure [3.1](#623387_1_En_3_Chapter.xhtml#Fig1) depicts an array’s structure, and Figure [3.2](#623387_1_En_3_Chapter.xhtml#Fig2) shows the array’s allocation in memory, particularly within a program’s stack space.

The **stack space** is a region of memory that stores temporary variables created by each function (including `main`) during program execution. In contrast, the **heap space** is used for dynamic memory allocation, where blocks of memory can be allocated and freed in an arbitrary order, offering more flexibility than the stack.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Fig1_HTML.jpg)

Figure 3.1

A simple array representation

In Figure [3.2](#623387_1_En_3_Chapter.xhtml#Fig2), you can see how an array with seven elements is placed in the stack segment of memory. The starting memory address for this array is indicated as `0x01155f`. The contiguity principle of arrays means that the subsequent elements are sequentially stored at addresses immediately following the first, facilitating rapid access and calculation of any element’s position.

#### Static Arrays

Static arrays are defined with a specific size at compile time. Heres how you can declare a static array in C++:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaaa_HTML.png)

These arrays have a fixed size and are allocated on the **stack**. They are limited by the available stack size, making them suitable for smaller-sized arrays.

#### Dynamically Allocated Arrays

Dynamically allocated arrays, on the other hand, are created at runtime and offer more flexibility in terms of memory management. Here is how you can dynamically allocate an array in C++:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Fig2_HTML.jpg)

Figure 3.2

Visualization of an array within the stack segment of program memory, starting at address `0x01155f`

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaab_HTML.png)

Unlike static arrays, dynamically allocated arrays reside on the **heap**. This allows for dynamic memory allocation and the ability to adjust the array size during the execution of the program, free from the limitations of the stack size.

### 3.1.2 Pointers to Arrays

Pointers provide a powerful way to access and manipulate arrays in C++. There are primarily two types of arrays you’ll work with:

1.  **Pointers to Stack-Based Arrays**

    Let’s start with a simple example of a pointer to a stack-based array. This approach involves declaring an array that resides on the stack and then using a pointer to access this array.

    Consider the following example where a pointer is used to access a stack-based array:

    ![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaac_HTML.png)

    The array `stackArray` and the pointer `stackArrayPointer` are both stored in the stack section of the program. The pointer holds the address of the array, as shown in Figure [3.3](#623387_1_En_3_Chapter.xhtml#Fig3).

2.  **Pointers to Heap-Based Arrays**

    We will now look into pointers to heap-based arrays, which involve dynamically allocating an array on the heap and then accessing it through a pointer.

    ![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaad_HTML.png)

    In this case, `heapArray` is a pointer to an array that is allocated on the heap using `new`. This approach is suitable for arrays whose size may need to be adjusted during runtime or that must persist beyond the lifespan of a single function.

    As shown in Figure [3.4](#623387_1_En_3_Chapter.xhtml#Fig4), the array is allocated on the heap, while the pointer that references this array is stored on the stack.

### 3.1.3 Stack vs. Heap Arrays

Let us delve into the differences between stack-based and heap-based arrays to understand their distinct characteristics and when to use each type. Table [3.1](#623387_1_En_3_Chapter.xhtml#Tab1) provides a comparison of these two array types.

This table highlights the key differences between stack-based and heap-based arrays, illustrating their strengths and limitations to help you make informed decisions in your programming projects.

#### Stack-Based Array

Stack-based arrays are stored directly in stack memory, as shown in Figure [3.3](#623387_1_En_3_Chapter.xhtml#Fig3). These arrays are particularly useful for managing local variables and function call management. They are confined to the function scope, with memory automatically managed (allocated and deallocated) as the function is called and returns. This automatic management leads to fast access times due to the stack’s nature.

#### Heap-Based Array

Conversely, heap-based arrays reside in the heap memory, as shown in Figure [3.4](#623387_1_En_3_Chapter.xhtml#Fig4). These arrays require manual management for allocation and deallocation, typically using `new` and `delete`. While they offer flexibility and the ability to extend the scope beyond a single function or block, the trade-off is a slightly slower access speed due to the overhead of dynamic allocation.

Table 3.1

Comparison Between Stack-Based and Heap-Allocated Arrays

| **Aspect** | **Stack-Based Array** | **Heap-Based Array** |
| --- | --- | --- |
| **Memory Location** | Resides on the stack, ideal for function call management and local variables | Resides on the heap, suitable for dynamic memory allocation |
| **Memory Management** | Automatically allocated and deallocated with the function’s scope | Requires explicit allocation and deallocation, typically using `new` and `delete` |
| **Scope** | Limited to the function’s scope where it is declared | Extends beyond the function’s scope, accessible throughout the program |
| **Size** | Fixed size determined at compile time | Flexible size, can be modified at runtime |
| **Access Speed** | Generally faster, due to the nature of stack allocation | May be slower due to the overhead of dynamic memory management |

### 3.1.4 Performance Analysis

In this subsection, you will learn how quickly common operations on arrays can be performed. Direct access to an array element is a straightforward operation, involving only the calculation of the element’s memory address. This is typically a single-step process, with the access time mainly dependent on how quickly the address can be calculated. Let’s look at the equation that represents this calculation in Equation [3.1](#623387_1_En_3_Chapter.xhtml#Equ1):

![$$\displaystyle \begin{aligned} {} \text{Access Address} = \text{Array Address} + (\text{Element Size} \times \text{Index}) \end{aligned} $$](images/623387_1_En_3_Chapter/623387_1_En_3_Chapter_TeX_Equ1.png)

(3.1)

Let us break down each component in Equation [3.1](#623387_1_En_3_Chapter.xhtml#Equ1):

*   **Access Address:** The memory address where the desired element is located.

*   **Array Address:** The address of the first element in the array.

*   **Element Size:** The size of each element of the array, determined by the data type. For instance, if the array is of type `int` and each `int` occupies 4 bytes, then the element size would be 4 bytes.

*   **Index:** The position of the desired element within the array, starting from 0.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Fig3_HTML.jpg)

Figure 3.3

An array allocated on the stack at address `0x01155f`, with a pointer located at address `0x025acf` referencing it. Both the array and pointer are stored within the program’s stack

This formula demonstrates that the time to access an element is primarily determined by how quickly the access address can be calculated, which is a fast and efficient process.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Fig4_HTML.jpg)

Figure 3.4

An array allocated on the heap at address `0x013a5f`, with a pointer located on the stack at address `0x025acf` storing the array’s address

#### Complexity Analysis

Let’s take a closer look at the time complexities for common array operations, which reflect their efficiency. Table [3.2](#623387_1_En_3_Chapter.xhtml#Tab2) summarizes these complexities, excluding the time it might take to resize the array.

**Insertion and Removal**

The duration to insert or remove elements within an array depends on the position of the operation. Inserting or removing elements at the beginning or in the middle requires time proportional to the number of subsequent elements to shift, denoted as *O*(*n* − *i*), where *i* is the operation’s index. This means the operation time increases with the number of elements to be moved. Conversely, inserting or removing elements at the array’s end is much quicker, occurring in constant time, represented as *O*(1).

**Modification**

Modifying an element in an array is generally a quick operation, with a constant time complexity of *O*(1), indicating that the required time remains the same regardless of the size of the array.

Table 3.2

Complexity Analysis of Common Array Operations

|   | **Insertion** | **Removal** | **Modification** |
| --- | --- | --- | --- |
| **Beginning** | *O*(*n* − *i*) | *O*(*n* − *i*) | *O*(1) |
| **End** | *O*(1) | *O*(1) | *O*(1) |
| **Middle** | *O*(*n* − *i*) | *O*(*n* − *i*) | *O*(1) |

### 3.1.5 Advantages and Limitations

Arrays offer several **advantages** that make them a preferred choice for efficient and effective data storage. The main advantages include

*   **Constant-Time Access:** Arrays allow fast access to elements, providing constant-time retrieval for any element.

*   **Efficient End Operations:** Operations like adding or removing elements at the end of an array are efficient, as they are independent of the array’s overall size.

*   **Linear-Time Arbitrary Operations:** Performing operations at arbitrary positions within an array takes linear time, proportional to the number of elements to be shifted or processed.

However, arrays also have certain **limitations** that can impact their efficiency and flexibility. The main limitations include

*   **Insertion and Removal Complexity:** Inserting or removing elements, particularly in the middle of an array, often requires shifting many elements, with the time complexity depending on the array’s size and the operation’s position.

*   **Fixed Capacity:** Arrays have a predetermined capacity. Exceeding this capacity necessitates allocating a new array and copying the existing elements, which can be resource-intensive and time-consuming.

While arrays are known for their speed and efficiency in direct access and end operations, they present challenges in insertions, deletions, and resizing. These characteristics underscore the importance of choosing the right data structure based on the specific needs of your application. In the following sections, we will explore dynamic arrays, which address some of the limitations of traditional arrays by offering flexible resizing capabilities and potentially more efficient management of insertions and deletions.

## 3.2 Dynamic Arrays

### 3.2.1 Resizable Array

One major **limitation** of static arrays is their fixed size. For example, declaring a static array with a large predetermined size might look like this:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaae_HTML.png)

While static arrays are useful, they can be impractical if the maximum needed size is unknown. A **partial solution** is the use of dynamic memory allocation:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaaf_HTML.png)

However, this approach has its own problem. You might not always know the maximum size you’ll need when allocating an array.

The solution to this problem lies in **dynamic arrays** (resizable arrays). These are arrays whose size can be adjusted dynamically based on your needs. The fundamental idea is to store a pointer to a dynamically allocated array and replace it with a newly-allocated array when needed.

### 3.2.2 Advantages and Limitations

Dynamic arrays present several benefits over static arrays, particularly regarding memory efficiency and flexibility. However, they also have their limitations.

**Advantages**

*   **Efficient Memory Usage:** Dynamic arrays allocate memory only as needed, which makes them more memory-efficient compared to static arrays, where a large amount of memory may be allocated regardless of actual usage.

*   **Adaptability:** They can resize during runtime, offering flexibility when the number of elements is unknown or variable. This ability to grow or shrink helps optimize memory usage.

*   **Constant-Time Access:** Dynamic arrays retain the benefit of constant-time access to elements, akin to static arrays, making element retrieval fast and efficient.

**Limitations**

*   **Resizing Overhead:** They may require frequent memory reallocation to grow or shrink, involving copying elements to a new array, which can be a resource-intensive operation, particularly for large arrays.

*   **Insertion and Removal Complexity:** Like static arrays, dynamic arrays can incur performance penalties for insertions and removals in the middle of the array due to the need to shift elements, affecting efficiency based on the array’s size and operation location.

In conclusion, dynamic arrays provide a flexible and memory-efficient solution for data storage when the amount of data varies. However, they introduce complexities such as resizing overhead and potential inefficiencies in mid-array insertions or removals.

### 3.2.3 Dynamic Array Implementation

Dynamic arrays are a cornerstone of efficient data handling in programming, typically implemented using pointers and allowing for memory reallocation as needed. In this section, we delve into the design of a dynamic array class, highlighting the critical methods and attributes essential for its functionality.

#### Dynamic Array Interface

For the implementation, we introduce the `DynamicArray` class, which extends the `IList`. This class is characterized by key data members essential for dynamic array operation:

*   `arr`: A pointer to the dynamically allocated storage area for the array elements

*   `capacity`: Represents the total available space in the array, indicating how many elements it can hold before needing to resize

*   `size`: Tracks the current number of elements in the array, which is inherited from the `IList` interface

Below is the interface of the `DynamicArray` class, which outlines its structure and core functionalities. The accompanying UML class diagram in Figure [3.5](#623387_1_En_3_Chapter.xhtml#Fig5) provides a visual representation of the relationship between `DynamicArray` and the `IList` interface.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaag_HTML.png)

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaah_HTML.png)

![](images/623387_1_En_3_Chapter/623387_1_En_3_Fig5_HTML.jpg)

Figure 3.5

The `DynamicArray` UML class diagram details the composition of the dynamic array class and its relationship with the `IList` interface

The `DynamicArray` comprehensively defines the essential methods and attributes for creating, manipulating, and managing dynamic arrays. The class facilitates dynamic resizing, element access, and various operations to add and remove elements.

#### Array Operations

**Accessing Elements**

The `get` function allows you to access elements in the dynamic array by index. It checks that the provided index is within a valid range and returns a reference to the element at that index.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaai_HTML.png)

The `set` function is used to modify elements in the dynamic array by providing an index and a new value. It verifies that the specified index is within bounds and then updates the element at that index with the provided value.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaaj_HTML.png)

**Accessing Elements Using** **operator[]**

You can also access and modify elements in the dynamic array using the `operator[]`.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaak_HTML.png)

Using `operator[]` provides a more concise way of getting and setting elements within the dynamic array. Make sure the index is within the valid range to avoid errors.

**Insertion and Removal**

The `insertAt` function adds an element at a specified location in the dynamic array. It checks if the array is at full capacity and resizes it if necessary. It shifts elements to make room for the new element and then assigns the new value to the specified index. Finally, it increments the array’s size.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaal_HTML.png)

The `removeAt` function deletes an element from the dynamic array based on the specified index. It verifies that the index is valid and then shifts elements to remove the selected item. If the array’s size becomes significantly smaller than its capacity, it triggers a resizing operation to optimize memory usage.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaam_HTML.png)

**Appending Elements**

The `pushBack` function adds an element to the end of the dynamic array. It first checks if the array is at full capacity and triggers a resizing operation if needed. Then, it appends the new element to the end of the array and increments the array’s size.

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaan_HTML.png)

**Note:** The following operations are easily sufficient to implement using `insertAt` and `removeAt`:

*   `pushFrontx` ⇒`insertAt0` `x`

*   `popFront` ⇒`removeAt0`

*   `pushBackx` ⇒`insertAtsize` `x`

*   `popBack` ⇒`removeAtsize1`

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaao_HTML.png)

### 3.2.4 Resizing Operation

#### Resize Rules

Dynamic arrays require resizing under specific conditions. The resizing operation is triggered by the following rules:

*   **On Add:** If the current size of the array equals its capacity, just before inserting a new element

*   **On Remove:** If the capacity of the array is greater than or equal to three times the current size of the array, right after removing an element

#### Resize Function

The resizing operation, performed by the `resize` function, ensures that the dynamic array can accommodate new elements without exceeding its capacity. The function doubles the current capacity of the array and copies the existing elements to the newly allocated memory space. Here is the code for the `resize` function:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaap_HTML.png)

The `resize` function effectively manages the capacity of the dynamic array, ensuring it can adapt to changing data storage requirements.

## 3.3 Optimization

### 3.3.1 An Optimized Copy

Optimizing dynamic arrays involves making the data shifting and copying processes more efficient. Much of the work performed by dynamic arrays, particularly during **insertAt(i,x)**, **removeAt(i)**, and **resize()** operations, revolves around the shift and copying of data. Traditionally, these operations were implemented using **for** loops, but it turns out that many programming environments provide highly efficient functions for copying and moving blocks of data.

In C++, for instance, there is the `std::copy(a0, a1, b)` algorithm. This function is specifically designed for efficient data copying, often utilizing special machine instructions that outperform conventional **for** loop implementations.

### 3.3.2 Optimized Dynamic Array Operations

Optimization of dynamic arrays can significantly enhance their performance by replacing conventional `for` loops with more efficient data copying functions.

#### Resize

For resizing, we can replace manual element copying with the `std::copy` function for efficient data transfer:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaaq_HTML.png)

Instead of manually copying data with a `for` loop, we employ the efficient `std::copy` function to move data from the old array to the new one.

#### Insert

Optimizing insertion involves using `std::copy_backward` to shift existing elements and create space for the new element:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaar_HTML.png)

Utilizing `std::copy_backward`, we efficiently shift elements to make room for the new value while optimizing the operation.

#### Remove

For removal, `std::copy` can be employed to efficiently condense the array after an element is taken out:

![](images/623387_1_En_3_Chapter/623387_1_En_3_Figaas_HTML.png)

We efficiently move the elements beyond the removed one using `std::copy`, ensuring an optimized removal process.

## 3.4 Summary

This chapter has explored the intricacies of arrays and dynamic arrays, highlighting their structure, usage, and optimization. Here are the key points we covered:

*   Dynamic arrays overcome the limitations of static arrays by allowing **dynamic resizing**, adapting seamlessly to changing data storage needs.

*   Operations on dynamic arrays are generally efficient, with append actions usually executing in constant time. However, occasional resizing may require *O*(*n*) time complexity.

*   Despite their adaptability, dynamic arrays can lead to some **wasted space**, but this is typically capped at half the array’s capacity, ensuring memory efficiency.

*   Through **optimization**, particularly in data copying and shifting, dynamic arrays become even more efficient and suited for various computational tasks.

As we have seen, dynamic arrays are foundational in managing collections of data, allowing for both flexibility and efficiency. Moving forward, we will delve into *linked lists* in the next chapter, exploring another fundamental data structure that offers different advantages and is particularly useful in scenarios where dynamic arrays may not be the most efficient choice.

**Problems**

**Discussion**

**Understanding Arrays and Pointers**

1.  What is an array in programming, and how does it differ from a pointer?

2.  Explain the characteristics of static arrays, including their declaration and memory location.

3.  How are dynamically allocated arrays different from static arrays, and why are they more flexible?

4.  What are the two primary ways to use pointers to access arrays, and how do they differ?

**Comparative Analysis of Array Types**

1.  Compare stack-based arrays and heap-based arrays in terms of memory location, memory management, scope, size determination, and access speed. Discuss the strengths and limitations of each approach.

2.  What is the primary limitation of static arrays, and can you provide an example that illustrates this limitation?

3.  Why might dynamically allocated arrays be considered a partial solution to the limitation of static arrays, and what common issue is associated with this approach?

4.  Explain the advantages of dynamic arrays over static arrays in terms of memory usage and adaptability.

**Optimizing Dynamic Array Operations**

1.  What are the key operations in dynamic arrays that benefit from optimization, and why are they important?

2.  How are data shifting and copying traditionally implemented in dynamic arrays, and what are the limitations of this approach?

3.  Explain the advantages of using `std::copy` for data copying in dynamic arrays during the resizing operation.

4.  How does the use of `std::copy_backward` improve the efficiency of the insert operation in dynamic arrays?

**Multiple Choice Questions**

1.  What is an array?
    1.  An unordered collection of elements

    2.  An ordered collection of elements of the same data type

    3.  A variable that stores memory addresses

    4.  None of the above

2.  What is a pointer?
    1.  A variable that stores memory addresses

    2.  A data type to represent real numbers

    3.  An ordered collection of elements of the same data type

    4.  None of the above

3.  What is a dynamic array?
    1.  An array declared with a fixed size at compile time

    2.  An array that resides on the stack

    3.  An array whose size can be dynamically adjusted based on needs

    4.  An array that requires explicit deallocation using functions like `new`

4.  What is the main limitation of static arrays addressed by dynamic arrays?
    1.  Constant-time access

    2.  Efficient memory usage

    3.  Fixed size

    4.  Stack-based allocation

5.  What is the primary advantage of dynamic arrays over static arrays?
    1.  Efficient memory usage

    2.  Fixed size

    3.  Constant-time access

    4.  Adaptability to changing data size

6.  What is the overhead associated with dynamic arrays?
    1.  Constant-time access

    2.  Memory wastage

    3.  Efficient memory usage

    4.  Resizing overhead

7.  When do dynamic arrays require reallocation of memory?
    1.  Only when the program starts

    2.  Periodically, based on the program’s execution time

    3.  When they need to expand or shrink

    4.  Never, as they have a fixed memory allocation

8.  What is a disadvantage of dynamic arrays related to insertion and removal operations?
    1.  Constant-time access

    2.  Stack-based allocation

    3.  Shifting a significant number of elements during certain operations

    4.  Efficient memory usage

9.  What is the primary reason for dynamic arrays having constant-time access?
    1.  Efficient memory usage.

    2.  Pre-allocated memory.

    3.  Periodic reallocation.

    4.  Array elements can be directly accessed regardless of their position within the array.

10.  How do dynamic arrays compare to static arrays in terms of memory allocation?
    1.  Dynamic arrays pre-allocate memory.

    2.  Dynamic arrays have fixed memory allocation.

    3.  Dynamic arrays adjust their memory footprint dynamically based on needs.

    4.  Dynamic arrays always use more memory than needed.

11.  How are dynamically allocated arrays created?
    1.  By using the `malloc` function.

    2.  By declaring with a fixed size at compile time.

    3.  By using the `new` operator during runtime.

    4.  Dynamically allocated arrays are not created.

12.  Where does a stack-based array reside?
    1.  On the heap.

    2.  On the stack.

    3.  In a global memory pool.

    4.  Nowhere; stack-based arrays do not reside in memory.

13.  How is the scope of a heap-allocated array different from a stack-based array?
    1.  Heap-allocated arrays have a more limited scope.

    2.  Heap-allocated arrays have a broader scope.

    3.  Both have the same scope.

    4.  Arrays don’t have a scope.

14.  What is the primary factor determining access time for array elements?
    1.  The array’s size

    2.  The number of elements in the array

    3.  The calculation of the access address

    4.  The element’s index in the array

15.  What is a major advantage of arrays?
    1.  Constant-time access to any element

    2.  Efficient resizing operations

    3.  Variable capacity

    4.  Slow access speed

16.  In the `DynamicArray` class, what does the `capacity` attribute represent?
    1.  The current size of the array

    2.  The maximum number of elements the array can hold

    3.  The number of elements currently in the array

    4.  The default capacity of the array

17.  How does the `pushBack` operation differ from the `insertAt` operation in a dynamic array?
    1.  `pushBack` adds an element to the beginning, while `insertAt` adds at the end.

    2.  `pushBack` always triggers a resize, while `insertAt` may not.

    3.  `insertAt` adds an element at a specified index, while `pushBack` adds at the end.

    4.  There is no difference; they perform the same operation.

18.  What is the purpose of the `setDefaultCapacity` function in the `DynamicArray` class?
    1.  To set the default size of the array.

    2.  To change the capacity of the array at runtime.

    3.  To allow derived classes to change default capacity.

    4.  There is no such function in the `DynamicArray` class.

19.  When is the `resize` function triggered during array operations?
    1.  Only on adding elements.

    2.  Only on removing elements.

    3.  Both on adding and removing elements.

    4.  Never; the array size is fixed during initialization.

20.  What is the role of the `assert` function in the `insertAt` method of the `Dynamic Array` class?
    1.  To check for memory leaks

    2.  To ensure the array is not empty

    3.  To verify the validity of the index

    4.  To stop the execution of the program

21.  In the `removeAt` method, why is the condition `capacity>=3*size` used for triggering a resize?
    1.  It ensures that resizing only occurs when the array is almost full.

    2.  It prevents resizing if the array is less than one-third full.

    3.  It guarantees that resizing happens when the array is significantly larger than needed.

    4.  It has no significance; the resizing always occurs.

22.  What advantage does using `std::copy` provide in dynamic array operations compared to traditional `for` loops?
    1.  Improved readability of the code.

    2.  Faster and more efficient data copying.

    3.  Compatibility with all programming languages.

    4.  It allows for copying data in reverse order.

**True/False Questions**

1.  Static arrays and dynamic arrays both have a fixed memory allocation.

2.  The primary advantage of dynamic arrays over static arrays is efficient memory usage.

3.  The scope of a heap-allocated array is more limited than that of a stack-based array.

4.  Arrays do not have a scope; their elements can be accessed from any part of the program.

5.  The `pushBack` operation always triggers a resize in a dynamic array.

6.  The time complexity of the `insertAt` operation in a dynamic array is always *O*(1).

7.  The `resize` function in a dynamic array doubles the current capacity of the array each time it is called.

8.  Dynamic arrays are more memory-efficient than linked lists when it comes to storage overhead.

9.  The `popFront` operation in a dynamic array is equivalent to the `removeAt(0)` operation.

10.  In a dynamic array, the time complexity of the `pushBack` operation is always equal to or better than the time complexity of the `insertAt` operation.

**Challenge Questions**

1.  In a real-time system with strict memory constraints, you need a structure to store and frequently manipulate a collection of integers. Would you opt for a stack-based array or a heap-allocated array? Justify your choice based on memory management, access speed, and system flexibility.

2.  **Optimizing:** Design a dynamic array that efficiently manages memory, particularly focusing on minimizing wasted space during resizing. How can you reduce memory overhead when elements are removed? Detail the design and implementation considerations.

3.  **Advanced Resizing Strategy:** The typical resize function doubles the array’s capacity, but what if we change this factor, say to tripling the capacity? Develop a resizing mechanism that alters the array size by a different factor and discuss the potential benefits or drawbacks of this method.

4.  **Custom Copying Mechanism:** Beyond `std::copy`, investigate alternative techniques for copying data in dynamic arrays. Craft a custom function to copy elements and compare its performance and simplicity with standard library functions. What are the trade-offs involved in using a custom copying function vs. built-in ones?

# 4. Linked List

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figa_HTML.png)

**Objectives**

In this chapter, I will guide you through the essential topics of linked lists in C++. You will discover the pivotal roles these structures play in data organization and manipulation. Here are the key objectives we will explore together:

1.  **Linked Pointers:** Understand the concept of linked pointers and how they are used to connect elements in a linked list data structure.

2.  **Singly-Linked List:** Implement and operate on a singly-linked list, including insertion, deletion, and traversal techniques.

3.  **Doubly-Linked and Circular Linked Lists:** Recognize the advantages of doubly-linked lists over singly-linked lists, including bidirectional traversal and its impact on operations. Explore the concept, implementation, and practical use cases of circular linked lists.

4.  **Performance Analysis:** Analyze the performance characteristics and trade-offs of different types of linked lists, and determine when to use each type according to specific requirements.

## 4.1 Introduction to Linked Pointers

Linked lists are a fundamental data structure in computer science and programming. They provide a flexible and efficient way to manage dynamic collections of elements. Each element, or node, contains a reference to the next node, creating a chain-like structure. This interconnected nature allows linked lists to excel in scenarios where elements need to be frequently inserted or removed, making them powerful tools for various applications.

**Pointers** play a fundamental role in programming and data structures, enabling us to establish relationships between data elements. This capability is important for creating complex structures, such as linked lists.

In this section, we will explore how pointers work with objects and how they are used in linked lists.

### 4.1.1 Pointers to Objects

Consider the following example using a simple structure:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaa_HTML.png)

**Creating Instances**

You can create an instance of this structure or a pointer to an object of type `Node`:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaab_HTML.png)

**Accessing Members**

To access the `x` and `y` members from `ptr`, you can use the arrow operator or the traditional dereference operator:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaac_HTML.png)

As shown in Figure [4.1](#623387_1_En_4_Chapter.xhtml#Fig1), a pointer to an object can be used to store and access values.

What if the object contains pointers? Consider the following structure:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaad_HTML.png)

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig1_HTML.jpg)

Figure 4.1

A pointer on the stack with address `0x05a5aff`, storing the start address of a new node allocated on heap memory with address `0x0fa12f`

#### Working with Pointers Inside Objects

To access the pointer inside the object and allocate memory for it:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaae_HTML.png)

**Storing Values**

To store a value in the allocated space:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaf_HTML.png)

As shown in Figure [4.2](#623387_1_En_4_Chapter.xhtml#Fig2), a pointer to an object can contain another pointer. Figure [4.3](#623387_1_En_4_Chapter.xhtml#Fig3) provides a simplified view.

### 4.1.2 Creating Linked Objects

Now, consider the scenario where you need to create a list of objects of the same type connected together. To achieve this, store pointers of the same type inside the objects, allowing you to link the objects together in memory.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaag_HTML.png)

Ensure that the `next` pointer is initialized to `nullptr` when a `Node` object is created. This practice ensures a default state for the object.

In this structure, the `next` member is a pointer to the next node in the list. As shown in Figure [4.4](#623387_1_En_4_Chapter.xhtml#Fig4), linked objects in memory use pointers.

Figure [4.5](#623387_1_En_4_Chapter.xhtml#Fig5) provides a simplified view with traversal.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig3_HTML.jpg)

Figure 4.3

Simple representation of a pointer (`ptr`) pointing to a node, accessing it using `*(ptr)`. The node is represented as a box with an arrow pointing to the next node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig2_HTML.jpg)

Figure 4.2

Pointer to an object containing an additional pointer member (`*next`) to allow linking to the next object

To access any node in this linked list, you start from the previous node.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaah_HTML.png)

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig4_HTML.jpg)

Figure 4.4

Linked objects in heap memory. Each node’s `*next` pointer holds the address of the next node, creating a chain in memory, illustrating the dynamic linking of objects

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig5_HTML.jpg)

Figure 4.5

Simplified view of linked objects with traversal. Nodes are represented as boxes linked by arrows, showing the conceptual structure of linked lists

### 4.1.3 Memory Management

Memory management is a critical aspect of working with linked lists. As you create and manipulate nodes, it’s essential to allocate and deallocate memory efficiently. Each node in a linked list is allocated on the heap to ensure dynamic growth and flexibility. However, it’s equally important to release memory properly when nodes are removed to avoid memory leaks and maintain system resources.

### 4.1.4 Why Pointers Matter in Linked Lists

Pointers are fundamental to linked lists, as they enable the creation of a dynamic structure where each element (node) references the next one. This interconnected structure gives linked lists their name and power.

It is **important** to note that all nodes are created using pointers because they are stored in the **heap** (as opposed to the stack). Using the heap ensures that the data isn’t automatically deleted when the scope ends. This allows linked lists to be dynamic and flexible, as they can grow or shrink as needed during program execution.

## 4.2 A Singly-Linked List (SLList)

In this section, I will guide you through the concept of singly-linked lists (SLLists), which are fundamental data structures. SLLists consist of nodes, each containing data and a reference to the next node, enabling dynamic collections that can efficiently grow or shrink.

### 4.2.1 Anatomy of a Singly-Linked List

A singly-linked list comprises nodes, with each node consisting of two key elements:

1.  **Data:** This field holds the actual information or value associated with the node.

2.  **Next Pointer:** This field is a reference to the next node, forming the linked structure. If a node is the last in the list, its next pointer is set to `nullptr`.

A node can be defined as follows:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaai_HTML.png)

In this definition, `data` represents the value stored in the node, and `next` is a pointer to the next node in the list, as illustrated in Figure [4.6](#623387_1_En_4_Chapter.xhtml#Fig6).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig6_HTML.jpg)

Figure 4.6

A simple view of a singly-linked list. The head points to the first node, and each node points to the next node in the sequence

#### Example: Creating a Singly-Linked List

To illustrate the creation of a singly-linked list, let’s create a list of integers and add a few elements to it, as shown in Figure [4.7](#623387_1_En_4_Chapter.xhtml#Fig7):

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaj_HTML.png)

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig7_HTML.jpg)

Figure 4.7

Example of a singly-linked list, illustrating the code and structure of a simple list with nodes linked sequentially

### 4.2.2 Creating a Singly-Linked List Without Tail

To implement a singly-linked list, we define a class called `SinglyLL` with the following essential data members:

*   `head`: A pointer to the first node in the list (composed from `Node`)

*   `size`: The number of nodes in the list (inherited from `IList`)

The interface code is presented below. Figure [4.8](#623387_1_En_4_Chapter.xhtml#Fig8) illustrates the UML Class Diagram of `SinglyLL`, `Node`, and the `IList` interface.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaak_HTML.png)

This interface defines the core methods and attributes needed to work with a singly-linked list.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig8_HTML.jpg)

Figure 4.8

`SinglyLL` UML class diagram, showing the inheritance from `IList<T>` and composition with `Node<T>`

To create a singly-linked list, you typically start with a pointer to the head node, which is the first element in the list. Here’s how you can initialize an empty list:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaal_HTML.png)

#### PushFront and PushBack

**PushFront**

The `pushFront` function adds an element to the beginning of the linked list. It creates a new node, links it to the current head, and updates the head pointer to the new node. The time complexity of `pushFront` is *O*(1) (see Figure [4.9](#623387_1_En_4_Chapter.xhtml#Fig9)).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig9_HTML.jpg)

Figure 4.9

Visualizing the `pushFront` operation, showing steps to link a new node to the current head and update the head pointer

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaam_HTML.png)

**PushBack**

The `pushBack` function adds an element to the end of the linked list. It iterates through the list to find the last node and appends the new element to it. Therefore, the time complexity of `pushBack` is *O*(*n*), where *n* is the number of elements in the list.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig10_HTML.jpg)

Figure 4.10

`PushBack` operation with no head. The new node is set as the head, illustrating the initial insertion into an empty list

When adding an element to the end of the linked list using `pushBack`, two scenarios may occur:

*   **Case 1:** If there is no existing head, the new element becomes the first and only node in the list (Figure [4.10](#623387_1_En_4_Chapter.xhtml#Fig10)).

*   **Case 2:** If there are existing nodes in the list, the new element is appended to the last node. This involves two steps (Figure [4.11](#623387_1_En_4_Chapter.xhtml#Fig11)):
    1.  Seeking to the last node

    2.  Appending the new element to the last node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig11_HTML.jpg)

Figure 4.11

`PushBack` operation with existing nodes. The process shows locating the current last node and appending the new node to the end

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig12_HTML.jpg)

Figure 4.12

Visualizing the `popFront` operation, showing steps to update the head pointer and remove the first node from the list

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaan_HTML.png)

#### PopFront and PopBack

**PopFront**

The `popFront` function removes the element from the beginning of the linked list. It updates the head pointer to the next node and deletes the old head (Figure [4.12](#623387_1_En_4_Chapter.xhtml#Fig12)). The time complexity of `popFront` is *O*(1).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaao_HTML.png)

**PopBack**

The `popBack` function removes the element from the end of the linked list. It iterates through the list to find the second-to-last node, updates its next pointer to null, and deletes the last node.

When removing an element from the end of the linked list using `popBack`, two scenarios may occur:

*   **Case 1:** If there’s only one element (head) in the list (Figure [4.13](#623387_1_En_4_Chapter.xhtml#Fig13)), `popBack` removes this element, and the list becomes empty. This involves two steps:
    1.  Deleting the head node (the only node in this case)

    2.  Updating the head pointer to null, indicating an empty list

*   **Case 2:** If there are multiple nodes in the list (Figure [4.14](#623387_1_En_4_Chapter.xhtml#Fig14)), `popBack` removes the last element while preserving the rest of the list’s structure. This involves three steps:
    1.  Traversing the list to locate the second-to-last node

    2.  Deleting the last node

    3.  Updating the second-to-last node’s `next` pointer to null, indicating the new end of the list

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig13_HTML.jpg)

Figure 4.13

`PopBack` operation with only one head node. The process shows deleting the head node and setting the head pointer to `nullptr`

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig14_HTML.jpg)

Figure 4.14

`PopBack` operation with existing nodes. The process shows traversing to the second-to-last node and updating the pointers to remove the last node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaap_HTML.png)

### 4.2.3 Creating a Singly-Linked List with a Tail

In this section, I will introduce the concept of a tail pointer that points to the last node in the list (Figure [4.15](#623387_1_En_4_Chapter.xhtml#Fig15)). This enhancement simplifies and optimizes operations that involve the end of the list, such as appending elements.

To implement a singly-linked list with a tail, we inherit from the `SinglyLL` class and introduce an additional essential data member:

*   `tail`: A pointer to the last node in the list (composed from `Node`)

The interface code is presented below. Figure [4.16](#623387_1_En_4_Chapter.xhtml#Fig16) illustrates the UML class diagram of `SinglyLLTailed`, `Node`, and the `IList` interface.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig15_HTML.jpg)

Figure 4.15

A simple view of a singly-linked list with a tail pointer. The head points to the first node, and the tail points to the last node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaq_HTML.png)

This updated interface now includes the `tail` pointer. Initialization of the list is performed as follows:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaar_HTML.png)

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig16_HTML.jpg)

Figure 4.16

`SinglyLLTailed` UML class diagram, showing the inheritance from `SinglyLL<T>` and composition with `Node<T>`, highlighting the addition of a tail pointer

#### Enhancing with a Tail Pointer

Introducing the `tail` pointer significantly improves the efficiency of the `pushBack` operation, allowing for constant time (*O*(1)) insertion at the end of the linked list. The other fundamental operations, including `pushFront`, `popFront`, and `popBack`, remain unaffected and continue to operate in the same way as in linked lists without a `tail` pointer.

It’s important to note that while the `popBack` operation does not directly rely on the `tail` pointer to find the second-to-last node in the list, it requires adjusting the `tail` pointer when removing the last element.

#### PushBack

The `pushBack` function adds an element to the end of the linked list in constant time, achieving a time complexity of *O*(1).

When using `pushBack` to add an element to the end of the linked list, two scenarios may occur:

1.  **Case 1: No Existing Head**: In this scenario, the new element becomes the first and only node in the list.

2.  **Case 2: Existing Nodes** (see Figure [4.17](#623387_1_En_4_Chapter.xhtml#Fig17)): When there are already existing nodes in the list, the new element is appended to the last node using the following steps:
    1.  Updating the current tail’s `next` pointer to point to the new element

    2.  Updating the tail pointer to the new node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig17_HTML.jpg)

Figure 4.17

`PushBack` operation in `SinglyLLTailed` with existing nodes. The new node is linked to the end of the list, and the tail pointer is updated

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaas_HTML.png)

#### PopBack

The `popBack` operation is responsible for removing the last element in a linked list. When the last element is removed, it’s important to update the tail pointer to maintain a reference to the new last node.

When using `popBack`, two scenarios may occur:

1.  **Case 1: Only One Element (Head) Exists**: In this scenario, `popBack` removes the only element, and the list becomes empty.

2.  **Case 2: Multiple Elements Exist**: In this scenario, `popBack` removes the last element, and the tail pointer is updated to the new last node.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaat_HTML.png)

**Insertion and Removal**

#### Insert

The `insertAt` function adds an element at a specified location in the linked list. It verifies that the index is valid and updates the node connections to accommodate the new element (see Figure [4.18](#623387_1_En_4_Chapter.xhtml#Fig18)). This function operates in *O*(*n*) time complexity in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig18_HTML.jpg)

Figure 4.18

`InsertAt` operation with existing nodes. The new node is inserted within the sequence by updating pointers to link it correctly

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaau_HTML.png)

#### Remove

The `removeAt` function deletes an element from the linked list based on the specified index. It checks if the index is valid and updates the node connections to remove the selected item (see Figure [4.19](#623387_1_En_4_Chapter.xhtml#Fig19)). The time complexity of `removeAt` is *O*(*n*) in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig19_HTML.jpg)

Figure 4.19

`RemoveAt` operation with existing nodes. The links are updated to exclude the current node, which is then removed from the list

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaav_HTML.png)

### 4.2.4 Accessing Elements

You can also access and modify elements in the singly-linked list using the `operator[]` and the `get` function. The time complexity is *O*(*n*) in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaw_HTML.png)

### 4.2.5 Traversing

To interact with the elements within a singly-linked list, you need to traverse it from the head to the desired node. This process allows you to examine and print the contents of the list.

#### Printing the Singly-Linked List

A fundamental operation is to print the elements in the singly-linked list, providing a visual representation of its contents. The time complexity of the `print` function is *O*(*n*).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaax_HTML.png)

#### Destructor for Proper Memory Management

The destructor ensures that all allocated memory for the singly-linked list is properly released when the list goes out of scope or is explicitly destroyed, preventing memory leaks and promoting efficient resource management. The time complexity of the destructor is *O*(*n*).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaay_HTML.png)

The `clear` method performs the same logic as your original destructor, cleaning up the list by deleting each node and releasing associated memory. By calling `clear` from the destructor, you ensure that the cleanup process is consistent, making your code more maintainable and reducing the chances of errors related to memory management.

## 4.3 A Doubly-Linked List (DLList)

A doubly-linked list (DLList) is similar to a singly-linked list (SLList) but with an added feature: each node in a DLList not only points to the next node in the sequence but also has a reference to the previous node in the list (Figure [4.20](#623387_1_En_4_Chapter.xhtml#Fig20)). This additional backward reference provides more flexibility and convenience when navigating the list.

### 4.3.1 Anatomy of a Doubly-Linked List

A doubly-linked list comprises nodes, with each node consisting of three key elements:

1.  **Data:** This field holds the actual information or value associated with the node.

2.  **Next Pointer:** This field is a reference to the next node in the sequence.

3.  **Previous Pointer:** This field is a reference to the previous node in the sequence.

Here is a typical structure for a node in a DLList, defined as `DNode`:

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaz_HTML.png)

In this definition, `data` represents the value stored in the node, while `next` and `prev` are pointers to the next and previous nodes in the list, respectively, as illustrated in Figure [4.20](#623387_1_En_4_Chapter.xhtml#Fig20).

This structure allows each node to maintain connections to both its successor and predecessor, creating a bidirectional linkage. This bidirectional connection enhances list navigation, making it easy to traverse the list in both directions.

### 4.3.2 A Circular Doubly-Linked List with Dummy Node

In SLLists, we encountered situations that required special consideration, such as removing the last element or adding an element to an empty list. Ensuring that the `head` and `tail` pointers are updated correctly in these scenarios can be complex. In DLLists, the number of such special cases increases, making efficient management of the list more challenging.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig20_HTML.jpg)

Figure 4.20

A simple view of a doubly-linked list. The head points to the first node, the tail points to the last node, and each node has next and prev pointers

To address these complexities and simplify DLList operations, a practical solution is to introduce a `dummy` node. This node does not contain any data but acts as a placeholder. It plays a pivotal role in simplifying list management by ensuring that there are no special cases. Each node in the DLList is linked (double-linked) in a cycle, as shown in Figure [4.21](#623387_1_En_4_Chapter.xhtml#Fig21), where the `dummy` node acts as the node that follows the last node in the list and precedes the first node in the list. This methodology establishes a more uniform structure and eases the navigation of challenging scenarios within DLLists.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig21_HTML.jpg)

Figure 4.21

A simple view of a circular doubly-linked list with a dummy node. The dummy node links the first and last nodes, facilitating a continuous structure

Here, we define the circular DLList class that includes the dummy node (see Figure [4.22](#623387_1_En_4_Chapter.xhtml#Fig22)):

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig22_HTML.jpg)

Figure 4.22

An empty circular DLList with only a dummy node, illustrating the initial state of the list

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaaa_HTML.png)

The class diagram (see Figure [4.23](#623387_1_En_4_Chapter.xhtml#Fig23)) illustrates the relationships and inheritance among `Node`, `DNode`, and `DLList`.

### 4.3.3 Implementing Operations

#### PushBack

The `pushBack` function adds an element to the end of the doubly-linked list. The time complexity of `pushBack` is *O*(1).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig23_HTML.jpg)

Figure 4.23

UML class diagram of `DLList` showing inheritance and relationships with `Node` and `DNode`

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaab_HTML.png)

#### PopBack

The `popBack` function removes an element from the end of the doubly-linked list. The time complexity of `popBack` is *O*(1).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaac_HTML.png)

#### PushFront

The `pushFront` function adds an element to the beginning of the doubly-linked list. The time complexity of `pushFront` is *O*(1).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaad_HTML.png)

#### PopFront

The `popFront` function removes an element from the beginning of the doubly-linked list. The time complexity of `popFront` is *O*(1).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaae_HTML.png)

### 4.3.4 Insert and Remove

In doubly-linked lists, both `insertAt` and `removeAt` operations can be optimized to *O*(*n*∕2) by leveraging the ability to traverse the list from either the head or the tail, whichever is closer to the target index. This effectively reduces the number of steps needed to reach the desired node by half on average, improving the overall performance of these operations.

Implementing this optimization involves checking the target index against the midpoint of the list. If the index is closer to the head, traverse from the head; if it is closer to the tail, traverse from the tail. This approach effectively balances the traversal time and enhances the efficiency of the doubly-linked list operations.

#### Jumping to Element at Index

For instance, with *n* elements, jumping to an element at index `i` involves

*   Traversing from the dummy’s next (Head) if `i` is less than or equal to *n*∕2

*   Traversing from the dummy’s previous (Tail) if `i` is greater than *n*∕2

The use of a dummy node in doubly-linked lists further simplifies these operations. The dummy node acts as a placeholder, ensuring that the list is never truly empty and that there are no special cases for inserting or removing the first or last elements. This uniform structure allows for consistent traversal and manipulation of nodes, enhancing both code simplicity and efficiency (see Figure [4.24](#623387_1_En_4_Chapter.xhtml#Fig24)).

#### JumpTo

The `jumpTo` function navigates to a specified index in the doubly-linked list. This function helps in optimizing the `insertAt` and `removeAt` operations by providing a starting point closer to the target index. The time complexity of `jumpTo` is *O*(*n*∕2) in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig24_HTML.jpg)

Figure 4.24

Jumping process in a DLList, showing how to move left or right through nodes based on the location of the target node

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaaf_HTML.png)

#### Insert

The `insertAt` function adds an element at a specified location in the doubly-linked list. It verifies that the index is valid and updates the node connections to accommodate the new element (see Figure [4.25](#623387_1_En_4_Chapter.xhtml#Fig25)). This function operates in *O*(*n*∕2) time complexity in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig25_HTML.jpg)

Figure 4.25

`InsertAt` operation with existing nodes in DLList, showing the steps to link the new node within the sequence by updating pointers

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaag_HTML.png)

#### Remove

The `removeAt` function deletes an element from the doubly-linked list based on the specified index. It checks if the index is valid and updates the node connections to remove the selected item (see Figure [4.26](#623387_1_En_4_Chapter.xhtml#Fig26)). The time complexity of `removeAt` is *O*(*n*∕2) in the worst case.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig26_HTML.jpg)

Figure 4.26

`RemoveAt` operation with existing nodes in DLList, showing the steps to update the links to exclude the current node and delete it

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaah_HTML.png)

### 4.3.5 Accessing Elements

You can also access and modify elements in the doubly-linked list using the `operator[]`. The time complexity is *O*(*n*∕2) in the worst case, as it can be optimized by starting the traversal from the nearest end (head or tail).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaai_HTML.png)

### 4.3.6 Traversing

To interact with the elements within a doubly-linked list, you need to traverse it from the dummy to the desired node. This process allows you to examine and print the contents of the list.

#### Printing the Doubly-Linked List

A fundamental operation is to print the elements in the doubly-linked list, providing a visual representation of its contents. The time complexity of the `print` function is *O*(*n*).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaaj_HTML.png)

#### Destructor

The destructor ensures that all allocated memory for the doubly-linked list is properly released when the list goes out of scope or is explicitly destroyed, preventing memory leaks and promoting efficient resource management. The time complexity of the destructor is *O*(*n*).

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaak_HTML.png)

## 4.4 Performance Analysis

### 4.4.1 Linked Lists vs. Arrays

In the context of linked lists, there are pros and cons compared to arrays for managing lists of items.

**Advantage: Flexibility**

Linked lists are flexible. If you have a reference to a specific item in the list, you can easily delete that item or insert a new item next to it, no matter where it is located in the list. This operation takes a constant amount of time.

**Disadvantage: Slower Access**

On the downside, linked lists aren’t as efficient when it comes to quickly accessing a specific item by its position (like using `get(i)` or `set(i,x)` in an array). With a linked list, you have to start at the beginning and walk through the list one item at a time until you reach the desired position, which takes more time.

### 4.4.2 Linked List Performance Comparison

The performance of linked lists varies based on whether they are singly-linked, singly-linked with a tail, or doubly-linked. Table [4.1](#623387_1_En_4_Chapter.xhtml#Tab1) compares the time complexity of various operations for these types of linked lists and arrays.

Table 4.1

Time Complexity Comparison for Different Data Structures: Array, Singly-Linked List, Singly-Linked List with Tail, and Doubly-Linked List

![](images/623387_1_En_4_Chapter/623387_1_En_4_Figaaal_HTML.png)

**Performance Insights**

The presence of a tail pointer in singly-linked lists simplifies and optimizes certain operations, particularly those related to adding elements at the end of the list, such as `pushBack`. In singly-linked lists without a tail, operations involving the end of the list, such as `pushBack`, `topBack`, and `popBack`, have a time complexity of *O*(*n*) because they require traversing the entire list to reach the last node.

Operations like `topBack()` can be particularly inefficient in a singly-linked list without a tail because, to access the last element, the entire list must be traversed, resulting in an *O*(*n*) time complexity. However, when a tail pointer is introduced, this operation becomes *O*(1) because the tail pointer provides direct access to the last node.

Similarly, the operations `set`, `get`, `indexOf`, and `removeAt` also have *O*(*n*) complexity in singly-linked lists, regardless of whether a tail is present, due to the potential need to traverse the entire list to locate or manipulate elements.

With the introduction of a tail pointer, the time complexity of appending an element at the end of the list (`pushBack`) improves significantly to *O*(1). Additionally, `topBack` operations also become *O*(1) due to direct access to the last element. Operations such as `popBack`, `set`, `get`, `insertAt`, and `removeAt` remain *O*(*n*) as they still require traversing the list.

In contrast, the performance of doubly-linked lists (DLLists) is enhanced due to the additional backward reference (`prev`) in each node, allowing for more efficient operations in certain scenarios. For example, operations like `popBack` can be performed in *O*(1) time because the `prev` pointer provides direct access to the preceding node. This reduces the need to traverse the entire list to find the second-to-last node, unlike in singly-linked lists.

Additionally, the `insertAt` and `removeAt` operations in doubly-linked lists benefit from the ability to traverse from either the head or the tail, depending on which is closer to the target index. This optimization allows these operations to achieve a time complexity of *O*(*n*∕2) in the worst case, effectively halving the average traversal distance compared to singly-linked lists.

By optimizing these operations to *O*(*n*∕2), doubly-linked lists offer a balanced and efficient solution for dynamic data structures that require flexible insertion and deletion capabilities, while maintaining manageable access times.

### 4.4.3 Best Practices and Common Use Cases

When working with linked lists, whether they are singly-linked, doubly-linked, or circular, adhering to best practices is crucial for efficient and error-free usage. Consider the following recommendations:

1.  **Initialize Pointers:** Always initialize pointers correctly. Ensure that pointers to the next and previous nodes, as appropriate, are set to the correct initial values. For instance, in singly-linked lists, set the `next` pointer of the last node to `nullptr` to indicate the end of the list. In doubly-linked lists, initialize both the `next` and `prev` pointers properly.

2.  **Memory Management:** Exercise caution and diligence in memory management. When deleting nodes or the entire list, release memory to prevent memory leaks.

3.  **Consider Time Complexity:** Be mindful of the time complexity of your operations. Recognize that accessing elements by index in a singly-linked list is not efficient, as it requires traversing the list. If you require frequent random access, consider alternative data structures like dynamic arrays or doubly-linked lists, which offer faster indexing capabilities.

4.  **Error Handling:** Implement robust error handling. Account for edge cases, such as attempting to delete a node that does not exist or accessing elements beyond the bounds of the list. Proper error handling ensures that your code behaves predictably and is more robust.

Additionally, understanding common use cases for each type of linked list can help you choose the appropriate data structure for your specific application. Consider the following use cases:

*   **Singly-Linked List:** Ideal for applications where insertion and deletion operations are frequent and occur mostly at the beginning or the end of the list. Examples include implementing stacks, queues, or managing a sequence of elements in a one-way traversal.

*   **Doubly-Linked List:** Useful when there is a need for bidirectional traversal of the list. This makes it suitable for applications like navigation systems (e.g., browser history, undo-redo functionality in text editors) and implementing dequeues (double-ended queues).

*   **Circular Linked List:** Best suited for applications that require a cyclic iteration over elements. Examples include implementing round-robin scheduling in operating systems, managing a playlist of songs, or designing a circular buffer.

## 4.5 Summary

In this chapter, we thoroughly explored various types of linked lists and their implementations. We examined the anatomy and operations of singly-linked lists, singly-linked lists with a tail, and doubly-linked lists. The introduction of a tail pointer in singly-linked lists significantly improved the efficiency of operations such as `pushBack` and `popBack`, making these operations more practical for real-world applications.

Doubly-linked lists (DLLists) provided enhanced flexibility with bidirectional traversal capabilities, allowing operations to be performed more efficiently by traversing the list from either end. This bidirectional nature is particularly advantageous for operations like `popBack`, `insertAt`, and `removeAt`, where accessing nodes closer to the tail can reduce the time complexity.

The complete class diagram for the data structures covered in this chapter, shown in Figure [4.27](#623387_1_En_4_Chapter.xhtml#Fig27), illustrates the relationships and inheritance among the different linked list classes discussed in this chapter.

This comprehensive diagram provides a clear overview of the hierarchical structure and interaction between different linked list implementations, showcasing their design and functionality.

Our analysis of linked list performance reveals that while arrays offer faster access times due to their contiguous memory allocation, linked lists provide superior flexibility for insertion and deletion operations. Singly-linked lists with a tail pointer significantly enhance the efficiency of appending elements at the end of the list, making them more suitable for applications requiring frequent additions.

Doubly-linked lists, with their bidirectional traversal capabilities, offer further performance enhancements. The ability to traverse from either the head or the tail, depending on which is closer to the target index, optimizes operations such as `insertAt` and `removeAt`. This optimization allows these operations to achieve a time complexity of *O*(*n*∕2) in the worst case, effectively halving the average traversal distance compared to singly-linked lists.

By leveraging these bidirectional traversal strategies, doubly-linked lists offer a balanced and efficient solution for dynamic data structures that require flexible insertion and deletion capabilities, while maintaining manageable access times. This balance makes doubly-linked lists a robust choice for various applications, highlighting the importance of choosing the appropriate data structure based on specific operational requirements.

![](images/623387_1_En_4_Chapter/623387_1_En_4_Fig27_HTML.jpg)

Figure 4.27

Full class diagram illustrating the relationships and inheritance among `Node`, `DNode`, `SinglyLL`, `SinglyLLTailed`, and `DLList`

**Problems**

**Discussion**

1.  Explain how pointers enable the creation of linked data structures like linked lists. Provide examples to highlight the importance of pointers in building dynamic data structures.

2.  Discuss the concept of nested pointers within data structures. Describe how nested pointers are created and accessed, and provide examples of their real-world applications in programming.

3.  Explain why dynamic memory allocation is crucial in linked data structures that use the heap for storage. Discuss how dynamic allocation affects the flexibility and efficiency of linked lists and compare heap and stack memory allocation in linked data structures.

4.  Describe the significance of the tail pointer in singly-linked lists. Explain how the tail pointer enhances the efficiency of certain operations like appending elements.

**Multiple Choice Questions**

1.  What is the primary role of pointers in programming and data structures?
    1.  Enabling constant-time access

    2.  Establishing relationships between data elements

    3.  Allocating fixed-size memory blocks

    4.  Enhancing code readability

2.  When creating a pointer to an object, how is the object’s member accessed?
    1.  Using the `.` operator

    2.  By using the arrow operator (`->`) or the traditional dereference operator

    3.  Through a separate accessor function

    4.  By directly modifying the memory address

3.  What does the arrow operator (`->`) represent when working with pointers to objects?
    1.  Direct assignment operator

    2.  Indirection operator

    3.  Pointer-to-member operator

    4.  Member access operator for pointers

4.  In the structure `Node` containing `int* pz`, how do you allocate memory for `pz`?
    1.  `pz = new int;`

    2.  `Node.pz = new int;`

    3.  `(*Node).pz = new int;`

    4.  `ptr->pz = new int;`

5.  Why is it good practice to initialize the `next` pointer to `nullptr` in a linked list node?
    1.  It avoids using uninitialized memory.

    2.  It prevents accidental pointer arithmetic.

    3.  It ensures a default state for the object.

    4.  It speeds up the linked list traversal.

6.  In a linked list, what does the `next` member of a node typically point to?
    1.  The previous node in the list

    2.  The first node in the list

    3.  The last node in the list

    4.  The next node in the list

7.  Why are linked lists created using pointers and stored in the heap?
    1.  To ensure constant-time access

    2.  To enable automatic memory deallocation

    3.  To allow dynamic growth and flexibility during program execution

    4.  To simplify memory management

8.  What is a potential consequence of not properly deallocating memory in a linked list?
    1.  Improved program performance

    2.  Memory leaks and resource wastage

    3.  Increased code readability

    4.  Automatic memory cleanup by the system

9.  In the context of linked lists, what is the significance of a doubly-linked list compared to a singly-linked list?
    1.  Doubly-linked lists have a faster traversal time.

    2.  Singly-linked lists are more memory-efficient.

    3.  Doubly-linked lists allow traversal in both directions.

    4.  Singly-linked lists provide better random access performance.

10.  How does the presence of a `dummy` node simplify operations in a doubly-linked list (DLList)?
    1.  It reduces the overall memory usage of the DLList.

    2.  It eliminates the need for a tail pointer in the DLL.

    3.  It serves as a placeholder, ensuring a uniform structure and simplifying edge cases.

    4.  It enhances bidirectional traversal capabilities.

11.  What is the primary advantage of having a `dummy` node in a doubly-linked list (DLList) when compared to a DLList without a `dummy` node?
    1.  It reduces the overall time complexity of DLList operations.

    2.  It simplifies edge cases and eliminates the need for `head` and `tail` pointers.

    3.  It improves the memory efficiency of the DLList.

    4.  It enhances bidirectional traversal capabilities.

12.  What is the primary purpose of the `prev` pointer in a doubly-linked list (DLList)?
    1.  It points to the next node in the list.

    2.  It indicates the node with the maximum value.

    3.  It allows bidirectional traversal by pointing to the previous node in the list.

    4.  It is not a standard pointer used in DLList.

13.  In a doubly-linked list with a `dummy` node, how can you efficiently add an element to the end of the list?
    1.  Use the `pushFront` method for constant-time insertion.

    2.  Iterate through the list to find the last node and append the new element to it.

    3.  Utilize the `tail` pointer for direct access to the last node.

    4.  Directly link the new element to the `dummy` node, updating the `dummy` node as the last node.

14.  What is the time complexity of the `pushBack` operation in a doubly-linked list with a `dummy` node?
    1.  *O*(1)

    2.  *O*(*n*)

    3.  ![$$O(\log n)$$](images/623387_1_En_4_Chapter/623387_1_En_4_Chapter_TeX_IEq1.png)

    4.  ![$$O(n \log n)$$](images/623387_1_En_4_Chapter/623387_1_En_4_Chapter_TeX_IEq2.png)

15.  In a doubly-linked list with a `dummy` node, how would you efficiently remove the last element?
    1.  Iterate through the list to find the second-to-last node and update its `next` pointer.

    2.  Utilize the `tail` pointer for direct access to the last node.

    3.  Directly link the `dummy` node to the second-to-last node, updating the `dummy` node as the new last node.

    4.  Traverse to the last node using the `prev` pointers and update the `prev` pointers accordingly.

16.  In a doubly-linked list with a `dummy` node, what is the role of the `dummy` node in the `popBack` operation?
    1.  It is not involved in the `popBack` operation.

    2.  It serves as the placeholder for the removed element.

    3.  It is linked directly to the last node, facilitating constant-time removal.

    4.  It ensures a consistent structure by updating as the new last node after removal.

**Challenge Questions**

1.  Write a C++ function to perform an in-place reversal of a singly-linked list. The function should take the head of the list as an argument and return the new head of the reversed list. After implementation, analyze the time and space complexity of the reversal operation.

2.  Implement a C++ function that removes the first occurrence of a given value in a singly-linked list. If the value is not present in the list, the function should have no side effect. After implementation, analyze the time and space complexity of this deletion operation.

3.  Write a C++ function that accepts two sorted singly-linked lists as input and merges them into a single sorted list. Analyze the time and space complexity of the merging process.

4.  Write a function that finds the *k*^(*th*) node from the end of a singly-linked list.

5.  Implement a function to split a singly-linked list into two equal-sized lists. If the original list has an odd number of nodes, the extra node can be part of either of the two resulting lists.

**Programming Problems**

1.  **DLList Palindrome Check**

    Write a c++ `DLList` method, `isPalindrome()`, that returns `true` if the list is a palindrome, i.e., the element at position `i` is equal to the element at position `n`− *i* − 1 for all *i* ∈{0, …, `n`− 1}. Your code should run in *O*(`n`) time.

2.  **DLList Rotation**

    Implement a c++ method, `rotate(r)`, that “rotates” a `DLList` so that list item `i` becomes list item (`i` + `r`)mod`n`. This method should run in ![$$O(1+\min \{\mathtt {r}, \mathtt {n}-\mathtt {r}\})$$](images/623387_1_En_4_Chapter/623387_1_En_4_Chapter_TeX_IEq3.png) time and should not modify any nodes in the list.

3.  **DLList Truncation**

    Write a c++ method, `truncate(i)`, that truncates a `DLList` at position `i`. After executing this method, the size of the list will be `i`, and it should contain only the elements at the indices 0, …, `i`− 1\. The return value is another `DLList` that contains the elements in the indices `i`, …, `n`− 1\. This method should run in ![$$O(\min \{\mathtt {i}, \mathtt {n}-\mathtt {i}\})$$](images/623387_1_En_4_Chapter/623387_1_En_4_Chapter_TeX_IEq4.png) time.

# 5. Stack and Queue

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figa_HTML.png)

**Objectives**

In this chapter, I will guide you through the essential concepts and operations of stack, queue, and deque data structures. We will explore their implementations, performance characteristics, and practical applications. Here are the key objectives we will cover:

1.  **Stack:** We will explore the concept of a stack data structure and its utility in managing data. You will understand the basic push and pop operations in both array and singly-linked list implementations, and we will discuss the advantages and disadvantages of each approach.

2.  **Queue:** We will understand the role of a queue in managing data access patterns. You will explore its array and singly-linked list implementations, covering enqueue and dequeue operations and highlighting their specific applications.

3.  **Deque:** You will learn how to build a deque (double-ended queue) using arrays and understand the importance of efficient insertions and removals from both ends.

4.  **Fast Implementations:** We will discuss techniques and optimizations for achieving fast implementations of stack, queue, and deque data structures. You will consider strategies such as amortized analysis, resizing, and other improvements to enhance performance in each context.

5.  **Performance Analysis:** We will analyze the performance characteristics of stack, queue, and deque implementations in both array and linked list structures, taking into account the fast implementation techniques.

## 5.1 Stack

### 5.1.1 Introduction to Stack

A **stack** is a fundamental data structure that you will find very useful in managing data. It follows the Last In, First Out (**LIFO**) principle, meaning you add elements to the top and remove them from the top, just like a stack of plates. The primary operations you need to know are `push` (to add an element) and `pop` (to remove the top element). Figure [5.1](#623387_1_En_5_Chapter.xhtml#Fig1) visually demonstrates these operations.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig1_HTML.jpg)

Figure 5.1

Illustration of stack operations: pushing and popping elements, demonstrating the Last In, First Out (LIFO) principle

### 5.1.2 Array-Based Stack

An **array-based stack** is a simple and efficient way to implement stack operations using an array. The top of the stack is indicated by a marker (called `top`), starting from –1\. Figures [5.2](#623387_1_En_5_Chapter.xhtml#Fig2) and [5.3](#623387_1_En_5_Chapter.xhtml#Fig3) illustrate the process of pushing and popping elements onto and off the stack, respectively.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig3_HTML.jpg)

Figure 5.3

Array-based stack: pop operation. Elements are removed sequentially from the top of the stack

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig2_HTML.jpg)

Figure 5.2

Array-based stack: push operation. The process starts with an empty array, and elements are added sequentially, updating the top marker

#### Implementation Interface

The `StackArray` class, inheriting from the `DynamicArray` class, implements the required functionalities. The class diagram in Figure [5.4](#623387_1_En_5_Chapter.xhtml#Fig4) showcases the relationships and functions.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig4_HTML.jpg)

Figure 5.4

`StackArray` and `StackLL` UML class diagram. `StackArray` inherits from `DynamicArray<T>`, and `StackLL` inherits from `SinglyLL<T>`

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaaa_HTML.png)

**Note:**

In the `DynamicArray` base class, `pushBack` appends an element to the end of the array, and `popBack` removes the last element. In the context of the `StackArray`, these operations are synonymous with pushing and popping from the top of the stack.

While the `top` is not explicitly managed as a separate variable in the implementation, the end of the array effectively represents the top of the stack.

### 5.1.3 Linked List Stack

The linked list stack efficiently leverages a singly-linked list (`SinglyLL`), where elements are inserted and removed from the front. The operations, `pushFront` and `popFront`, offer constant time complexity (*O*(1)), making it an efficient alternative to the array-based implementation.

#### Implementation Interface

The `StackLL` class inherits from a singly-linked list and implements the stack operations. Figure [5.4](#623387_1_En_5_Chapter.xhtml#Fig4) shows the class diagram for `StackLL`.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaab_HTML.png)

**Note:**

In the `StackLL` class, the `top` is not explicitly defined because the `SinglyLL` base class inherently manages the stack’s top via its linked list structure. The `pushFront` and `popFront` methods add and remove elements at the front of the linked list, which effectively represents the top of the stack.

In the `SinglyLL`, the order of items in the stack will be reversed compared to the `StackArray`. This is because `pushFront` in `SinglyLL` adds new elements to the front, while `pushBack` in `StackArray` adds them to the end.

## 5.2 Queue (Single-Ended Queue)

### 5.2.1 Introduction to Queue

A **queue** is a fundamental data structure that adheres to the First In, First Out (**FIFO**) principle. Elements are queued in the rear and dequeued from the front, creating a structure similar to a queue of people waiting in line. The primary operations on a queue are `enqueue` (to add an element) and `dequeue` (to remove the front element). Figure [5.5](#623387_1_En_5_Chapter.xhtml#Fig5) visually demonstrates these operations.

### 5.2.2 Array-Based Queue

An **array-based queue** efficiently implements queue operations using an array. The front and rear of the queue are indicated by markers (`front` and `rear`), and elements are enqueued at the rear and dequeued from the front. Figures [5.6](#623387_1_En_5_Chapter.xhtml#Fig6) and [5.7](#623387_1_En_5_Chapter.xhtml#Fig7) illustrate the process of handling an array as a circular list to represent a queue.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig5_HTML.jpg)

Figure 5.5

Illustration of queue operations: enqueuing and dequeuing elements, demonstrating the First In, First Out (FIFO) principle

#### Circular Representation

*   **Front and Rear Indices**
    *   The front index (`front`) represents the position from where elements are dequeued.

    *   The rear index (`rear`) represents the position at which elements are enqueued.

*   **Circular Increment**
    *   When enqueuing (`enqueue`), the rear index is incremented, and if it reaches the end of the array, it wraps around to the beginning.

    *   When dequeuing (`dequeue`), the front index is incremented similarly.

    *   This circular behavior ensures efficient space utilization.

#### Empty and Full Cases

*   **Empty Queue**
    *   In an empty queue, the front and rear indices are initially set to a specific value (e.g., 0) to indicate that the queue is empty.

    *   When dequeuing, if `front` equals `rear`, the queue is empty.

*   **Full Queue**
    *   In a full queue, the rear index is about to catch up with the front index.

    *   To differentiate between a full and empty queue, one approach is to leave one slot unoccupied. This means that the maximum number of elements that can be stored is one less than the actual array size.

    *   When enqueuing, if `rear` is one less than `front`, the queue is full.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig6_HTML.jpg)

Figure 5.6

Array-based queue: enqueue and dequeue operations (I). The array is initially empty with front and rear markers at the start. Elements are enqueued at the rear

The figures (Figures [5.6](#623387_1_En_5_Chapter.xhtml#Fig6) and [5.7](#623387_1_En_5_Chapter.xhtml#Fig7)) illustrate these operations:

*   **Enqueue operation** is shown, demonstrating how `rear` is incremented in a circular fashion. The ![](images/623387_1_En_5_Chapter/623387_1_En_5_IEq1_HTML.gif) arrow highlights the position where the next element will be *enqueued*.

*   **Dequeue operation** is shown, demonstrating how `front` is incremented in a circular fashion. The ![](images/623387_1_En_5_Chapter/623387_1_En_5_IEq2_HTML.gif) arrow indicates the position from which the elements will be *dequeued*.

These circular operations help manage the indices efficiently, ensuring a continuous representation of the queue within the array.

#### Implementation Interface

The `QueueArray` class, inheriting from the `DynamicArray` class, implements the required functionalities to manage a queue using an array-based approach. The class diagram in Figure [5.8](#623387_1_En_5_Chapter.xhtml#Fig8) showcases the relationships and key functions of the `QueueArray` and `QueueLL` classes.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig7_HTML.jpg)

Figure 5.7

Array-based queue: enqueue and dequeue operations (II). When the queue is full, elements are dequeued from the front, and the front marker is updated accordingly

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaac_HTML.png)

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig8_HTML.jpg)

Figure 5.8

`QueueArray` and `QueueLL` UML class diagram. `QueueArray` inherits from `DynamicArray<T>`, and `QueueLL` inherits from `SinglyLL<T>`

#### Resize Operation

The resizing of the queue is illustrated in Figure [5.9](#623387_1_En_5_Chapter.xhtml#Fig9). When capacity needs to be increased, the following steps are performed:

*   Create a new array with the new capacity.

*   Copy elements from the existing array to the new array in a circular fashion, starting from the `front` index.

*   Delete the existing array.

*   Update the array pointer to point to the new array.

*   Update the capacity to the new capacity.

*   Reset `front` to 0, and set `rear` to the current size.

**Note:** Instead of explicitly maintaining a separate `rear` index, you can dynamically calculate the `rear` index using the size of the queue. The `rear` index is calculated as

`rear = (front + size) % capacity`

(Figure [5.10](#623387_1_En_5_Chapter.xhtml#Fig10)).

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig10_HTML.jpg)

Figure 5.10

Queue’s rear calculation. Showing how the rear index can be dynamically calculated using the front index and the current size of the queue

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig9_HTML.jpg)

Figure 5.9

Resize queue operation. Demonstrating the process of resizing an array-based queue from a smaller capacity to a larger capacity, maintaining the order of elements

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaad_HTML.png)

#### Enqueue and Dequeue Operations

The `enqueue` operation adds an element to the rear of the queue. The `enqueue` function first checks if the size plus one is greater than the capacity, triggering a resize operation if necessary. The rear index is then updated to the next circular position, and the element is added to the updated rear index.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaae_HTML.png)

The `dequeue` operation removes and returns the front element of the queue. It first retrieves the element at the `front` index, updates the front index to the next circular position, and reduces the size of the queue. If the size becomes significantly smaller than the capacity, it triggers a resize operation to conserve space. The removed element is then returned.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaaf_HTML.png)

**Insertion and Removal**

The `insertAt` operation efficiently inserts an element at a specified position in the queue. The improved implementation takes advantage of the circular nature of the queue, reducing the number of operations needed to shift elements (Figure [5.11](#623387_1_En_5_Chapter.xhtml#Fig11)).

One of the *fast implementation* methods we utilize here is amortized analysis, which helps in understanding the average performance of the insertion operations. When the queue needs resizing, the entire queue is copied to a new larger array, ensuring that subsequent insertions are handled efficiently.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig11_HTML.jpg)

Figure 5.11

`insertAt` explanation. Demonstrating the process of inserting an element at a specific position in the queue, shifting elements as needed

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaag_HTML.png)

This operation provides the flexibility to add elements at a specified position (`insertAt`) in the circular array-based queue with improved efficiency.

The `removeAt` operation removes an element at a specified position in the queue. The function efficiently shifts elements according to the removal position (`i`) (Figure [5.12](#623387_1_En_5_Chapter.xhtml#Fig12)).

Using a *fast implementation* method, such as the efficient use of circular indexing, ensures that the number of shifts required to remove an element is minimized. This is particularly beneficial in maintaining the overall performance of the queue.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaah_HTML.png)

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig12_HTML.jpg)

Figure 5.12

`removeAt` explanation. Demonstrating the process of removing an element at a specific position in the queue, shifting elements as needed

These removal operations provide the flexibility to remove elements at a specified position in the queue based on circular arrays. Using fast implementation methods, such as efficient circular indexing and resizing strategies, these operations maintain high performance even under varying load conditions.

**Note:**

The `insertAt` and `removeAt` methods are available in the `QueueArray` class because they come from the `DynamicArray` class, which `QueueArray` inherits. However, queues are designed to work in a First In, First Out (FIFO) manner, meaning elements should be added at the back and removed from the front. Using `insertAt` and `removeAt` in a queue can mix up this order and cause the queue to behave incorrectly. Therefore, it is important to handle these methods carefully to make sure the queue works as expected.

### 5.2.3 Linked List Queue

The `QueueLL` is implemented using a singly-linked list (`SinglyLLTailed`) with a tail pointer. Elements are added at the rear (tail) and removed from the front, making it an efficient data structure for queue operations. The `enqueue` operation, which inserts elements at the rear, is optimized with constant time complexity due to the presence of the tail pointer.

#### Implementation Interface

The `QueueLL` class inherits from the `SinglyLLTailed` class and implements the required functionalities. The class diagram in Figure [5.8](#623387_1_En_5_Chapter.xhtml#Fig8) showcases the relationships and functions.

The following are the implementations for the queue operations using the parent class methods:

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaai_HTML.png)

This implementation takes advantage of the parent class methods `pushBack` and `popFront` to provide efficient enqueue and dequeue operations. The `enqueue` function adds an element to the rear of the queue, while the `dequeue` function removes and returns the front element of the queue.

## 5.3 Deque (Double-Ended Queue)

### 5.3.1 Introduction to Deque

A **double-ended queue (deque)** is a versatile data structure that facilitates insertion and deletion from both ends. Unlike a regular queue, a deque supports operations at both the front and rear, providing enhanced flexibility in managing data. Figure [5.13](#623387_1_En_5_Chapter.xhtml#Fig13) visually illustrates these operations.

*   **Enqueue Front Operation:** Adds an element to the front of the deque

*   **Dequeue Front Operation:** Removes and returns the element from the front of the deque

*   **Enqueue Rear Operation:** Adds an element to the rear of the deque

*   **Dequeue Rear Operation:** Removes and returns the element from the rear of the deque

The deque utilizes two markers, `front` and `rear`, to signify its two ends. These markers enable efficient manipulation of the deque’s elements from both sides. The `front` marker indicates the position from which elements are dequeued or enqueued at the front. Conversely, the `rear` marker signifies the position where elements are enqueued or dequeued from the rear.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig13_HTML.jpg)

Figure 5.13

Visualizing operations on a deque. The figure demonstrates the operations of `enqueueFront(A)`, `enqueueRear(B)`, and `enqueueFront(C)`. Elements are added to both the front and rear of the deque, showcasing the versatility and flexibility of the deque data structure

The circular representation of a deque efficiently handles scenarios where markers reach the end of the underlying array, ensuring a continuous and space-efficient structure. This design choice enhances the deque’s performance and adaptability in various applications.

### 5.3.2 Array-Based Deque

An **array-based deque** efficiently implements deque operations using an array. Both the front and rear of the deque are indicated by markers (`front` and `rear`), allowing elements to be added or removed from either end.

#### Circular Representation

*   **Front and Rear Indices**
    *   The `front` index represents the position from where elements are dequeued or enqueued at the front.

    *   The `rear` index represents the position where elements are enqueued or dequeued from the rear.

*   **Circular Increment**
    *   When enqueuing at the rear (`enqueueRear`), the `rear` index is incremented, and if it reaches the end of the array, it wraps around to the beginning.

    *   When dequeuing from the front (`dequeueFront`), the `front` index is incremented similarly.

    *   When enqueuing at the front (`enqueueFront`), the `front` index is decremented, and if it goes below zero, it wraps around to the end of the array.

    *   When dequeuing from the rear (`dequeueRear`), the `rear` index is decremented similarly.

#### Empty and Full Cases

*   **Empty Deque**
    *   In an empty deque, the `front` and `rear` indices are initially set to a specific value (e.g., 0) to indicate that the deque is empty.

    *   When dequeuing, if `front` equals `rear`, the deque is empty.

*   **Full Deque**
    *   In a full deque, the `rear` index is about to catch up with the `front` index.

    *   To differentiate between a full and empty deque, one approach is to leave one slot unoccupied. This means that the maximum number of elements that can be stored is one less than the actual array size.

    *   When enqueuing, if `rear` is one less than `front`, the deque is full.

#### Implementation Interface

The `DequeArray` class, inheriting from the `DynamicArray` class, implements the required functionalities. The class diagram in Figure [5.14](#623387_1_En_5_Chapter.xhtml#Fig14) shows the relationships and functions.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig14_HTML.jpg)

Figure 5.14

`DequeArray` and `DequeLL` UML class diagram

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaaj_HTML.png)

#### Enqueue and Dequeue Operations

**Enqueue Front**

The `enqueueFront` operation adds an element to the front of the deque. It first checks if the size plus one is greater than the capacity, triggering a resize operation if necessary. The front index is then decremented to the previous circular position, and the element is added to the updated front index.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaak_HTML.png)

**Dequeue Front**

The `dequeueFront` operation removes and returns the front element of the deque. It first retrieves the element at the front index (`front`), updates the front index to the next circular position, and reduces the size of the deque. If the size becomes significantly smaller than the capacity, it triggers a resize operation to conserve space. The removed element is then returned.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaal_HTML.png)

**Enqueue Rear**

The `enqueueRear` operation adds an element to the rear of the deque. It first checks if the size plus one is greater than the capacity, triggering a resize operation if necessary. The rear index is then updated to the next circular position, and the element is added to the updated rear index.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaam_HTML.png)

**Dequeue Rear**

The `dequeueRear` operation removes and returns the rear element of the deque. It first retrieves the element at the rear index (`rear`), updates the rear index to the previous circular position, and reduces the size of the deque. If the size becomes significantly smaller than the capacity, it triggers a resize operation to conserve space. The removed element is then returned.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaan_HTML.png)

**Note:** By utilizing the `insertAt` and `removeAt` methods from the parent `DynamicArray` class, the `enqueueFront`, `dequeueFront`, `enqueueRear`, and `dequeueRear` operations can be implemented efficiently. This approach utilizes the inherited functionalities to maintain efficient.

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaao_HTML.png)

### 5.3.3 Linked List Deque

The `Linked List Deque` is implemented using a doubly-linked list (`DLList`). This implementation allows for efficient insertion and deletion at both ends of the deque. The `enqueueFront` and `enqueueRear` operations insert elements at the front and rear, respectively, while the `dequeueFront` and `dequeueRear` operations remove elements from the front and rear.

The `DequeLL` class inherits from the `DLList` class, providing an intuitive and efficient implementation for deque operations.

#### Implementation Interface

The following are the implementations for the deque operations using the parent class methods:

![](images/623387_1_En_5_Chapter/623387_1_En_5_Figaap_HTML.png)

**Operation Descriptions**

*   `enqueueFront`: Inserts an element at the front of the deque using the inherited `pushFront` method, which operates in *O*(1) time

*   `dequeueFront`: Removes and returns the front element using the inherited `popFront` method, also in *O*(1) time

*   `enqueueRear`: Adds an element to the rear of the deque via the `pushBack` method, ensuring efficient appending in constant time

*   `dequeueRear`: Removes and returns the rear element using the `popBack` method, allowing for constant-time removal at the deque’s end

**Note:** In the `DequeLL` class, there is no need to define explicit `front` and `rear` pointers. This is because `DequeLL` inherits from `DLList`, which already manages the front and rear of the list internally. The doubly-linked nature of `DLList` ensures that all deque operations are performed efficiently, utilizing the existing pointers for optimal access and manipulation.

#### Advantages of Using `DLList` for Deque

*   **Efficiency:** Both front and rear operations (`enqueue` and `dequeue`) are performed in constant time (*O*(1)), making the doubly-linked list an ideal choice for a deque implementation.

*   **Bidirectional Access:** The use of a doubly-linked list enables efficient traversal from both ends, enhancing the flexibility of the deque for various use cases.

*   **No Special Cases:** The presence of `prev` and `next` pointers in each node eliminates the need for special cases when adding or removing elements at either end of the deque, simplifying code maintenance and reducing error-prone scenarios.

## 5.4 Performance Analysis

### 5.4.1 Stack Performance Analysis

The stack operations have the following time complexities:

*   **Push Operation:** *O*(1) – Constant time complexity for adding an element to the top of the stack

*   **Pop Operation:** *O*(1) – Constant time complexity for removing the top element from the stack

### 5.4.2 Queue Performance Analysis

The queue operations have the following time complexities:

*   **Enqueue and Dequeue Operations:** *O*(1) – Constant time complexity for adding an element to the rear and removing the front element of the queue

*   **InsertAt and RemoveAt Operations:** ![$$O(\min (i, n-i))$$](images/623387_1_En_5_Chapter/623387_1_En_5_Chapter_TeX_IEq3.png) – Efficiently inserts or removes an element at a specified position in the queue, where *n* is the current size of the queue and *i* is the insertion or removal position

### 5.4.3 Deque Performance Analysis

The deque operations have the following time complexities:

*   **Enqueue and Dequeue Operations:** *O*(1) – Constant time complexity for adding or removing an element from the front or rear of the deque

*   **InsertAt and RemoveAt Operations:** ![$$O(\min (i, n-i))$$](images/623387_1_En_5_Chapter/623387_1_En_5_Chapter_TeX_IEq4.png) – Efficiently inserts or removes an element at a specified position in the deque, where *n* is the current size of the deque and *i* is the insertion or removal position

### 5.4.4 Choosing the Right Data Structure

The choice between array-based and linked list–based implementations of stacks, queues, and deques depends on the specific requirements of the application, such as expected size, the need for dynamic resizing, and the importance of random access.

*   **Array-Based Structures**
    *   **Advantages:** Efficient random access due to array indexing

    *   **Disadvantages:** Requires resizing when the array reaches capacity

    *   **Use Case:** Suitable for scenarios with a known or bounded maximum capacity

*   **Linked List Structures**
    *   **Advantages:** Dynamic structure with no need for resizing

    *   **Disadvantages:** Overhead of maintaining and traversing linked nodes

    *   **Use Case:** Suitable for scenarios with unpredictable or fluctuating sizes

## 5.5 Summary

In this chapter, we have explored the essential data structures of stacks, queues, and deques, delving into their array-based and linked list–based implementations, performance characteristics, and practical applications. The choice between these implementations depends on specific use cases and requirements, such as the need for dynamic resizing, memory efficiency, and access patterns.

In scenarios where there is no need to resize the underlying structure, the implementation of linked lists is particularly advantageous. The linked list can dynamically allocate memory for each element without requiring pre-allocation. Additionally, in situations where the size of the stack is unpredictable or varies significantly, the linked list implementation shines, as it adapts dynamically to the changing number of elements without incurring the cost of resizing an array. The decision between array-based and linked list–based implementations depends on the specific requirements of the application.

Queues can be implemented using two main data structures: a linked list with a tail pointer or an array. In both implementations, key operations (`enqueue` and `dequeue`) exhibit a constant time complexity of *O*(1), ensuring efficient performance to add and remove elements from the queue. The choice between linked list and array-based queues depends on the specific requirements of the application, such as the expected queue size, the need for dynamic resizing, and the importance of random access.

Deques can be implemented using two main approaches: an array or a doubly-linked list. Each implementation provides constant time complexity for fundamental deque operations while offering unique advantages and trade-offs. The choice between these implementations depends on the specific requirements of the application, such as the expected deque size, the need for dynamic resizing, and the importance of random access or the simplicity of implementation.

The full class diagram for the data structures covered in this chapter is shown in Figure [5.15](#623387_1_En_5_Chapter.xhtml#Fig15).

![](images/623387_1_En_5_Chapter/623387_1_En_5_Fig15_HTML.jpg)

Figure 5.15

Full class diagram illustrating the relationships and inheritance among `StackArray`, `StackLL`, `QueueArray`, `QueueLL`, `DequeArray`, and `DequeLL`

This comprehensive diagram showcases the hierarchical structure and interaction between different stack, queue, and deque implementations, providing a clear overview of their design and functionality.

**Problems**

**Discussion**

1.  Explain LIFO and FIFO data structures. Compare how stacks and queues are used in real-world situations.

2.  Explore how stacks are implemented using arrays and linked lists. Discuss their efficiency and when to use one over the other.

3.  Investigate dynamic resizing in array-based stacks and queues. Describe its importance and how it affects overall efficiency.

4.  Understand circular representation in array-based queues. Explain how circular indexing works and its advantages in memory efficiency.

5.  Compare linked list–based queues with array-based queues. Discuss their strengths and weaknesses, considering factors like resizing and memory usage.

**Multiple Choice Questions**

1.  What does the Last In, First Out (LIFO) principle mean in the context of a stack?
    1.  Elements are added to the top and removed from the bottom.

    2.  Elements are added to the bottom and removed from the top.

    3.  Elements are added to the top and removed from the top.

    4.  Elements are added to the bottom and removed from the bottom.

2.  Which of the following operations is used to add an element to the top of a stack?
    1.  `enqueue`

    2.  `pop`

    3.  `push`

    4.  `dequeue`

3.  What is the primary purpose of the `push` operation in a stack?
    1.  Remove the top element

    2.  Add an element to the top

    3.  Remove the bottom element

    4.  Add an element to the bottom

4.  Which of the following is true regarding the time complexity of the push operation in an array-based stack?
    1.  *O*(*n*)

    2.  ![$$O(\log n)$$](images/623387_1_En_5_Chapter/623387_1_En_5_Chapter_TeX_IEq5.png)

    3.  *O*(1)

    4.  *O*(*n*²)

5.  What is the purpose of resizing the underlying array in an array-based stack?
    1.  To increase the time complexity of operations

    2.  To decrease the overall capacity of the stack

    3.  To efficiently manage the storage of elements

    4.  To prevent the stack from becoming empty

6.  What principle does a queue follow in terms of element removal?
    1.  Last In, First Out (LIFO)

    2.  First In, First Out (FIFO)

    3.  Random Access

    4.  Stack Order

7.  How are elements added to a queue?
    1.  At any random position

    2.  At the top

    3.  At the rear

    4.  At the front

8.  What is a deque?
    1.  A data structure that follows the LIFO principle

    2.  A data structure that follows the FIFO principle

    3.  A versatile data structure allowing insertion and deletion from both ends

    4.  A data structure with efficient random access

9.  Which implementation ensures efficient space utilization in a deque?
    1.  Linear representation

    2.  Circular representation

    3.  Stack implementation

    4.  Queue implementation

10.  What is the purpose of the `front` marker in a deque?
    1.  Indicates the end of the deque

    2.  Represents the position for enqueuing at the front

    3.  Points to the middle of the deque

    4.  Specifies the position for dequeuing from the front

11.  What operation adds an element to the front of the deque?
    1.  Enqueue Front

    2.  Dequeue Front

    3.  Enqueue Rear

    4.  Dequeue Rear

12.  Which operation removes and returns the element from the front of the deque?
    1.  Enqueue Front

    2.  Dequeue Front

    3.  Enqueue Rear

    4.  Dequeue Rear

13.  Which type of deque operation adds an element to the rear?
    1.  Enqueue Front

    2.  Dequeue Front

    3.  Enqueue Rear

    4.  Dequeue Rear

14.  Which of the following operations removes and returns the element from the rear of the deque?
    1.  Enqueue Front

    2.  Dequeue Front

    3.  Enqueue Rear

    4.  Dequeue Rear

15.  In a deque, what happens when markers reach the end of the underlying array?
    1.  Deque becomes empty.

    2.  Deque performs a resizing operation.

    3.  Circular representation ensures continuous structure.

    4.  Elements are shifted to a new array.

16.  The deque supports operations at both ends, making it suitable for:
    1.  Implementing a stack

    2.  Implementing a queue

    3.  Both implementing a stack and a queue

    4.  Random access operations

17.  What type of data structure is a deque?
    1.  Linear data structure

    2.  Tree data structure

    3.  Graph data structure

    4.  Hash data structure

**Challenge Questions**

1.  Develop a data structure that efficiently supports the operations of both a stack and a queue. Analyze the time complexity of each operation and justify the design choices.

2.  Design an algorithm to simulate the behavior of a double-ended queue (deque) using two stacks. Discuss the efficiency of your implementation in terms of time and space complexity.

3.  Implement a stack using two queues. Explore different strategies for the push and pop operations and analyze the time complexity of each operation. Compare this approach with a traditional array-based stack.

**Programming Problems**

1.  **Dyck Words**

    A Dyck word is a sequence of + 1s and − 1s with the property that the sum of any prefix of the sequence is never negative. For example, + 1, −1, +1, −1 is a Dyck word, but + 1, −1, −1, +1 is not a Dyck word since the prefix + 1 − 1 − 1 < 0\. Consider the relationship between Dyck words and stack operations.

    Provide a C++ code solution demonstrating how Stack `push(x)` and `pop()` operations can be related to Dyck words.

2.  **Matched Strings**

    A matched string is a sequence of {, }, (, ), [, and] characters that are properly matched. For example, ()[] is a matched string, but {()]} is not, since the second { is matched with a ]. Utilize a `Stack` to determine if a given string of length `n` is a matched string.

    Provide a C++ code solution with a time complexity of *O*(*n*).

3.  **Reversing Stack Order**

    Suppose you have a `Stack`, `s`, that supports only the `push(x)` and `pop()` operations. Using only a FIFO `Queue`, reverse the order of all elements in a given `Stack` `s`, which supports only `push(x)` and `pop()` operations.

    Provide a C++ code solution for the reversal.

4.  **Efficient addAll Operation**

    The `List` method `insertAll(i, c)` inserts all elements of the `Collection` `c` into the list at position `i`. (The `insertAt(i, x)` method is a special case where `c={x}`.) Explain why it is not efficient to implement `insertAll(i, c)` by repeated calls to `insertAt(i, x)`. Design and implement a more efficient implementation.

5.  **RandomQueue Design and Implementation**

    Design and implement a `RandomQueue`. This is an implementation of the `Queue` interface in which the `remove()` operation removes an element that is chosen uniformly at random among all the elements currently in the queue. (Think of a `RandomQueue` as a bag in which we can add elements or reach in and blindly remove some random element.) The `add(x)` and `remove()` operations in a `RandomQueue` should run in constant time per operation.

6.  **Treque Design and Implementation**

    Design and implement a `Treque` (triple-ended queue). This is a `List` implementation in which `get(i)` and `set(i, x)` run in constant time, and `insertAt(i, x)` and `removeAt(i)` run in time ![$$O(1 + \min \{i, n-i, |n/2-i|\})$$](images/623387_1_En_5_Chapter/623387_1_En_5_Chapter_TeX_IEq6.png). In other words, modifications are fast if they are near either end or near the middle of the list.

7.  **Array Rotation**

    Implement a method `rotate(a, r)` that “rotates” the array `a` so that `a[i]` moves to `a[(i+r) mod a.length]`, for all `i` in {0, ..., a.length}.

8.  **List Rotation**

    Implement a method `rotate(r)` that “rotates” a `List` so that list item `i` becomes list item `(i+r) mod n`. When run on an `QueueArray`, `rotate(r)` should run in ![$$O(1 + \min \{r, n-r\})$$](images/623387_1_En_5_Chapter/623387_1_En_5_Chapter_TeX_IEq7.png) time.

9.  **Optimizing QueueArray Operations**

    Modify the `QueueArray` implementation so that the shifting done by `insertAt(i, x)`, `removeAt(i)`, and `resize()` is done using the faster `std::copy` method.

# 6. Hash Tables

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figa_HTML.png)

**Objectives**

In this chapter, we will explore hash tables, an incredibly efficient data structure for storing and retrieving data. By the end of this chapter, you will have a thorough understanding of hash tables and their practical applications. Here’s what you can look forward to:

1.  **Introduction to Hashing:** We’ll start with the basics of hashing and its importance in computer science.

2.  **Comparison of Data Structures:** You’ll learn to compare traditional data structures like arrays and linked lists in terms of storage efficiency and access speed, highlighting their strengths and weaknesses.

3.  **Hash Functions:** We will delve into the properties of hash functions, understand what makes a good hash function, and see how they are used in hash tables.

4.  **Collision Resolution:** Handling collisions is critical in hash tables. You’ll explore different techniques such as chaining and open addressing and understand how they work.

5.  **Implementation of Hash Tables:** We’ll guide you through the implementation of hash tables using both chaining and open addressing techniques, with step-by-step code examples.

6.  **Performance Analysis:** You’ll learn to analyze the performance of hash tables, considering factors like time complexity, space complexity, and load factor.

## 6.1 Hashing Introduction

**Hashing** is a fundamental technique in computer science, providing an efficient way to map data to a fixed-size array for rapid data access. This process plays a crucial role in achieving a delicate balance between **storage efficiency** and **quick data access**. When confronted with the challenge of efficiently storing a large dataset or database while requiring speedy access, traditional data structures like arrays or linked lists may not be optimal choices. In this section, we will compare linked lists and arrays to highlight their efficiency trade-offs.

### 6.1.1 Array vs. Linked List

**Arrays** excel in providing constant-time direct access (*O*(1)), but their static allocation limits adaptability. Conversely, **linked lists** dynamically adjust to accommodate elements but can compromise search speed (*O*(*n*)) due to their sequential traversal nature. Table [6.1](#623387_1_En_6_Chapter.xhtml#Tab1) offers a detailed comparison, highlighting these characteristics.

Table 6.1

Comparison Between Arrays and Linked Lists

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaan_HTML.png)

The choice between arrays and linked lists depends on specific application needs, considering factors such as access patterns, adaptability, and memory efficiency.

### 6.1.2 Introducing Hash Tables

Hash tables emerge as a powerful solution to surpass the constraints of both arrays and linked lists. These tables adeptly store a small number, *n*, of integers from a broad range *U* = {0, …, 2^(*w*) − 1}, with *w* representing the bit width. At the heart of hash tables is **hashing**, which employs hash functions to map data efficiently to designated locations within the table.

### 6.1.3 Applications of Hashing

Hashing finds diverse applications across various domains, providing efficient solutions to problems such as

*   **Data Retrieval:** Hash tables are widely employed for quick and efficient data retrieval. They allow rapid access to stored information by mapping keys to specific locations, making them crucial for databases and data management systems.

*   **Caching Mechanisms:** Hashing is used in caching mechanisms to store data that are frequently accessed. By associating data with unique hash codes, systems can quickly retrieve cached information, reducing latency and improving overall performance.

*   **Symbol Tables:** Hash tables are fundamental in implementing symbol tables, mapping keys to values. This is particularly useful in compilers, interpreters, and other language processing applications.

*   **File Systems:** Hashing is instrumental in managing file locations on disk, facilitating swift and organized access to stored data.

### 6.1.4 Usage Example: Management and Analysis of Access Logs

Imagine you are managing access logs for a web service and need to efficiently analyze these logs to quickly retrieve information about access counts from specific IP addresses within a defined timeframe. This can be quite challenging, especially when you need to answer queries promptly. Let’s dive into how we can tackle this.

Consider the task of analyzing access logs and promptly answering queries such as the following.

#### IP Access Log Queries

To effectively manage and analyze these logs, you might need to answer several critical questions:

1.  **Identifying Access from Specific IPs in the Last Hour:** How can we quickly determine if any user accessed the service from a particular IP address during the last hour?

2.  **Counting Access Occurrences:** How can we efficiently calculate the number of times the service was accessed from a specific IP within a given time period?

3.  **Unique IPs Accessed in the Last Hour:** How can we determine the count of distinct IP addresses that accessed the service during the last hour?

Given that one hour of logs can contain millions of lines, processing each query in real time would be impractical. To address this challenge, we need a way to keep track of how many times each IP appears in the last hour of the access log. Let’s call this data structure *C*, which will store the mapping from IPs to their respective counters.

#### Addressing Challenges: IP Conversion

One effective approach is to convert IP addresses into a more manageable format, such as 32-bit integers. This conversion allows us to create an integer array for direct addressing, significantly improving the efficiency of tasks like

access list updates and hourly access analysis.

#### Direct Addressing

Consider the fact that there are 2^(32) different IPv4 addresses. By converting each IP to a 32-bit integer, we can create an integer array *A* of size 2^(32). This array can be used for direct addressing.

**Analysis**

*   **Add:** The operation takes *O*(1) time.

*   **Update:** Each log line update takes *O*(1) time.

*   **Access:** Accessing an element also takes *O*(1) time.

*   **Memory Usage:** The space complexity is *O*(*N*), where *N* is the size of the array.

#### List-Based Mapping

Direct addressing, however, requires an excessive amount of memory. An alternative is to store only active IPs in a list, retaining only the last occurrence of each IP and preserving the order of occurrence.

**Analysis**

If *n* is the number of active IPs:

*   **Append:** The operation takes Θ(1) time.

*   **Update:** Updating the list per log line takes Θ(*n*) time.

*   **Access:** Accessing an element also takes Θ(*n*) time.

*   **Memory Usage:** The space complexity is Θ(*n*).

#### Drawbacks of Array and Linked List–Based Approaches

When dealing with access log data, using arrays for direct addressing and linked lists for storing access counts comes with specific challenges:

First, consider the array-based approach. While employing an array to store access counts for each IP allows for constant time complexity in access, it requires a substantial amount of memory to encompass the entire IP address range. This becomes impractical when dealing with a large number of potential IP addresses, especially in scenarios such as IPv6, where the address space is significantly larger.

Next, think about the linked list–based approach. Utilizing linked lists to store access counts involves time-consuming processes of finding and erasing entries, with a time complexity of Θ(*n*), where *n* is the number of active IPs. This inefficiency becomes more pronounced with a substantial number of access log entries.

#### Hashing: A Compact Solution

Even with IP conversions, the sheer size of IP address spaces poses a memory challenge. This is where hashing comes into play as an elegant solution. Hashing allows for a more compact representation of IP-related data, minimizing memory usage while maintaining fast access times. By employing hash functions, you can efficiently map IP addresses to hash codes and store corresponding access counts. This approach strikes a balance between memory efficiency and query response time.

Using hashing, we can optimize both time and space complexities, enabling efficient management and analysis of large-scale access logs in real-time scenarios. This makes hashing an invaluable tool for handling extensive datasets with the need for quick access and minimal memory overhead.

## 6.2 Hash Functions

**Hash functions** play a fundamental role in the efficacy of **hash tables**. A hash function, denoted as ![$$h: S \rightarrow \{0, 1, \ldots , m-1\}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq1.png) for any set of objects *S* and an integer *m* > 0 (where *m* is referred to as the cardinality of the hash function *h*), should possess the following desirable properties:

*   **Fast Computation:** The hash function should be computationally efficient, facilitating the swift mapping of objects to hash values.

*   **Uniqueness:** Different objects should map to distinct hash values, thereby preventing unnecessary collisions.

*   **Limited Memory Usage:** The memory consumption of the hash function should ideally fall within the bounds of *O*(*m*) space complexity.

### 6.2.1 Use of Hash Functions

In practice, hash functions are essential for efficient data storage and retrieval. They are used to convert data into hash codes, which serve as indices in a hash table. This process ensures quick access to data, making hash functions a cornerstone of effective data management.

One common application of hash functions is in databases, where they index data for rapid retrieval. For example, a database might use a hash function to convert a string (such as a username) into a numerical index, allowing for fast lookups. Hash functions are also crucial in caching, mapping data to cache slots for quick retrieval, thereby reducing latency and improving performance. Additionally, they are fundamental in implementing associative arrays, which store key-value pairs and use hash functions to compute indices into an array of buckets or slots.

In summary, hash functions are indispensable tools in computer science, enabling efficient data storage and retrieval across various applications. Their ability to quickly map data to specific locations in a hash table makes them vital for high-performance computing.

### 6.2.2 Multiplicative Hash Function

The multiplicative hash function is a widely used method for generating hash values for integers, taking advantage of modular arithmetic and integer division for efficient computation. The hash table utilized in this method has a size of 2^(`d`), where `d` is an integer known as the dimension. The hash function is designed to hash an integer `x` ∈ {0, …, 2^(`w`) − 1} using the formula:

![$$\displaystyle \begin{aligned} {} \text{hash(x)} = \frac{(z \cdot x) \mod\ 2^{\mathtt{w}}}{2^{\mathtt{w}-\mathtt{d}}} \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ1.png)

(6.1)

where

![$$\displaystyle \begin{gathered} z \text{ is a randomly chosen odd integer in } [1, 2^{\mathtt{w}}-1]. \\ w \text{ is the word size in bits (e.g., } 32 \text{ or } 64 \text{ bits), representing the size of the input domain}. \\ d \text{ is the number of bits representing the size of the hash table, where the table size is } 2^d. \end{gathered} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equa.png)

The integer values in the range [0, 2^(`w`) − 1] are mapped to corresponding hash values in the hash table, where hash(x) resides in the range [0, 2^(`d`) − 1].

**Note:**

The multiplicative hash function takes advantage of the default integer operations being modulo 2^(`w`), where `w` represents the number of bits in an integer. Additionally, the division by 2^(`w`−`d`) is effectively performed by right-shifting the bits by `w`−`d`, which discards the least significant bits, leaving the most significant bits as the hash value.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaaa_HTML.png)

This code efficiently computes the hash value by performing the multiplication and right shift operations, where `w` and `d` represent the word size and the hash table dimension, respectively.

▪ Example 6.1

Consider an input value `x` `15`, with a word size `w` `32`, table size parameter `d` `8`, and a randomly chosen odd integer `z` `4102541685`.

Substitute the values into the formula:

![$$\displaystyle \begin{aligned} \begin{aligned} \text{hash(15)} &amp; = (\mathtt{x} \cdot \mathtt{z}) \mod\ 2^{32} \gg (32-8) \\ &amp; = (\mathtt{x} \cdot \mathtt{z}) \mod\ 2^{32} \gg 24 \\ &amp; = 83 \end{aligned} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equb.png)

Breaking it down into binary operations:

![$$\displaystyle \begin{aligned} \begin{array}{lll} \text{Binary representation of } \mathtt{z} &amp; : &amp; 1111\,0100\,1000\,0111\,1101\,0001\,0111\,0101 \\ \text{Binary representation of } \mathtt{x} &amp; : &amp; 0000\,1111 \\ \text{Multiplication } \mathtt{x} \cdot \mathtt{z} &amp; : &amp; 1110\,0101\,0011\,1111\,0101\,0100\,0101\,1101\,1011 \\ \text{Modulo } 2^{32} &amp; : &amp; \quad \quad 0101\,0011\,1111\,0101\,0100\,0101\,1101\,1011 \\ \text{Right shift } 24 &amp; : &amp; \quad \quad 0101\,0011 \\ \end{array} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equc.png)

Therefore, the hash value for the input `x` `15` using the multiplicative hash function is 83\. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq2.png)

▪ Example 6.2

Let us assume we have an input value `x` `27` and the randomly chosen odd integer `z` `3221225473`.

Substitute the values into the formula:

![$$\displaystyle \begin{aligned} \begin{aligned} \text{hash(27)} &amp; = (\mathtt{x} \cdot \mathtt{z}) \mod\ 2^{32} \gg (32-8) \\ &amp; = (\mathtt{x} \cdot \mathtt{z}) \mod\ 2^{32} \gg 24 \\ &amp; = 64 \end{aligned} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equd.png)

Breaking it down into binary operations:

![$$\displaystyle \begin{aligned} \begin{array}{lll} \text{Binary representation of } \mathtt{z} &amp; : &amp; 1100\,0000\,0000\,0000\,0000\,0000\,0000\,0001 \\ \text{Binary representation of } \mathtt{x} &amp; :&amp; 0001\,1011 \\ \text{Multiplication } \mathtt{x} \cdot \mathtt{z} &amp; :&amp; \,1\,0100\,0100\,0000\,0000\,0000\,0000\,0000\,0001\,1011 \\ \text{Modulo } 2^{32} &amp; :&amp; \quad \quad \quad 0100\,0000\,0000\,0000\,0000\,0000\,0001\,1011 \\ \text{Right shift } 24 &amp; :&amp; \quad \quad \quad 0100\,0000\\ \end{array} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Eque.png)

Therefore, the hash value for the input `x` `27` using the multiplicative hash function with `w` `32` and `d` `8` is 64\. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq3.png)

### 6.2.3 Generating Hash Codes for Various Data Types

Hash functions are not limited to hashing integers; they can be extended to generate hash codes for strings, numbers, and other data types. Ensuring that different data types can be efficiently hashed is essential for the versatility and robustness of hash tables.

#### Hashing Strings

Hashing a string involves treating the string as a sequence of characters and then combining their ASCII values in a way that produces a unique hash code. A common method is to use polynomial rolling hash functions (see Equation [6.2](#623387_1_En_6_Chapter.xhtml#Equ2)).

![$$\displaystyle \begin{aligned} {} \text{hash(s)} = \left( \sum_{i=0}^{|s|-1} s[i] \cdot p^i \right) \mod\ m \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ2.png)

(6.2)

where

![$$\displaystyle \begin{gathered} s[i] \text{ is the ASCII value of the }i\text{-th character in the string }s. \\ p \text{ is a small prime number, typically 31 or 37}. \\ m \text{ is a large prime number to avoid overflow}. \end{gathered} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equf.png)

Here’s how you can implement this in code:

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaab_HTML.png)

This code computes a polynomial hash for the input string *s*, using *p* as the base and *m* to avoid overflow, ensuring unique hash values for different strings.

▪ Example 6.3

Let us assume that we have a string `"hash"` and use *p* = 31 and *m* = 691.

Substitute the values into the formula:

![$$\displaystyle \begin{aligned} \begin{aligned} \text{hash("hash")} &amp; = (h \cdot 31^0 + a \cdot 31^1 + s \cdot 31^2 + h \cdot 31^3) \mod\ 691 \\ &amp; = (8 \cdot 1 + 1 \cdot 31 + 19 \cdot 31^2 + 8 \cdot 31^3) \mod\ 691 \\ &amp; = (8 + 31 + 18259 + 238328) \mod\ 691 \\ &amp; = 256 \end{aligned} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equg.png)

Breaking it down into steps:

![$$\displaystyle \begin{aligned} \begin{array}{ll} \text{Character ``h'' (ASCII 104):} &amp; 104 - 96 = 8, \text{ contributes } 8 \cdot 31^0 = 8.\\ \text{Character ``a'' (ASCII 97):} &amp; 97 - 96 = 1, \text{ contributes } 1 \cdot 31^1 = 31.\\ \text{Character ``s'' (ASCII 115):} &amp; 115 - 96 = 19, \text{ contributes } 19 \cdot 31^2 = 18259.\\ \text{Character ``h'' (ASCII 104):} &amp; 104 - 96 = 8, \text{ contributes } 8 \cdot 31^3 = 238328.\\ \end{array} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equh.png)

Summing up:

![$$\displaystyle \begin{aligned} 8 + 31 + 18259 + 238328 = 256626\. \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equi.png)

Finally, taking modulo 691:

![$$\displaystyle \begin{aligned} 256626 \mod\ 691 = 256\. \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equj.png)

Therefore, the hash value for the string “hash” is 256\. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq4.png)

#### Hashing Floating-Point Numbers

Hashing floating-point numbers involves considering the bitwise representation of the floating-point value. Since floating-point numbers can have different representations due to precision issues, care must be taken to ensure that the hash function accounts for these.

The hash function for floating-point numbers can be expressed as

![$$\displaystyle \begin{aligned} {} \text{hash(f)} = \sum_{i=0}^{n-1} \left( \text{hash}[i-1] \cdot p + \text{byte}(i) \right) \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ3.png)

(6.3)

where

![$$\displaystyle \begin{gathered} \text{byte}(i) \text{ is the i-th byte of the floating-point representation}. \\ n \text{ is the number of bytes in the floating-point representation}. \\ p \text{ is a small prime number (commonly 31 or 37)}. \\ \text{hash}[-1] = 0\. \end{gathered} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equk.png)

This approach sequentially processes each byte of the floating-point number, combining them with a prime multiplier to produce a unique hash code. Additionally, we can use the multiplicative method to ensure that the hash value fits within the table size.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaac_HTML.png)

This code processes each byte of the floating-point number’s binary representation, multiplying the accumulated hash value by 31 (a small prime) and adding the current byte value, ensuring that the floating-point representation is uniquely hashed.

▪ Example 6.4

Let us assume we have a floating-point number `3.14`.

Substitute the value into the function:

![$$\displaystyle \begin{aligned} \begin{aligned} \text{Binary representation of } 3.14 &amp; : 01000000\, 01001000\, 11110101\, 11000011 \\ \text{Byte values:} &amp; \{195, 245, 72, 64\} \\ \text{Hash value computation:} &amp; \\ &amp; 0 \cdot 31 + 195 = 195, \\ &amp; 195 \cdot 31 + 245 = 6290, \\ &amp; 6290 \cdot 31 + 72 = 195062, \\ &amp; 195062 \cdot 31 + 64 = 6046986\. \end{aligned} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equl.png)

Therefore, the hash value for the floating-point number 3.14 is 6046986\. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq5.png)

#### Hashing Compound Data Types

For compound data types, such as structures or classes, we can hash each member and combine their hash values. This can be achieved by using a combination of different hashing techniques to ensure that the resulting hash value is unique.

A common method to combine hash values is by using a prime multiplier, ensuring that the order and values of the fields uniquely determine the resulting hash code.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaad_HTML.png)

In this implementation, each member of the compound data type (e.g., coordinates of a point) is hashed individually, and their hash values are combined using a prime multiplier.

▪ Example 6.5

Let us assume we have a point `(3, 4)`.

Substitute the values into the function:

![$$\displaystyle \begin{aligned} \begin{aligned} \text{Assume } \text{hash(3)} &amp; = 83, \\ \text{and } \text{hash(4)} &amp; = 110\. \\ \text{Then, } \text{hashPoint((3, 4))} &amp; = 83 \cdot 31 + 110 = 2563 + 110 = 2673\. \end{aligned} \end{aligned}$$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equm.png)

Therefore, the hash value for the point `(3, 4)` is 2673\. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq6.png)

By leveraging these techniques, we can generate efficient and reliable hash codes for various data types, ensuring that our hash tables are versatile and robust enough to handle different kinds of data effectively.

### 6.2.4 Collisions

**Collisions** occur when two distinct objects yield the same hash value, i.e., when *h*(*o*[1]) = *h*(*o*[2]) and *o*[1] ≠ *o*[2]. Collisions are an inherent issue in hash tables because the finite number of hash values (*m*) often cannot uniquely represent every possible input from a much larger set (*S*). The effective handling of collisions is crucial for maintaining the integrity of a hash table.

**Criteria for Good Hash Functions**

A good hash function is indispensable to achieve efficient data retrieval and minimize collisions. It should exhibit the following characteristics:

*   **Random Values:** The hash function should generate hash values with a broad distribution, minimizing clustering and promoting a uniform spread across the hash table.

*   **Deterministic and Fast Computation:** The function must be deterministic, producing the same hash value for the same input every time it is used.

*   **Uniform Distribution:** A good hash function ensures that hash values are uniformly distributed across the range.

*   **Minimal Collisions:** The goal is to minimize collisions as much as possible. By reducing the frequency of collisions, the hash table can maintain efficient operations, preserving the constant time complexity (*O*(1)) that makes hash tables attractive for data storage and retrieval.

**Note:**

Collisions are unavoidable, especially when the input domain is much larger than the hash value range. However, a well-designed hash function reduces the number of collisions and spreads them evenly, ensuring that no single area of the hash table becomes a bottleneck.

In the next section, we will delve deeper into handling collisions through various techniques, such as chaining and open addressing. These strategies optimize hash table performance by efficiently resolving collisions, enhancing both the speed and reliability of data retrieval in real-world applications.

## 6.3 Hash Table Techniques

In this section, we will explore two primary techniques for implementing hash tables, each designed to address the challenge of collisions – instances where two different data items map to the same location.

### 6.3.1 Chaining

**Chaining** utilizes linked lists to efficiently store colliding elements. In this approach, linked lists are created at each hash table index to store colliding elements, allowing multiple items to coexist at the same index. This technique provides an effective way to handle collisions.

Figure [6.1](#623387_1_En_6_Chapter.xhtml#Fig1) illustrates the concept of chaining in hashing. Each bucket in the hash table contains a linked list. When multiple items hash to the same index, they are added to the corresponding linked list. The hash key value and the length of the chain (denoted as *c*) are depicted to demonstrate how chaining accommodates collisions.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig1_HTML.jpg)

Figure 6.1

Chaining: hashing with linked list and collision handling

▪ Example 6.6

Consider the following problem: inserting elements (73, 15, 65, 41, 30, 69, 50) into a hash table using the hash function *h*(*x*) = *x*mod 7\. Figure [6.2](#623387_1_En_6_Chapter.xhtml#Fig2) illustrates the chaining technique in action. Each item is hashed to the corresponding index, and when a collision occurs, it is added to the linked list at that index. The figure shows the resulting linked lists and their contents, demonstrating how chaining effectively handles collisions. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq7.png)

### 6.3.2 Open Addressing

**Open addressing**, also known as **probing**, seeks alternative locations within the table for placement when a collision occurs. This method involves linearly searching for the next available slot or employing more sophisticated probing strategies.

Linear probing is a straightforward example of open addressing. When a collision occurs, linear probing searches for the next available slot in a linear sequence. This technique can lead to clustering, where a group of consecutive slots is filled, increasing the chances of future collisions.

Figure [6.3](#623387_1_En_6_Chapter.xhtml#Fig3) illustrates the concept of linear probing in hashing. When a collision occurs, probing searches for alternative locations to place the item within the hash table. The hash key values and the probing sequence are depicted to demonstrate how linear probing handles collisions.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig2_HTML.jpg)

Figure 6.2

Chaining example: inserting 73, 15, 65, 41, 30, 69, 50 using hash function *h*(*x*) = *x*mod 7

▪ Example 6.7

Consider the following problem: inserting elements (73, 15, 65, 41, 30, 69, 50) into a hash table using the hash function *h*(*x*) = *x*mod 7\. Figure [6.4](#623387_1_En_6_Chapter.xhtml#Fig4) illustrates the probing technique in action. Probes occur when attempting to insert 30 at a location (2) already occupied, and the technique searches for the next available slot. The figure showcases the probing sequence and the corresponding hash key values, demonstrating how the technique efficiently resolves collisions. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq8.png)

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig3_HTML.jpg)

Figure 6.3

Probing: hashing with linear collision resolution

#### Probing Variants

Open addressing involves several variants of probing techniques to handle collisions, including linear probing, quadratic probing, and double hashing.

**Linear Probing**

In linear probing, the probe sequence searches the table in a linear manner. When a collision occurs, the next index is checked in a sequential order.

![$$\displaystyle \begin{aligned} {} \text{hash}(k, i) = (h(k) + i) \mod\ m \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ4.png)

(6.4)

where

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig4_HTML.jpg)

Figure 6.4

Probing example: inserting 73, 15, 65, 41, 30, 69, 50 using hash function *h*(*x*) = *x*mod 7

*   *h*(*k*) is the initial hash value.

*   *i* is the probe number.

*   *m* is the size of the table.

▪ Example 6.8

Consider a hash table of size *m* = 10 and a hash function *h*(*k*) = *k*mod *m*. For an element *k* = 7:

![$$\displaystyle \begin{aligned} \text{hash}(7, 0) &amp; = (7 + 0) \mod\ 10 = 7 \\ \text{hash}(7, 1) &amp; = (7 + 1) \mod\ 10 = 8 \\ \text{hash}(7, 2) &amp; = (7 + 2) \mod\ 10 = 9 \\ \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equn.png)

If index 7 is occupied, the algorithm will try 8, then 9, and so on until an empty slot is found. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq9.png)

**Quadratic Probing**

In quadratic probing, the probe sequence follows a quadratic function, which helps avoid primary clustering (consecutive filled slots).

![$$\displaystyle \begin{aligned} {} \text{hash}(k, i) = (h(k) + c_1 \cdot i + c_2 \cdot i^2) \mod\ m \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ5.png)

(6.5)

where *c*[1] and *c*[2] are constants chosen to avoid primary clustering.

▪ Example 6.9

For *k* = 7, *c*[1] = 1, *c*[2] = 3:

![$$\displaystyle \begin{aligned} \text{hash}(7, 0) &amp; = (7 + 1 \cdot 0 + 3 \cdot 0^2) \mod\ 10 = 7 \\ \text{hash}(7, 1) &amp; = (7 + 1 \cdot 1 + 3 \cdot 1^2) \mod\ 10 = 1 \\ \text{hash}(7, 2) &amp; = (7 + 1 \cdot 2 + 3 \cdot 2^2) \mod\ 10 = 7 \\ \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equo.png)

If index 7 is occupied, the algorithm will try 1, then 7 again, and so on until an empty slot is found. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq10.png)

**Double Hashing**

Double hashing uses a secondary hash function to calculate the step size for the probe sequence, reducing the chances of clustering and providing a more uniform distribution of probes.

![$$\displaystyle \begin{aligned} {} \text{hash}(k, i) = (h_1(k) + i \cdot h_2(k)) \mod\ m \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ6.png)

(6.6)

where *h*[1] and *h*[2] are two different hash functions.

▪ Example 6.10

Let *h*[1](*k*) = *k*mod 10 and *h*[2](*k*) = 1 + (*k*mod 5):

![$$\displaystyle \begin{aligned} \text{hash}(7, 0) &amp; = (7 + 0 \cdot (1 + 7 \mod\ 5)) \mod\ 10 = 7 \\ \text{hash}(7, 1) &amp; = (7 + 1 \cdot (1 + 7 \mod\ 5)) \mod\ 10 = 0 \\ \text{hash}(7, 2) &amp; = (7 + 2 \cdot (1 + 7 \mod\ 5)) \mod\ 10 = 3 \\ \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equp.png)

If index 7 is occupied, the algorithm will try 0, then 3, and so on until an empty slot is found. ![$$\blacksquare $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_IEq11.png)

### 6.3.3 Performance Analysis

Understanding the performance of hash tables involves assessing their time and space complexity. Let us consider the analysis for both chaining and probing approaches.

Before diving into the specifics, let’s define the key parameters involved in the analysis:

*   *n*: The number of different keys currently in the hash table

*   *m*: The cardinality of the hash function, which is also the size of the hash table

*   *c*: The length of the longest chain in the hash table

*   *α*: The load factor, which indicates the average number of elements per bucket

#### Chaining Analysis

Chaining is a technique to implement a hash table by using linked lists to handle collisions.

**Space Complexity**

The space complexity of chaining is *O*(*n* + *m*):

*   *O*(*n*) to store *n* pairs (key, value)

*   *O*(*m*) to store the array *A* of size *m*

**Time Complexity**

The time complexity of chaining is *O*(*c* + 1), where *c* is the length of the longest chain. This time complexity arises because, in the worst case, you may need to traverse the longest chain to find, insert, or delete an element.

To optimize both *m* and *c*, consider

*   Improving the hash function to generate more unique hash codes

*   Redistributing elements between buckets

*   Using techniques such as dynamic resizing

**Advantages**

*   Simple and straightforward to implement.

*   Handles collisions dynamically by growing the linked lists, allowing for a flexible table size.

*   Deletion is straightforward as it involves removing an element from a linked list.

**Disadvantages**

*   May result in unevenly distributed chains, especially if the hash function does not distribute values uniformly.

*   Linked lists introduce additional memory overhead due to pointer storage.

*   Performance degrades as the load factor increases, especially if chains grow significantly longer.

#### Probing Analysis

The time complexity of probing depends on the specific probing strategy employed. In the worst case, with linear probing, the time complexity can degrade to Θ(*m*) when the table is nearly full. Let’s examine the advantages and disadvantages of the different probing variants.

**Linear Probing**

**Advantages** **Disadvantages**

*   Prone to primary clustering.

*   Performance degrades as the load factor increases.

*   Simple to implement.

*   Requires only one hash function.

**Quadratic Probing**

**Advantages** **Disadvantages**

*   Secondary clustering can still occur.

*   Requires careful selection of constants to ensure all slots are visited.

*   May not find an empty slot if the table is more than half full.

*   Reduces primary clustering compared to linear probing.

*   Effective for moderate load factors.

**Double Hashing**

**Advantages** **Disadvantages**

*   More complex to implement due to the need for two hash functions.

*   Requires careful selection of hash functions to avoid common multiples.

*   Requires two good hash functions.

*   Minimizes clustering by using two independent hash functions.

*   Provides a uniform distribution of probes.

#### Load Factor

The load factor (*α*) is a critical parameter that influences the performance of hash tables. It is defined as

![$$\displaystyle \begin{aligned} {} \alpha = \frac{n}{m} \end{aligned} $$](images/623387_1_En_6_Chapter/623387_1_En_6_Chapter_TeX_Equ7.png)

(6.7)

**Note:**

A high load factor indicates a high table occupancy, potentially leading to more collisions. Maintaining a balanced load factor is crucial for efficient hash table performance. Generally, keeping *α* below 0.7 helps balance performance and memory usage.

#### Comparison

While chaining has a relatively constant time complexity, probing’s time complexity can degrade as the table occupancy increases. Chaining often outperforms probing in terms of average-case performance, but the choice between them depends on factors such as expected data distribution and the specific use case (see Table [6.2](#623387_1_En_6_Chapter.xhtml#Tab2)).

Table 6.2

Comparison Between Chaining and Probing Techniques

| **Aspect** | **Chaining** | **Probing** |
| --- | --- | --- |
| **Time Complexity** | Consistent | May degrade with higher occupancy |
| **Space Complexity** | Higher (linked lists) | Lower |
| **Load Factor Tolerance** | More tolerant | May suffer from increased collisions |
| **Dynamic Resizing** | Suitable | May require rehashing |

Understanding these techniques and their performance implications is crucial for effectively using hash tables in various applications. In the next chapter, we will delve into advanced hash table techniques, further exploring their implementation details, performance characteristics, and practical applications.

## 6.4 Hash Table Implementation

Implementing a hash table involves translating the abstract concepts discussed earlier into concrete code. This section will guide you through implementing a hash table using two common techniques: chaining and open addressing.

### 6.4.1 Chaining

In the chaining implementation, we use an array of linked lists. Specifically, we utilize an array of dynamic arrays, where each dynamic array holds a linked list of elements. This approach helps in managing collisions by storing multiple elements in the same index through linked lists.

The `ChainedHashTable` class, inheriting from the `ISet` interface, implements the required functionalities using the composition of `SinglyLL` and `DynamicArray`. The class diagram in Figure [6.5](#623387_1_En_6_Chapter.xhtml#Fig5) showcases the relationships and functions.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig5_HTML.jpg)

Figure 6.5

UML class diagram of `ChainedHashTable`. The `ChainedHashTable` class inherits from `ISet` and is composed of `SinglyLL` and `DynamicArray`

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaae_HTML.png)

The `ChainedHashTable` class incorporates a `DynamicArray` named `table` to store linked lists. The hash function, using multiplicative hashing, is implemented with parameters such as `W` (word size), `D` (table size), and `Z` (a randomly chosen odd number).

#### Lookup Operation

The `contains` function searches for an element in the hash table. It looks for the element in the linked list at the computed index. The average-case **time complexity** is *O*(1), but it can degrade to *O*(*c*) in the worst case.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaaf_HTML.png)

#### Add Operation

The `add` function is responsible for adding an element to the hash table. It checks if the element is already present using the `contains` function and adds it to the linked list at the computed index. The average-case **time complexity** is *O*(1) due to uniform distribution, but it can degrade to *O*(*c*) in the worst case, where *c* is the length of the longest chain.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaag_HTML.png)

#### Remove Operation

The `remove` function removes an element from the hash table. It searches for the element in the linked list at the computed index and removes it if found. The average-case **time complexity** is *O*(1), but it can degrade to *O*(*c*) in the worst case.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaah_HTML.png)

### 6.4.2 Linear Probing

In the probing implementation, we use an array of elements represented by `Dynamic` `Array`. In a `LinearHashTable`, there are three types of entries that can be stored:

*   `DATA`: Actual values in the `ISet` that we are representing

*   `FREE` values: At array locations where no data has ever been stored

*   `DELETED` values: At array locations where data was once stored but has since been deleted

We introduce an additional array named `status` to keep track of the status of each slot in the table. The `status` array uses 0 to represent `FREE` slots, 1 for `OCCUPIED` slots, and 2 for slots that have been marked as `DELETED`. This enables us to distinguish between null values and deleted values.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaai_HTML.png)

To efficiently handle the operations, we maintain the invariant that the table’s capacity is greater than or equal to twice the number of non-null values (`capacity - size`).

The class diagram in Figure [6.6](#623387_1_En_6_Chapter.xhtml#Fig6) shows the relationships and functions of `LinearHash` `Table`, which inherits from `ISet` and is composed of `DynamicArray`.

Let’s delve into the operations of linear probing in hash tables with a series of illustrative examples and corresponding figures to provide clarity.

First, consider the initial state of the table where all slots are marked as `FREE`. When we add the element 73, the hash function computes its index as `hash(73) = 73 % 7 = 3`. As shown in Figure [6.7](#623387_1_En_6_Chapter.xhtml#Fig7), index 3 becomes `OCCUPIED` and the count of non-`FREE` slots, `size`, is incremented to 1.

Next, we demonstrate the process of adding another element, 30\. The hash function determines the initial index as 2, which is already `OCCUPIED`. Linear probing directs us to the next index, 3, which is also `OCCUPIED`. Continuing the search, we find index 4 is `FREE`. Hence, 30 is inserted at index 4, changing its state to `OCCUPIED`, and `size` is updated to 5, as illustrated in Figure [6.8](#623387_1_En_6_Chapter.xhtml#Fig8).

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig6_HTML.jpg)

Figure 6.6

`LinearHashTable` UML class diagram. `LinearHashTable` inherits from `ISet` and is composed of `DynamicArray<T>`

When an element needs to be removed, such as 73, the hash function locates it at index 3, which is in the `OCCUPIED` state. After removal, index 3’s state is changed to `DELETED`, as depicted in Figure [6.9](#623387_1_En_6_Chapter.xhtml#Fig9).

Lastly, Figure [6.10](#623387_1_En_6_Chapter.xhtml#Fig10) showcases the addition of the element 50\. The hash function calculates the index as `hash(50) = 50 % 7 = 1`. Both indexes 1 and 2 are `OCCUPIED`. The probing continues until it reaches index 3, which is `DELETED`. Therefore, 50 is inserted at index 3, and its state is updated to `OCCUPIED`.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig10_HTML.jpg)

Figure 6.10

Adding the element 50\. The hash value is calculated as `hash(50) = 50 % 7 = 1`, but indexes 1 and 2 are `OCCUPIED`. The first non-`OCCUPIED` index found is 3, which has a state of `DELETED`. Therefore, 50 is inserted at index 3, and its state is changed to `OCCUPIED`

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig9_HTML.jpg)

Figure 6.9

Removing the element 73\. Located at index 3 with state `OCCUPIED`. After removal, index 3’s state becomes `DELETED`

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig8_HTML.jpg)

Figure 6.8

Adding the element 30\. Initial index 2 is `OCCUPIED`, continuing to index 3 (`OCCUPIED`), and finally inserting 30 at index 4 (`FREE`), changing its state to `OCCUPIED` and setting `size = 5`

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig7_HTML.jpg)

Figure 6.7

Initial state of the table with all slots marked as `FREE` and the state changed after adding 73

Tracking the state of each slot in the hash table is essential for efficient operation of the hash table. It allows for proper handling of insertions, deletions, and searches, ensuring that the table remains effective even as elements are added and removed.

#### Lookup Operation

The `contains` operation in a `LinearHashTable` is straightforward. We start at array entry `t[i]`, where `i = hash(x)`, and search entries `t[i]`, `t[(i+1) mod capacity]`, `t[(i+2) mod capacity]`, and so on, until we find an index `i’` such that either `t[i’] = x` or `t[i’] = null`. In the former case, we return `t[i’]`, and in the latter case, we return `null`.

When searching for an element, the following scenarios may occur:

*   **Case 1:** The desired element is found at the initial index `i`, and its status is not `DELETED`. In this case, the element is returned directly.

*   **Case 2:** We encounter `DELETED` slots or `OCCUPIED` slots that do not match the desired element. We continue the search by incrementing the index until a `FREE` slot is found, indicating that the element is not present.

The worst-case **time complexity** for `contains` is *O*(size), as it depends on the number of slots traversed during the search.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaaj_HTML.png)

#### Add Operation

The `add` operation in a `LinearHashTable` aims to insert an element into the hash table. It checks if the element is already present using `contains(x)`. The operation then searches for the next available slot and stores `x` at that location, incrementing `size` if necessary.

When adding an element using `add`, the following scenarios may occur:

*   **Case 1:** The desired element is already present in the table. The `find` operation identifies a match, and the function returns `false`, indicating that the addition was unsuccessful.

*   **Case 2:** The table exceeds 80% occupancy. In this situation, the table is resized to accommodate more elements efficiently.

*   **Case 3:** The next available slot for insertion is found by probing through the table. The element is added to the table, and the counter `size` is updated accordingly.

The average-case **time complexity** is *O*(1), but in the worst case, it can degrade to *O*(*n*), where *n* is the table capacity.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaak_HTML.png)

#### Remove Operation

The `remove` operation removes an element from the hash table. It searches for the element and sets the corresponding entry to `DELETED`. The average-case **time complexity** is *O*(1), but in the worst case, it can degrade to *O*(*n*).

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaal_HTML.png)

#### Resize Operation

The `resize` operation is responsible for resizing the hash table when needed. The new capacity (`newCapacity`) is determined based on the current number of elements (`size`), ensuring sufficient space to maintain efficient performance. A new array `tnew` is created with the updated size, and all occupied elements from the existing array `table` are rehashed and inserted into `tnew`.

![](images/623387_1_En_6_Chapter/623387_1_En_6_Figaam_HTML.png)

The `resize` operation ensures that the new size accommodates at least three times the number of elements (`3 * size`). This approach helps in maintaining a balanced load factor, minimizing collisions, and ensuring efficient performance. The resizing process involves

*   Calculating the **new capacity** by left-shifting (`<<`) until it is at least three times the current size

*   Creating new arrays for `table` and `status`, both initialized with the new capacity

*   Rehashing and reinserting all elements from the old table to the new one, ensuring that each element is placed correctly in the resized array

*   Deleting the old arrays and updating the class pointers to reference the new, resized arrays

The **time complexity** for `resize` is *O*(*n*), where *n* is the number of elements in the hash table, as each element must be rehashed and inserted into the new table.

### 6.4.3 Hash Table Performance Comparison

The performance of hash tables varies based on the collision resolution strategy used, such as chaining or probing. Table [6.3](#623387_1_En_6_Chapter.xhtml#Tab3) compares the worst-case time complexity of various operations for chaining and probing techniques, highlighting the potential performance differences between these approaches.

Table 6.3

Worst-Case Time Complexity Comparison for Hash Table Operations Using Chaining and Probing

| **Operation** | **Chaining** | **Probing** |
| --- | --- | --- |
| `add(item)` | *O*(*c*) | *O*(*n*) |
| `contains(item)` | *O*(*c*) | *O*(*n*) |
| `remove(item)` | *O*(*c*) | *O*(*n*) |

*   **Chaining:** The time complexity for operations such as `add`, `contains`, and `remove` is *O*(*c*), where *c* is the length of the longest chain in the hash table. This is because each operation may need to traverse the linked list (chain) to find, add, or remove the desired item.

*   **Probing:** In probing, the worst-case time complexity for the operations can degrade to *O*(*n*), where *n* is the number of elements in the table. This degradation occurs due to the linear search required to find an open slot or the desired element, especially when the table is nearly full.

While chaining provides relatively consistent performance by managing collisions through linked lists, probing can suffer from performance degradation as the table occupancy increases, making it more suitable for scenarios with low to moderate load factors.

## 6.5 Summary

In this chapter, we have explored hash tables, a fundamental data structure in computer science that allows for efficient data storage and retrieval. We began by comparing traditional data structures, such as arrays and linked lists, highlighting their respective advantages and limitations. This comparison set the stage for understanding why hash tables are a superior choice in many scenarios.

We then introduced the concept of hashing, discussing the properties of good hash functions, including fast computation, uniqueness, and minimal memory usage. Understanding these properties is crucial for implementing effective hash tables.

Next, we examined different methods for handling collisions, such as chaining and open addressing. Detailed explanations, examples, and illustrations were provided to clarify these techniques. We also delved into the implementation of hash tables using both chaining and open addressing. The code examples and diagrams offered a practical guide to these implementations.

Performance analysis of hash tables was another key focus, emphasizing the importance of the load factor and the impact of different collision resolution strategies on time and space complexity. This analysis helps to select the most appropriate technique based on specific requirements.

Finally, we explored the applications of hashing in various domains, demonstrating its versatility and efficiency in tasks such as data retrieval, caching, and managing symbol tables and file systems.

Overall, this chapter has equipped you with a solid understanding of hash tables, their implementation, and their applications. You are now well prepared to leverage hash tables in your own projects, ensuring efficient data management and retrieval.

The class diagram in Figure [6.11](#623387_1_En_6_Chapter.xhtml#Fig11) provides an overview of the hash table implementations discussed in this chapter, highlighting the relationships and interactions between the various components.

**Problems**

**Discussion**

![](images/623387_1_En_6_Chapter/623387_1_En_6_Fig11_HTML.jpg)

Figure 6.11

Class diagram for hash table implementations. This diagram includes `ChainedHashTable`, `LinearHashTable`, and their relationships with other classes

1.  What are the trade-offs inherent in traditional data structures such as arrays and linked lists in terms of storage efficiency and access speed?

2.  How do hash tables efficiently store a small number of integers from an extensive range, and what role do hash functions play in this process?

3.  What are the essential characteristics of good hash functions, and why is collision resolution crucial to maintaining the integrity of a hash table?

4.  Explain the concept of a multiplicative hash function and describe its implementation involving modular arithmetic and integer division.

5.  Compare and contrast the collision resolution techniques of chaining and linear probing in hash tables.

6.  What factors should be considered when evaluating the strengths and weaknesses of chaining and linear probing, including time complexity, space complexity, load factor tolerance, and dynamic resizing?

7.  How does hashing find applications in various domains, including data retrieval, caching mechanisms, symbol tables, and file systems?

8.  Describe the key components of a hash function, including fast computation, uniqueness, and limited memory usage. Why are these properties important for efficient hash functions?

9.  Walk through the steps of the multiplicative hash function for a given input value and the randomly chosen odd integer, demonstrating the calculation of the hash value.

10.  Discuss the potential impact of a poorly designed hash function on the performance of a hash table. Provide examples of hash functions that might lead to suboptimal results and explain why.

11.  Why is it important to track the status of slots in a hash table? Discuss how marking slots as `DELETED` can impact performance and future insertions.

12.  Describe the process and challenges of resizing a hash table. What considerations should be taken into account to maintain efficiency?

13.  How do probing techniques like quadratic probing and double hashing differ from linear probing in terms of handling collisions?

**Multiple Choice Questions**

1.  In the context of hashing, what is the role of hash functions?
    1.  Determine the load factor

    2.  Map data to specific locations in a fixed-size array

    3.  Perform arithmetic operations

    4.  Sort the data

2.  Which technique involves using linked lists to handle collisions in hash tables?
    1.  Probing

    2.  Chaining

    3.  Clustering

    4.  Hash folding

3.  What is the advantage of a multiplicative hash function in generating hash values?
    1.  Limited distribution

    2.  Slow computation

    3.  Modular arithmetic

    4.  Fixed hash table size

4.  When comparing arrays and linked lists in terms of space efficiency, which statement is correct?
    1.  Arrays have dynamic size, while linked lists have a fixed size.

    2.  Arrays have constant access time, while linked lists have variable time.

    3.  Arrays have limited adaptability, while linked lists are flexible.

    4.  Arrays have minimal memory overhead, while linked lists have higher overhead.

5.  What is a key characteristic of a good hash function?
    1.  Slow computation

    2.  Limited memory usage

    3.  Frequent collisions

    4.  Deterministic

6.  In a hash table with open addressing, what happens when all slots are occupied, and an insertion is attempted?
    1.  Dynamic resizing occurs automatically.

    2.  The hash table rejects the insertion.

    3.  Collision resolution strategy is applied.

    4.  The insertion is delayed until a slot is available.

7.  How does dynamic resizing contribute to the efficiency of a hash table?
    1.  Reduces the need for a good hash function

    2.  Eliminates collisions entirely

    3.  Adjusts the table size to maintain a suitable load factor

    4.  Increases the space complexity

8.  Consider a hash table with a load factor close to 1\. What impact does this high load factor have on the table’s performance?
    1.  Improved adaptability

    2.  Reduced number of collisions

    3.  Increased likelihood of collisions

    4.  Faster access times

9.  Which of the following is a disadvantage of using chaining for collision resolution in hash tables?
    1.  Increased memory usage due to linked lists

    2.  Difficulty in handling deletions

    3.  Inability to store different data types

    4.  Complexity of the hash function

10.  In linear probing, what is the primary cause of performance degradation as the hash table fills up?
    1.  Hash function complexity

    2.  Clustering

    3.  Dynamic resizing

    4.  Load factor

11.  Which of the following best describes quadratic probing?
    1.  Probing linearly to resolve collisions

    2.  Using two hash functions for probing

    3.  Probing using a quadratic function to resolve collisions

    4.  Probing randomly to resolve collisions

12.  What is a common characteristic of double hashing?
    1.  Using a single hash function twice

    2.  Using two independent hash functions

    3.  Applying a quadratic function to the hash values

    4.  Probing with a constant interval

13.  Why is it essential to reset the status array during the resize operation in a hash table?
    1.  To free up memory

    2.  To reinitialize hash values

    3.  To ensure accurate tracking of slot statuses

    4.  To improve hash function efficiency

**Challenge Questions**

1.  Investigate the concept of cuckoo hashing. Explain how it works, its advantages, and scenarios where it outperforms other collision resolution strategies. Discuss any potential challenges or limitations associated with cuckoo hashing.

2.  Consider the implementation of a distributed hash table (DHT) in a peer-to-peer network. Discuss the key challenges involved in designing and maintaining a DHT, including issues related to scalability, fault tolerance, and load balancing.

3.  Delve into the world of cryptographic hash functions. Explain the properties that make a hash function suitable for cryptographic applications. Discuss common cryptographic hash functions, their use cases, and any vulnerabilities or attacks associated with them.

**Programming Problems**

1.  **Basic Multiplicative Hash Function Calculation**

    Given an input value `x` and a predefined odd integer `z`, calculate the hash value using the multiplicative hash function. Assume `w` = 32 and `d` = 10.
    *   Input value `x` = 12345

    *   Odd integer `z` = 2654435769

    Calculate the hash value and provide a step-by-step breakdown of the computation, including the binary representation of each step.

2.  **Implementing and Analyzing Hash Function Distribution**

    Implement a multiplicative hash function in C++ and analyze the distribution of hash values. Use the following parameters for the hash function:
    1.  Implement the multiplicative hash function in C++.

    2.  Compute the hash values for each input value from `x` = 1 to `x` = 100.

    3.  Analyze and discuss the distribution of the hash values.

    *   Odd integer `z` = 2654435769 (simplified for ease of calculation)

    *   Parameters `w` = 32, `d` = 8

    *   A series of input values: `x` = 1, 2, 3, …, 100

3.  **Hash Table Operations**

    Implement a hash table using chaining and linear probing in C++. Perform the following operations and analyze their performance:
    1.  Insert elements: 5, 28, 19, 15, 20, 33, 12, 17, 10

    2.  Find elements: 19, 20, 99

    3.  Remove elements: 28, 15, 33

    Compare the time complexity of each operation in both implementations and discuss any differences observed.

4.  **Load Factor and Performance**

    Design an experiment to analyze the impact of the load factor on the performance of a hash table with linear probing. Vary the load factor from 0.1 to 0.9 and measure the average time taken for insertion, search, and deletion operations. Plot the results and provide an analysis.

5.  **Evaluating Hash Functions**

    Given two hash functions:
    *   *h*[1](*k*) = *k*mod 11

    *   *h*[2](*k*) = 1 + (*k*mod 10)

    Evaluate the performance of double hashing using these hash functions. Implement the hash table and perform a series of insertions, searches, and deletions. Compare the results with those of linear and quadratic probing.

6.  **Optimal Hash Code Assignment**

    A certain university assigns sequential integers as student numbers, starting from zero and now in the millions. For a class of 100 first-year students, we need to determine whether it is more sensible to use the first two digits or the last two digits of their student numbers to generate hash codes. Provide a C++ solution and justify your choice based on efficiency and potential issues.

7.  **Designing a Hash Table for Usernames**

    A social media platform needs to design a hash table to store user profiles, each identified by a unique username. The usernames are alphanumeric and can be up to 15 characters long. Design a hash function that minimizes collisions and justifies your choice. Implement the hash function in C++ and simulate the insertion of the following usernames: “alice123,” “bob_smith,” “charlie789,” “david456,” and “eve_jones.” Analyze the distribution of these usernames in the hash table.

# 7. Trees

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figa_HTML.png)

**Objectives**

In this chapter, we will explore binary search trees (BSTs) and AVL trees, essential data structures for efficient data storage, retrieval, and manipulation. By the end of this chapter, you will have a thorough understanding of these tree structures and their practical applications. Here’s what you can look forward to:

1.  **Fundamentals of Binary Search Trees:** We will start with the basics of BSTs, their structure, and their importance in computer science. You will understand how BSTs maintain an ordered structure that facilitates efficient search operations.

2.  **Basic Operations in BSTs:** You will learn how to perform insertion, deletion, and searching operations in BSTs. We will delve into the mechanics of these operations, ensuring you understand how they maintain the BST properties.

3.  **Properties and Variants of Binary Trees:** We will explore different types of binary trees, including full, complete, and perfect binary trees. You will learn their unique properties and how these properties impact their applications.

4.  **Introduction to AVL Trees:** AVL trees are introduced as a solution to the unbalancing problem in BSTs. You will understand their self-balancing property and how it ensures logarithmic operation times.

5.  **Rotations in AVL Trees:** Handling imbalances in AVL trees involves rotations. We will discuss different rotation techniques, such as left rotation, right rotation, left-right rotation, and right-left rotation, and see how they maintain the AVL property.

6.  **Implementation of AVL Trees:** We will guide you through the implementation of AVL trees, covering class definitions and methods for insertion, deletion, and balancing the tree. Step-by-step code examples will help you solidify your understanding.

7.  **Performance Analysis:** Finally, you will learn to analyze the performance of AVL trees, considering factors like time complexity and space complexity. We will compare the efficiency of operations in AVL trees to those in unbalanced BSTs.

## 7.1 Binary Trees

A tree is a nonlinear data structure that consists of nodes connected by edges. It is defined as a collection of nodes, where each node can have zero or more child nodes, and there is exactly one root node with no parent. In this section, we will delve into a specific type of tree known as a binary tree.

### 7.1.1 Introduction to Binary Trees

**Binary trees** are a type of data structure where each node has at most two children, referred to as the left child and the right child. This structure allows for efficient data storage, retrieval, and manipulation. Binary trees are used in various applications, such as expression parsing, decision-making processes, and data sorting.

Figure [7.1](#623387_1_En_7_Chapter.xhtml#Fig1) illustrates a typical binary tree structure, showing the parent and the left and right children of a node `u` in a binary tree.

### 7.1.2 Properties of Binary Trees

Before we explore different types of binary trees, let’s first understand some fundamental properties they possess.

Binary trees possess several key properties that make them useful:

*   **Maximum Nodes:** A binary tree of height *h* has at most 2^(*h*+1) − 1 nodes.

*   **Minimum Height:** A binary tree with *n* nodes has a minimum height of ⌈log[2](*n* + 1)⌉− 1.

*   **Leaf Nodes:** A binary tree with *n* nodes has at least ![$$ \lceil \frac {n}{2} \rceil $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq1.png) leaf nodes.

### 7.1.3 Types of Binary Trees

Binary trees come in several varieties, each with its unique properties and applications:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig1_HTML.jpg)

Figure 7.1

The parent, left child, and right child of the node `u` in a `BinaryTree`

*   **Full Binary Trees:** Every node has either zero or two children.

*   **Complete Binary Trees:** All levels are fully filled except possibly for the last level, which is filled from left to right.

*   **Perfect Binary Trees:** All internal nodes have exactly two children, and all leaf nodes are at the same level.

Figures [7.2](#623387_1_En_7_Chapter.xhtml#Fig2), [7.3](#623387_1_En_7_Chapter.xhtml#Fig3), and [7.4](#623387_1_En_7_Chapter.xhtml#Fig4) illustrate these types of binary trees.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig4_HTML.jpg)

Figure 7.4

An example of a perfect binary tree where all internal nodes have exactly two children, and all leaf nodes are at the same level

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig3_HTML.jpg)

Figure 7.3

An example of a complete binary tree where all levels are fully filled except possibly for the last level, which is filled from left to right

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig2_HTML.jpg)

Figure 7.2

An example of a full binary tree where every node has either zero or two children

### 7.1.4 Representation of Binary Trees

Binary trees can be represented in various ways in memory, primarily using arrays or linked lists.

#### Using Arrays

In an array representation, a binary tree is stored in a sequential manner. For a node at index *i*:

*   The left child is at index 2*i* + 1.

*   The right child is at index 2*i* + 2.

*   The parent is at index ![$$ \lfloor \frac {i-1}{2} \rfloor $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq2.png).

This representation is particularly efficient for complete binary trees. Figure [7.5](#623387_1_En_7_Chapter.xhtml#Fig5) shows the array representation of a binary tree.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig5_HTML.jpg)

Figure 7.5

Array representation of a binary tree. The left child of the node at index *i* is at index 2*i* + 1, and the right child is at index 2*i* + 2\. The parent is at index ![$$ \lfloor \frac {i-1}{2} \rfloor $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq3.png)

To implement a binary tree using a dynamic array class, consider the following code:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaa_HTML.png)

#### Using Linked Lists

In a linked list representation, each node is an object containing **four** fields: the data, a pointer to the left child, a pointer to the right child, and a pointer to the parent. This representation is flexible and supports dynamic binary trees where the structure can change frequently.

Figure [7.6](#623387_1_En_7_Chapter.xhtml#Fig6) shows the structure of a node in a linked list representation.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig6_HTML.jpg)

Figure 7.6

A node in a linked list representation of a binary tree, containing data, pointers to the left and right children, and a pointer to the parent

Each node in a binary tree can be represented by a `struct`, which includes pointers to the left child, right child, and the parent:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaab_HTML.png)

Figure [7.7](#623387_1_En_7_Chapter.xhtml#Fig7) illustrates a node in a binary tree with its left and right pointers pointing to new nodes, while the parent pointer is set to `nullptr`, indicating that it is the root node.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig7_HTML.jpg)

Figure 7.7

A binary tree node with left and right pointers pointing to new nodes. The parent pointer is set to `nullptr`, indicating it is the root node

The binary tree itself can be represented by a pointer to its root node, denoted as `root`.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaac_HTML.png)

### 7.1.5 Computing Size, Height, and Depth

In binary trees, certain properties, such as the size, height, and depth of the nodes, are important metrics. These can be computed using recursive algorithms.

#### Depth of a Node

The **depth** of a node is the number of edges from the node to the tree root node. The implementation of the depth computation is shown below:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaad_HTML.png)

For an array representation, the depth of a node at index *i* can be computed using the formula ⌊log[2](*i* + 1)⌋.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaae_HTML.png)

#### Size of the Tree

The **size** of a tree is the total number of nodes present in the tree. The following recursive implementation computes the size of the tree:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaf_HTML.png)

For an array representation, the size of the tree is simply the length of the array.

#### Height of a Node

The **height** of a node is the number of edges on the longest path from the node to a leaf. The following code implements the height computation:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaag_HTML.png)

For an array representation, the height of the tree can be computed using the formula ⌊log[2](*n*)⌋, where *n* is the number of nodes. The following code for this calculation is

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaah_HTML.png)

### 7.1.6 Destroying a Binary Tree

Properly destroying a binary tree is crucial to avoid memory leaks, especially in dynamic tree structures where nodes are allocated on the heap. Destruction involves recursively deleting all nodes, starting from the leaves and progressing up to the root.

The following destructor method ensures that the binary tree is safely and completely deleted:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaai_HTML.png)

The `deleteSubTree` function recursively deletes the left and right subtrees of a node before deleting the node itself, ensuring that all allocated memory is released properly.

### 7.1.7 Binary Tree Traversal Methods

Traversing a binary tree involves visiting all its nodes in a specific order to perform various operations such as search, sort, or modify the tree. Traversal strategies are broadly classified into two categories: Depth-First Search (DFS) and Breadth-First Search (BFS).

#### Depth-First Traversal

Depth-First Traversal explores as deep as possible down each branch before backtracking. This category includes the following methods, as illustrated in Figure [7.8](#623387_1_En_7_Chapter.xhtml#Fig8):

*   **In-Order Traversal (**![](images/623387_1_En_7_Chapter/623387_1_En_7_IEq7_HTML.gif)**):** Processes the left subtree, the current node, and then the right subtree. It is especially useful for binary search trees to retrieve data in sorted order.

*   **Pre-order Traversal (Root-**![](images/623387_1_En_7_Chapter/623387_1_En_7_IEq8_HTML.gif)**):** Visits the current node before its subtrees. This method is advantageous for cloning a tree or evaluating prefix expressions.

*   **Post-Order Traversal (**![](images/623387_1_En_7_Chapter/623387_1_En_7_IEq9_HTML.gif)**-Root):** Accesses the current node after its subtrees. It is typically employed for deleting a tree or evaluating postfix expressions.

Recursion is an intuitive and efficient way to implement tree traversals due to the recursive nature of trees themselves.

#### Breadth-First Traversal

Breadth-First Traversal, or Level-Order Traversal, visits nodes across each level before proceeding to the next. This approach is executed using a queue and is ideal when all nodes at one level must be processed before moving to the next, as shown in Figure [7.9](#623387_1_En_7_Chapter.xhtml#Fig9).

*   **Level-Order Traversal:** Begins at the root, moving level by level and from left to right across the tree. It is often used in scenarios that require processing at each level, such as in Breadth-First Search algorithms.

### 7.1.8 Implementation of Traversal Techniques

There are four primary methods of traversal that suit different needs, detailed below.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig9_HTML.jpg)

Figure 7.9

Illustration of Breadth-First (Level-Order) Traversal on a binary tree

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig8_HTML.jpg)

Figure 7.8

Illustration of Depth-First Traversal methods on a binary tree

#### Pre-order Traversal

In Pre-order Traversal, each node is processed before its child nodes. It is particularly useful for copying the tree or constructing prefix expressions. The order of visitation is as follows: root, left subtree, right subtree.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaj_HTML.png)

#### In-Order Traversal

In In-Order Traversal, nodes are visited in a manner that results in visiting them in an ascending order, which is especially beneficial in binary search trees to retrieve data in sorted order. The order is as follows: left subtree, root, right subtree.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaak_HTML.png)

#### Post-Order Traversal

Post-Order Traversal processes a node after its child nodes have been processed, making it suitable for operations like tree deletions or evaluating postfix expressions. The sequence is as follows: left subtree, right subtree, root.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaal_HTML.png)

#### Level-Order Traversal

Level-Order Traversal visits each level of the tree from left to right and is typically implemented using a queue. This method is ideal for scenarios that require visiting nodes in a breadth-first manner.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaam_HTML.png)

### 7.1.9 Traversing Binary Trees – Examples

To illustrate the practical use and distinct order of visits of each traversal method, consider the binary tree shown in Figure [7.10](#623387_1_En_7_Chapter.xhtml#Fig10).

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig10_HTML.jpg)

Figure 7.10

A binary tree example

#### Example of Pre-order Traversal

▪ Example 7.1

For the given tree (Figure [7.10](#623387_1_En_7_Chapter.xhtml#Fig10)), in Pre-order Traversal, we first visit the node, then the left subtree, and finally the right subtree. The Pre-order Traversal would be

```
A, B, D, E, C, F
```

![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq7.png)

#### Example of In-Order Traversal

▪ Example 7.2

For the given tree (Figure [7.10](#623387_1_En_7_Chapter.xhtml#Fig10)), in In-Order Traversal, we first visit the left subtree, then the node, and finally the right subtree. The In-Order Traversal would be

```
D, B, E, A, C, F
```

![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq8.png)

#### Example of Post-Order Traversal

▪ Example 7.3

For the given tree (Figure [7.10](#623387_1_En_7_Chapter.xhtml#Fig10)), in Post-Order Traversal, we first visit the left and right subtrees and then the node itself. The Post-Order Traversal would be

```
D, E, B, F, C, A
```

![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq9.png)

#### Example of Level-Order Traversal

▪ Example 7.4

For the given tree (Figure [7.10](#623387_1_En_7_Chapter.xhtml#Fig10)), in Level-Order Traversal, we visit the nodes level by level from left to right. The Level-Order Traversal would be

```
A, B, C, D, E, F
```

![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq10.png)

### 7.1.10 Comparison of Tree Traversal Methods

Table [7.1](#623387_1_En_7_Chapter.xhtml#Tab1) compares the DFS and BFS traversal methods based on the order in which nodes are visited and their typical applications.

Table 7.1

Comparison of Depth-First and Breadth-First Tree Traversal Methods

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaae_HTML.png)

Each traversal strategy is tailored to specific applications, making the understanding of their order of visitation and use cases essential for effectively working with binary trees.

This section has provided an overview of binary trees, their properties, and traversal methods. The next section will delve into binary search trees, their properties, and the primary operations that can be performed on them, including insertion, searching, and deletion.

## 7.2 Binary Search Trees (BSTs)

In this section, we will explore the properties of BSTs, their basic operations (insertion, searching, and deletion), and the underlying tree structure that enables efficient data manipulation.

### 7.2.1 Introduction to Binary Search Trees

A **binary search tree** is a binary tree that maintains a specific order among its elements to facilitate efficient search, insertion, and deletion operations. Each node in a BST follows the rule that its left child’s value is less than its own value, and its right child’s value is greater than or equal to its own. This property makes BSTs efficient for various operations, ensuring that the tree remains ordered and allows for fast data retrieval and modification.

### 7.2.2 Properties of Binary Search Trees

BSTs possess the following properties:

*   **Ordering Property:** For any node `u` in a BST, all keys in the left subtree are less than or equal to the key of `u`, and all keys in the right subtree are greater than the key of `u`.

*   **Unique Path:** There is a unique path from the root to any other node.

*   **Efficient Search:** The ordering property allows for efficient searching, with average and worst-case time complexities of ![$$ O(\log n) $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq11.png) and *O*(*n*), respectively, depending on the tree’s balance.

### 7.2.3 Basic Operations in BST

BSTs are capable of efficient data manipulation through fundamental operations:

*   **Insertion:** Inserts new elements while maintaining the BST’s ordered property. The insertion finds the correct position for the new node to keep the tree sorted.

*   **Deletion:** Handles three scenarios: deleting a leaf node, a node with a single child, or a node with two children. Each case is managed to preserve the BST’s ordered structure.

*   **Searching:** Involves comparing the target value with the nodes, starting from the root and traversing the tree accordingly. This process repeats until the target is found or the search reaches a leaf node.

#### BST Insertion

Insertion in a BST follows an ordered approach to find the correct node position. The element is inserted as a leaf, with the traversal from the root directed left or right based on the new element’s value, until the appropriate insertion point is found.

▪ Example 7.5

Consider starting with an empty BST. We sequentially insert nodes with the values 15, 10, 20, 8, 12, 17, 25 in that order. Each insertion is made by comparing the value to be inserted with the existing nodes, starting from the root, and finding the appropriate position so that the left child is always less than the parent node, and the right child is greater than or equal to the parent node.

The resulting BST after these insertions is illustrated in Figure [7.11](#623387_1_En_7_Chapter.xhtml#Fig11). ![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq12.png)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig11_HTML.jpg)

Figure 7.11

A binary search tree after inserting elements 15, 10, 20, 8, 12, 17, and 25

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaan_HTML.png)

#### BST Searching

Searching for a value in a BST follows a specific path from the root, based on binary search principles.

▪ Example 7.6

Assume we need to find the value 12 in a BST. The search process is as follows:

1.  Starting at the root, compare 12 with 15\. Since 12 is smaller, move to the left child.

2.  Compare 12 with 10\. As 12 is larger, proceed to the right child.

3.  The search leads us to 12, successfully locating it in the tree.

This process is visually depicted in Figure [7.12](#623387_1_En_7_Chapter.xhtml#Fig12), showing each step in the search path. ![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq13.png)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig12_HTML.jpg)

Figure 7.12

A step-by-step illustration of searching for the value 12 in a BST

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaao_HTML.png)

#### BST Deletion

Deletion in a BST depends on the structure of the node to be deleted, which can be a leaf node, a node with one child, or a node with two children. The deletion process in a BST involves three primary cases:

1.  **Leaf Node:** Direct removal from the tree.

2.  **One Child:** The node is replaced by its child.

3.  **Two Children:** The node’s value is replaced with its inorder successor or predecessor, and then the successor/predecessor is deleted, simplifying to one of the first two cases.

This method preserves the BST’s properties during deletion. Figure [7.13](#623387_1_En_7_Chapter.xhtml#Fig13) illustrates the three cases of deletion.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig13_HTML.jpg)

Figure 7.13

An illustration of the three cases of deletion in a BST: (case 1) deleting a leaf node, (case 2) deleting a node with one child, and (case 3) deleting a node with two children

▪ Example 7.7

In our example tree, to delete the node with the value 10, which has two children, we replace it with its inorder successor, which is 12\. The process involves two steps: first, replacing the value 10 with 12 in its position and then removing the node originally containing the value 12. This process ensures the BST properties are preserved after deletion.

The detailed steps of this deletion process are illustrated in Figure [7.14](#623387_1_En_7_Chapter.xhtml#Fig14). ![$$\blacksquare $$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq14.png)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaap_HTML.png)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig14_HTML.jpg)

Figure 7.14

Step-by-step illustration of deleting the value 10 in a BST, highlighting the replacement with the inorder successor (value 12)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaq_HTML.png)

#### Finding Min and Max Nodes

When working with BSTs, it is often necessary to find the minimum or maximum value within a subtree. These helper functions are particularly useful during the deletion process.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaar_HTML.png)

These functions are integral to maintaining the structure and properties of the BST during complex operations like deletion.

### 7.2.4 Performance Analysis

The performance of basic operations in a BST (insertion, searching, and deletion) depends on the height of the tree (*h*). The time complexity of insertion, searching, and deletion operations is *O*(*h*). In the best case, where the tree is balanced, this complexity is ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq15.png), where *n* is the number of nodes in the tree. In the worst-case scenario, where the tree degenerates into a linked list, the complexity becomes *O*(*n*).

### 7.2.5 Class Implementation of BST

A typical implementation of a BST in C++, along with functions for insertion, deletion, searching, and traversal:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaas_HTML.png)

### 7.2.6 Summary

The efficiency of a BST, akin to a binary search in an array, relies on the tree’s balance. A well-balanced BST minimizes depth, optimizing search operations. If the tree becomes unbalanced, performance can degrade to *O*(*n*) in the worst case. Self-balancing trees address this issue by maintaining balance automatically.

This section has covered the fundamental aspects of binary search trees, including their properties, basic operations, and structural efficiency. The next section will explore self-balancing binary search trees, which ensure that the tree remains balanced for optimal performance.

## 7.3 Balanced Binary Trees

Binary search trees (BSTs) are highly efficient for search operations due to their ordered structure. However, their performance can degrade significantly when the tree becomes unbalanced. In an unbalanced BST, where the height difference between the left and right subtrees is significant, the tree’s height can become linear with respect to the number of nodes. This leads to inefficiencies, as the time complexity for search, insertion, and deletion operations can degrade to *O*(*n*) instead of ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq16.png).

To address this issue, balanced binary trees are employed. These trees use various balancing techniques to ensure that the tree maintains a low height, regardless of the order of insertions and deletions. By keeping the tree balanced, we can guarantee consistent efficient operations with time complexities close to ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq17.png).

Balancing techniques are crucial for maintaining the operational efficiency of BSTs. They ensure that the tree does not degenerate into a linear structure, thus preserving the advantages of the binary search algorithm.

### 7.3.1 Unbalanced Binary Search Trees

Unbalanced binary search trees can take various shapes, leading to inefficient operations. Below are common shapes of unbalanced BSTs.

#### Skewed Trees

A skewed tree is a degenerate form of a binary tree where each node has only one child. This can happen when elements are inserted in a strictly increasing or decreasing order.

In a right-skewed BST, all nodes have only a right child, forming a structure similar to a linked list, as shown in Figure [7.15](#623387_1_En_7_Chapter.xhtml#Fig15). Conversely, a left-skewed BST, where each node has only a left child, forms when elements are inserted in decreasing order (Figure [7.16](#623387_1_En_7_Chapter.xhtml#Fig16)).

#### Sparse Trees

A sparse tree has nodes that are not uniformly distributed, leading to significant height differences between subtrees. This irregular shape can result from random insertions and deletions over time without rebalancing.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig15_HTML.jpg)

Figure 7.15

A right-skewed BST (inserting elements in increasing order)

Figures [7.15](#623387_1_En_7_Chapter.xhtml#Fig15), [7.16](#623387_1_En_7_Chapter.xhtml#Fig16), and [7.17](#623387_1_En_7_Chapter.xhtml#Fig17) illustrate examples of unbalanced BSTs, highlighting how their structures can degrade operational efficiency. These unbalanced shapes emphasize the need for balancing techniques to maintain a low height and ensure efficient operations.

### 7.3.2 Self-Balancing Binary Search Trees

Self-balancing binary search trees are a category of BSTs designed to maintain a balanced structure, ensuring optimal time complexity for search, insertion, and deletion operations. By automatically balancing the tree after modifications, these trees prevent performance degradation that can occur with unbalanced BSTs.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig17_HTML.jpg)

Figure 7.17

A sparse BST with irregular node distribution

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig16_HTML.jpg)

Figure 7.16

A left-skewed BST (inserting elements in decreasing order)

In the next section, we will explore a type of balanced binary trees, such as AVL trees, which implement specific rules and rotations to maintain balance after every insertion and deletion.

## 7.4 AVL Trees

In this section, you will learn how to create an AVL tree class, understand the basic operations necessary for maintaining the AVL properties, and see how insertion and deletion operations are performed to keep the tree balanced.

### 7.4.1 Introduction to AVL Trees

AVL trees, named after their inventors **A**delson-**V**elsky and **L**andis, are a type of self-balancing binary search tree. In AVL trees, the heights of the two child subtrees of any node differ by no more than one. *Rebalancing* is performed whenever this property is violated during insertions or deletions, ensuring that the tree remains balanced and operations remain efficient.

### 7.4.2 AVL Property

The AVL property is defined by the **balance factor** of a node, which is the difference in height between its right and left subtrees. The permissible balance factors for a node in an AVL tree are –1, 0, or 1, ensuring a balanced height across all nodes.

The defining characteristic of AVL trees is

For any node *N* in an AVL tree, the absolute difference in heights between its left and right subtrees is at most one: |*N*.*Left*.*Height* − *N*.*Right*.*Height*|≤ 1.

This property guarantees the tree’s balanced nature, allowing operations to run in logarithmic time.

**Proof of AVL Balance Property**

The AVL balance property ensures that the tree’s height is logarithmic relative to its number of nodes. This can be demonstrated as follows: This height-node relationship is fundamental to AVL trees’ efficiency. Since the height of an AVL tree with *n* nodes is ![$$O(\log (n))$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq19.png), all basic operations, such as insertion, deletion, and searching, can be performed in ![$$O(\log (n))$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq20.png) time.

*   A node at height *h* in an AVL tree has a subtree of size at least 2^(*h*∕2). Therefore, a tree of height *h* has a minimum number of nodes that grows exponentially with *h*.

*   Inversely, if a tree contains *n* nodes, its height *h* is bounded by *h* ≤ 2log[2](*n*), which is ![$$O(\log (n))$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq18.png).

This height-node relationship is fundamental to AVL trees’ efficiency. Since the height of an AVL tree with

### 7.4.3 Balanced and Unbalanced AVL Trees

The following figures illustrate examples of balanced and unbalanced AVL trees, showing the height of the children at each node:

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig18_HTML.jpg)

Figure 7.18

A balanced AVL tree. The height of the subtrees of each node differs by no more than one

*   Figure [7.18](#623387_1_En_7_Chapter.xhtml#Fig18) represents a balanced AVL tree, where the height of the subtrees of each node differs by no more than one.

*   Figure [7.19](#623387_1_En_7_Chapter.xhtml#Fig19) illustrates a left-unbalanced AVL tree, where the height difference between the left and right subtrees of node 30 is more than one.

*   Figure [7.20](#623387_1_En_7_Chapter.xhtml#Fig20) shows a right-unbalanced AVL tree, where the height difference between the right and left subtrees of node 30 is more than one.

### 7.4.4 Rotations in AVL Trees

To maintain balance, AVL trees perform rotations when the balance factor of a node becomes –2 or 2\. There are **four** types of rotations used to rebalance the tree:

*   **Left Rotation (LR):** Applied when the right subtree is taller than the left subtree

*   **Right Rotation (RR):** Applied when the left subtree is taller than the right subtree

*   **Left-Right Rotation (LRR):** A combination of left and right rotations used when the left subtree’s right child is taller

*   **Right-Left Rotation (RLR):** A combination of right and left rotations used when the right subtree’s left child is taller

#### Left Rotation

A left rotation (LR) is applied when the right subtree is taller than the left subtree. This operation moves the root of the right subtree to the root position, and the original root becomes the left child of the new root (Figure [7.21](#623387_1_En_7_Chapter.xhtml#Fig21)). The steps for a left rotation are as follows:

1.  The right child of *x*, denoted as *y*, becomes the new root.

2.  The left child of *y*, denoted as *z*, becomes the right child of *x*.

3.  *x* becomes the left child of *y*.

4.  Update the right child of *x* to be *z*.

5.  Update the heights of *x* and *y*.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig20_HTML.jpg)

Figure 7.20

A right-unbalanced AVL tree. The height difference between the right and left subtrees of node 30 is more than one

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig19_HTML.jpg)

Figure 7.19

A left-unbalanced AVL tree. The height difference between the left and right subtrees of node 30 is more than one

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaat_HTML.png)

#### Right Rotation

A right rotation (RR) is applied when the left subtree is taller than the right subtree. This operation moves the root of the left subtree to the root position, and the original root becomes the right child of the new root (Figure [7.22](#623387_1_En_7_Chapter.xhtml#Fig22)). The steps for a right rotation are as follows:

1.  The left child of *y*, denoted as *x*, becomes the new root.

2.  The right child of *x*, denoted as *z*, becomes the left child of *y*.

3.  *y* becomes the right child of *x*.

4.  Update the left child of *y* to be *z*.

5.  Update the heights of *y* and *x*.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaau_HTML.png)

#### Left-Right Rotation

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig22_HTML.jpg)

Figure 7.22

Right rotation: applied when the left subtree is taller than the right subtree

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig21_HTML.jpg)

Figure 7.21

Left rotation: applied when the right subtree is taller than the left subtree

A left-right rotation (LRR) is a combination of left and right rotations used when the left subtree’s right child is taller. This operation first performs a left rotation on the left child, then a right rotation on the root (Figure [7.23](#623387_1_En_7_Chapter.xhtml#Fig23)). The

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig23_HTML.jpg)

Figure 7.23

Left-right rotation: a combination of left and right rotations used when the left subtree’s right child is taller

steps for a left-right rotation are as follows:

1.  Perform a left rotation (LR) on the left child of the root.

2.  Perform a right rotation (RR) on the root.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaav_HTML.png)

#### Right-Left Rotation

A right-left rotation (RLR) is a combination of right and left rotations used when the right subtree’s left child is taller. This operation first performs a right rotation on the right child, then a left rotation on the root (Figure [7.24](#623387_1_En_7_Chapter.xhtml#Fig24)). The steps for a right-left rotation are as follows:

1.  Perform a right rotation on the right child of the root.

2.  Perform a left rotation on the root.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig24_HTML.jpg)

Figure 7.24

Right-left rotation: a combination of right and left rotations used when the right subtree’s left child is taller

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaw_HTML.png)

### 7.4.5 Implementation of AVL Tree

Let’s begin by defining our `AVLTree` class. This class will inherit from the `BinarySearchTree` class, which already provides basic BST functionalities such as insertion, deletion, and searching. The AVL tree implementation enhances these operations by ensuring the tree remains balanced after every insertion or deletion.

**AVL Tree Class Definition**

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaax_HTML.png)

#### Basic Operations

The following basic operations are essential for maintaining the AVL tree properties: determining the balance factor of a node, updating the height of a node, and balancing the tree after insertions or deletions.

**Determining Balance Factor**

The balance factor of a node is the difference in heights between the left and right subtrees. It helps in determining whether the node is balanced.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaay_HTML.png)

**Updating Height**

The height of a node is updated based on the heights of its left and right children. This is essential after insertion and deletion operations.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaz_HTML.png)

#### Balancing the AVL Tree

Balancing the AVL tree involves performing rotations to maintain the AVL property, which ensures that the tree remains balanced after insertions or deletions. The `balanceTree` function is responsible for this process.

**Steps for Balancing**

1.  Get the balance factor of the node.

2.  If the balance factor indicates the tree is unbalanced, perform the necessary rotation:
    *   Right rotation if the left subtree is taller and unbalanced.

    *   Left rotation if the right subtree is taller and unbalanced.

    *   Left-right rotation if the left subtree’s right child is taller.

    *   Right-left rotation if the right subtree’s left child is taller.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaaa_HTML.png)

#### Insertion in AVL Trees

Insertion in an AVL tree follows the same steps as in a binary search tree (BST), with the additional step of updating the balance factors and performing rotations to maintain balance.

**Steps for Insertion**

1.  Perform standard BST insertion.

2.  Update the height of the ancestor node.

3.  Get the balance factor of the ancestor node to check if it became unbalanced.

4.  If unbalanced, perform the appropriate rotation.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaab_HTML.png)

#### Deletion in AVL Trees

Deletion in an AVL tree also follows the same path as in a BST, with balance factor updates and rotations to maintain the AVL property.

**Steps for Deletion**

1.  Perform standard BST deletion.

2.  Update the height of the ancestor node.

3.  Get the balance factor of the ancestor node to check if it became unbalanced.

4.  If unbalanced, perform the appropriate rotation.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaac_HTML.png)

![](images/623387_1_En_7_Chapter/623387_1_En_7_Figaaad_HTML.png)

### 7.4.6 Performance Analysis

The performance of basic operations in an AVL tree (insertion, deletion, and searching) depends on the height of the tree (*h*). Since AVL trees are balanced, the height is ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq21.png), where *n* is the number of nodes in the tree. Therefore, the time complexity for insertion, searching, and deletion operations is ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq22.png).

## 7.5 Summary

In this chapter, we delved into the world of binary trees, specifically focusing on binary search trees (BSTs) and AVL trees. We started with an introduction to binary trees, discussing their structure, properties, and various types. Then, we moved on to the basic operations in BSTs, including insertion, deletion, and searching, emphasizing how these operations ensure that the BST remains ordered and efficient for data manipulation.

We then examined AVL trees, a type of self-balancing binary search tree. AVL trees automatically maintain their balance through rotations, ensuring that the height difference between the left and right subtrees of any node is no more than one. This balancing act guarantees that all basic operations – such as insertion, deletion, and searching – are performed in logarithmic time, enhancing the tree’s overall efficiency.

A key part of this chapter was the comparison between balanced and unbalanced trees. We discussed how unbalanced BSTs can degrade to a linear structure, similar to linked lists, resulting in inefficient operations with time complexities of *O*(*n*) for insertion, deletion, and searching. Conversely, AVL trees maintain their balance, ensuring that the tree’s height remains logarithmic in relation to the number of nodes, which results in ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq23.png) time complexity for all basic operations, thereby significantly improving performance.

Lastly, we implemented the AVL tree class, demonstrating its inheritance structure. The AVL tree class inherits from the `BinarySearchTree` class, which in turn inherits from the `BinaryTree` class. The `BinaryTree` class itself inherits from the `ITree` interface and includes a root node of type `BTreeNode<T>`. This structure enables the AVL tree to efficiently manage tree operations while maintaining balance, providing a robust solution for dynamic data storage and retrieval.

![](images/623387_1_En_7_Chapter/623387_1_En_7_Fig25_HTML.jpg)

Figure 7.25

Class diagram for AVL tree implementations. This diagram illustrates the inheritance relationships between `AVLTree`, `BinarySearchTree`, `BinaryTree`, and `ITree` classes

The class diagram in Figure [7.25](#623387_1_En_7_Chapter.xhtml#Fig25) provides an overview of the AVL tree implementation discussed in this chapter, highlighting the relationships and interactions between the various components. This diagram underscores the hierarchical structure that allows AVL trees to maintain balance and ensure efficient performance.

**Problems**

**Discussion**

1.  What is a binary search tree (BST)? Describe the fundamental structure and properties of a BST.

2.  How do In-Order, Pre-order, Post-Order, and Level-Order traversals differ in a binary search tree? Compare these traversal methods in terms of their order of visiting nodes and their typical applications in BSTs.

3.  How does the insertion operation work in a BST? Explain the steps involved in inserting a new element into a BST.

4.  What are the challenges associated with an unbalanced BST? Discuss how an unbalanced BST can affect the performance of search operations.

5.  How do AVL trees ensure balance? Describe the mechanism AVL trees use to maintain balance after insertions and deletions.

6.  What is the balance factor in an AVL tree, and what are its permissible values? Explain the concept of balance factor and its importance in AVL trees.

7.  Describe the process of searching for a value in a BST.

8.  What are the different scenarios for the deletion operation in a BST? Explain how deletion is handled in the cases of a leaf node, a node with one child, and a node with two children.

9.  How does the balance property of AVL trees contribute to their efficiency?

10.  In the context of BSTs, compare and contrast insertion, deletion, and searching in terms of their complexity. Discuss how these operations differ in terms of their execution and complexity.

11.  Why are balancing techniques important in BSTs, particularly in AVL trees? Explain the role of balancing techniques in maintaining the efficiency of BST operations.

12.  **Insertion and Deletion in BSTs:** Given the following sequence of numbers: 15, 10, 20, 8, 12, 17, 25, insert them into an initially empty BST. Then, delete the node with value 10 and provide the resulting tree.

13.  **Balancing an AVL Tree:** Insert the following sequence of numbers into an initially empty AVL tree: 30, 20, 40, 10, 25, 35, 50, 5\. Show the tree after each insertion and the necessary rotations to maintain balance.

**Multiple Choice Questions**

1.  What property must be satisfied by all nodes in a binary search tree (BST)?
    1.  Each node must have exactly two children.

    2.  The left child’s value is always greater than its parent’s value.

    3.  The left child’s value is less than its parent’s, and the right child’s value is greater.

    4.  Each node must have at least one child.

2.  Which traversal method visits the left subtree, the node, and then the right subtree in that order?
    1.  Pre-order Traversal

    2.  Post-Order Traversal

    3.  In-Order Traversal

    4.  Level-Order Traversal

3.  What is the height of a node in a binary tree?
    1.  The number of edges from the root to the node

    2.  The number of edges on the longest path from the node to a leaf

    3.  The total number of descendants of the node

    4.  The number of edges from the node to the deepest leaf

4.  In AVL trees, what is the maximum allowable difference in heights of the left and right subtrees of any node?
    1.  0

    2.  1

    3.  2

    4.  There is no specific limit.

5.  Which type of traversal in a binary tree visits all the nodes at a given depth level before moving to the next level?
    1.  In-Order Traversal

    2.  Pre-order Traversal

    3.  Post-Order Traversal

    4.  Level-Order Traversal

6.  What does the size of a binary tree represent?
    1.  The height of the tree

    2.  The depth of the deepest node

    3.  The number of nodes in the tree

    4.  The number of leaf nodes

7.  When deleting a node with two children in a BST, what node is typically used to replace the deleted node?
    1.  The leftmost child of the left subtree

    2.  The rightmost child of the right subtree

    3.  The inorder successor or predecessor

    4.  Any leaf node

8.  What is a primary advantage of keeping a binary tree balanced?
    1.  Increases the number of leaf nodes

    2.  Enhances the visual appeal of the tree

    3.  Ensures all operations are performed in linear time

    4.  Optimizes search, insertion, and deletion operations to logarithmic time

9.  In a balanced binary tree, what is the relationship between the number of nodes (n) and the height (h) of the tree?
    1.  *h* = *n*

    2.  *h* =log[2](*n*)

    3.  *h* = *n*²

    4.  *h* = 2^(*n*)

10.  Which of the following best describes the Pre-order Traversal in a binary tree?
    1.  Visits the node, then the left subtree, and finally the right subtree

    2.  Visits the left subtree, then the node, and finally the right subtree

    3.  Visits the left subtree, then the right subtree, and finally the node

    4.  Visits nodes level by level, from left to right

11.  What is the balance factor of a node in an AVL tree?
    1.  The difference between the heights of its left and right subtrees

    2.  The number of nodes in its left and right subtrees

    3.  The depth of the node in the tree

    4.  The height of the node in the tree

12.  What happens if the balance factor of a node in an AVL tree is outside the range [–1, 1]?
    1.  The tree remains unchanged.

    2.  The node is removed from the tree.

    3.  The tree is rebalanced using rotations.

    4.  The tree is converted into a linked list.

13.  Which of the following is a self-balancing binary search tree?
    1.  Binary tree

    2.  Binary search tree

    3.  AVL tree

    4.  Linked list

14.  What type of rotation is performed when the right subtree is taller than the left subtree and a new node is inserted into the right subtree of the right child?
    1.  Left rotation

    2.  Right rotation

    3.  Left-right rotation

    4.  Right-left rotation

15.  What is the time complexity of insertion in an AVL tree?
    1.  *O*(1)

    2.  *O*(*n*)

    3.  ![$$O(\log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq24.png)

    4.  ![$$O(n \log n)$$](images/623387_1_En_7_Chapter/623387_1_En_7_Chapter_TeX_IEq25.png)

16.  Which of the following operations is not directly affected by the balance factor of a node in an AVL tree?
    1.  Insertion

    2.  Deletion

    3.  Searching

    4.  Rotations

**Programming Problems**

1.  **Find Kth Smallest Element:** Implement a function to find the *k*^(*t*)*h* smallest element in a BST, and analyze its complexity. Consider both recursive and iterative approaches.

2.  **Range Sum Query:** Implement a function to calculate the sum of all nodes’ values within a given range [*L*, *R*] in a BST, and analyze its complexity. Discuss the efficiency of your approach.

3.  **Validate BST:** Implement a function to check if a given binary tree is a valid BST, and analyze its complexity. Explain the approach used for validation.

4.  **Find Closest Element:** Implement a function to find the value in a BST that is closest to a given target, and analyze its complexity. Discuss how your implementation handles ties.

5.  **Inorder Predecessor and Successor:** Implement functions to find the inorder predecessor and successor of a given node in a BST. Provide the theoretical time complexity of each function.

6.  **Merge Two BSTs:** Implement a function to merge two BSTs into a single balanced BST. Analyze the complexity of your merging algorithm.

7.  **Count Nodes in Range:** Implement a function to count the number of nodes within a given range [*L*, *R*] in a BST. Analyze the time complexity of your solution.

8.  **Convert BST to Greater Sum Tree:** Implement a function to convert a BST into a Greater Sum Tree, where each node contains the sum of all nodes greater than itself. Analyze the complexity of your algorithm.

9.  **Find Lowest Common Ancestor:** Implement a function to find the lowest common ancestor (LCA) of two nodes in a BST. Provide an analysis of the time complexity.

10.  **Check AVL Property:** Implement a function to check if a given BST is also an AVL tree (i.e., it is balanced). Analyze the complexity of your function.

11.  **Balance Factor Calculation:** Implement a function to calculate and print the balance factor of each node in an AVL tree. Discuss the time complexity of your implementation.

12.  **Depth of Deepest Odd Level Leaf:** Implement a function to find the depth of the deepest odd level leaf node in a BST. Analyze the complexity of your solution.

13.  **Convert Sorted Array to BST:** Implement a function to convert a sorted array into a height-balanced BST. Analyze the time complexity of the conversion process.

14.  **Maximum Path Sum:** Implement a function to find the maximum path sum in a BST. The path can start and end at any node. Provide a complexity analysis of your solution.

15.  **Find Nodes at K Distance:** Implement a function to find all nodes at distance *K* from a given target node in a BST. Analyze the time complexity of your algorithm.

# 8. Graphs

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figa_HTML.png)

**Objectives**

In this chapter, we will explore the versatile and powerful world of graph data structures. Graphs are essential for modeling relationships and connections in various domains. By the end of this chapter, you will have a comprehensive understanding of graph structures and their practical applications. Here’s what you can look forward to:

1.  **Fundamentals of Graphs:** We will start with the basic concepts and terminology associated with graphs. You will understand the significance of vertices, edges, and the different types of graphs, such as directed, undirected, weighted, and unweighted.

2.  **Graph Representations:** Learn about various ways to represent graphs, including adjacency matrices and adjacency lists. You will discover how to implement essential operations on graphs, such as adding and removing vertices and edges efficiently, and understand their impact on the graph structure.

3.  **Graph Traversal Techniques:** We will delve into Depth-First Search (DFS) and Breadth-First Search (BFS), two fundamental algorithms for exploring graphs. You will learn how these algorithms work, their applications, and how to implement them.

4.  **Advanced Graph Operations:** Explore more complex graph operations, including checking connectivity and performing path existence queries. These operations are crucial for many real-world applications and algorithms.

5.  **Performance Analysis:** Finally, you will analyze the performance of different graph representations and operations. We will discuss the time and space complexity of various algorithms and provide guidelines for optimizing graph-related tasks.

## 8.1 Introduction to Graphs

In this section, we introduce graphs, a fundamental data structure used to model pairwise relations between objects. A graph *G* is defined as a set of vertices *V*  and a set of edges *E*, where each edge connects two vertices.

### 8.1.1 What Is a Graph?

A graph *G* can be represented as *G* = (*V*, *E*), where

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig1_HTML.jpg)

Figure 8.1

Graph with three vertices, *v*[1], *v*[2], *v*[3], and three types of edges: *e*[1] is directed, *e*[2] is undirected, and *e*[3] is bidirectional weighted

*   *V*  is a finite set of vertices.

*   *E* is a finite set of edges.

As shown in Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), a graph consists of vertices and edges, which can have various properties such as direction and weight. These properties, including the distinctions between directed, undirected, and bidirectional edges, will be discussed in detail in the following subsection.

### 8.1.2 Graph Terminology

Graph terminology includes the following key terms and properties:

#### Terms

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq1_HTML.gif)**:** The fundamental units represented as points or circles in a graph. A vertex can represent a physical object, concept, or abstract entity. In Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), *v*[1], *v*[2], and *v*[3] are vertices.

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq2_HTML.gif)**:** The connections between vertices, represented as lines connecting pairs of vertices. Edges can be directed, undirected, or bidirectional. In Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), *e*[1] is a directed edge from *v*[1] to *v*[2], *e*[2] is an undirected edge between *v*[1] and *v*[3], and *e*[3] is a bidirectional weighted edge between *v*[2] and *v*[3].

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq3_HTML.gif)**:** A value assigned to an edge, representing the cost or distance between vertices. In Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), the edge *e*[3] has an associated weight.

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq4_HTML.gif)**:** The number of edges incident to a vertex. In Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), the degree of *v*[1] is 2 (edges *e*[1] and *e*[2]).

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq5_HTML.gif)**:** A sequence of edges that connect a sequence of vertices. For example, in Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1), ![$$v_1 \rightarrow v_2 \rightarrow v_3$$](images/623387_1_En_8_Chapter/623387_1_En_8_Chapter_TeX_IEq6.png) forms a path.

*   ![](images/623387_1_En_8_Chapter/623387_1_En_8_IEq7_HTML.gif)**:** A path that starts and ends at the same vertex with no other repetitions of vertices and edges. An example cycle in Figure [8.1](#623387_1_En_8_Chapter.xhtml#Fig1) is ![$$v_1 \rightarrow v_2 \rightarrow v_3 \rightarrow v_1$$](images/623387_1_En_8_Chapter/623387_1_En_8_Chapter_TeX_IEq8.png) if such edges exist.

#### Properties

*   **Connectedness:** A graph is connected if there is a path between any pair of vertices (see Figure [8.2](#623387_1_En_8_Chapter.xhtml#Fig2)(1)).

*   **Planarity:** A graph is planar if it can be drawn on a plane without any edges crossing (see Figure [8.2](#623387_1_En_8_Chapter.xhtml#Fig2)(2)).

*   **Bipartiteness:** A graph is bipartite if its vertices can be divided into two disjoint sets such that no two vertices within the same set are adjacent (see Figure [8.2](#623387_1_En_8_Chapter.xhtml#Fig2)(3)).

### 8.1.3 Types of Graphs

Using graphs, you can model a variety of relationships. Graphs can be classified into several types based on their properties:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig2_HTML.jpg)

Figure 8.2

Graph properties: (1) Example of a connected graph. This graph shows four vertices *A*, *B*, *C*, and *D* with paths between each pair of vertices. (2) Example of a planar graph. This graph demonstrates six vertices *A*, *B*, *C*, *D*, *E*, and *F* with edges that do not cross each other. (3) Example of a bipartite graph. This graph displays six vertices divided into two sets: *A*, *B*, *C* on the left and *D*, *E*, *F* on the right. Edges only connect vertices from one set to the other

*   **Directed Graphs:** These graphs model one-way relationships where edges have a direction, indicating the relationship flows from one vertex to another.

*   **Undirected Graphs:** Represent two-way relationships where edges have no direction, signifying mutual connections.

*   **Weighted Graphs:** By assigning weights to edges, these graphs model the cost or distance between vertices.

*   **Unweighted Graphs:** These simpler models represent uniform cost or distance between vertices, with all edges treated equally.

*   **Simple Graphs:** Simple graphs avoid loops and multiple edges between the same pair of vertices, creating straightforward structures.

*   **Multigraphs:** Multigraphs allow multiple edges between the same vertices, representing complex or redundant connections.

#### Graph Density

Graphs can also be classified based on their density, which is the ratio of the number of edges to the number of possible edges:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig3_HTML.jpg)

Figure 8.3

Graph density. (1) Sparse graph: Most vertices are connected to only a few other vertices. (2) Dense graph: Most vertices are connected to many other vertices. (3) Complete graph: Every pair of distinct vertices is connected by a unique edge

*   **Sparse Graph:** A graph with relatively few edges compared to the number of possible edges, meaning most vertices are connected to only a few other vertices (see Figure [8.3](#623387_1_En_8_Chapter.xhtml#Fig3)(1)).

*   **Dense Graph:** A graph with a number of edges close to the maximum possible, which is *V* (*V* − 1)∕2 for an undirected graph or *V* (*V* − 1) for a directed graph, implying most vertices are connected to many other vertices (see Figure [8.3](#623387_1_En_8_Chapter.xhtml#Fig3)(2)).

*   **Complete Graph:** A special case of a dense graph where every pair of distinct vertices is connected by a unique edge, representing the maximum edge density *V* (*V* − 1)∕2 for an undirected graph (see Figure [8.3](#623387_1_En_8_Chapter.xhtml#Fig3)(3)).

Understanding graph density helps in selecting the most appropriate data structure for representing a graph, optimizing performance for various graph operations.

### 8.1.4 Examples and Applications

Using graphs, you can solve various real-world problems:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig4_HTML.jpg)

Figure 8.4

Example of a graph showing source, destination, and cost on every edge

*   **Computer Networks:** Represent computers as nodes and network connections as edges to model network topologies.

*   **Social Networks:** By representing individuals as nodes and their relationships as edges, you can analyze social structures.

*   **Road Maps:** Model intersections as nodes and roads as edges to find the shortest paths or optimize routes.

As shown in Figure [8.4](#623387_1_En_8_Chapter.xhtml#Fig4), graphs can represent various types of information such as source, destination, and cost.

### 8.1.5 Difference Between Graph and Tree

Graphs and trees are both important data structures but have key differences that make them suitable for different applications. Table [8.1](#623387_1_En_8_Chapter.xhtml#Tab1) provides a comparison of their main differences.

In the next section, you will explore various ways to represent graphs, perform operations on them, and understand their applications in different domains.

## 8.2 Graph Representations

Graphs can be represented in several ways, each with its own advantages and disadvantages. The choice of representation affects the efficiency of graph operations such as traversal, insertion, and deletion. By understanding different representations, you can choose the most appropriate one for your specific use case.

In general, a graph can be stored as a 2D matrix. In the case of an unweighted graph, a 1 or 0 is used to represent the presence or absence of a connection between vertices. In the case of a weighted graph, a value *w* is used to represent the connection with weight.

Figure [8.5](#623387_1_En_8_Chapter.xhtml#Fig5) shows a simple graph with its equivalent matrix representation.

Table 8.1

Key Differences Between Graph and Tree

| **Feature** | **Graph** | **Tree** |
| --- | --- | --- |
| **Definition** | A collection of vertices and edges | A hierarchical structure with nodes |
| **Structure** | Can have cycles | Acyclic (no cycles) |
| **Connectedness** | Not necessarily connected | Always connected |
| **Edges** | Can have multiple edges between nodes | Only one edge between nodes |
| **Root Node** | No root node | Has a root node |
| **Relationship** | General | Hierarchical |
| **Examples** | Computer networks, social networks | File system hierarchy, organizational chart |

### 8.2.1 Basic Graph Operations

Below are the basic operations on graphs:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig5_HTML.jpg)

Figure 8.5

A simple graph with its equivalent matrix representation. The graph consists of vertices connected by edges with weights. The adjacency matrix on the right illustrates the connections between vertices, where non-zero values represent the weights of the edges

*   **Addition of Nodes:** Adding a new vertex *v* to the graph involves updating the graph structure to include the new vertex.

*   **Removal of Nodes:** Removing a vertex *v* involves deleting the vertex and all edges connected to it.

*   **Addition of Edges:** Adding a new edge *e* = (*u*, *v*) between two vertices involves updating the adjacency structure to reflect the new edge.

*   **Removal of Edges:** Removing an existing edge *e* = (*u*, *v*) involves updating the adjacency structure to remove the specified edge.

*   **Searching:** Finding whether a particular vertex *v* ∈ *V*  or edge *e* = (*u*, *v*) ∈ *E* exists in the graph.

*   **Traversal:** Visiting all the vertices and edges in the graph, typically using Depth-First Search (DFS) or Breadth-First Search (BFS).

*   **Pathfinding:** Determining a path *P* = {*v*[1], *v*[2], …, *v*[*k*]} between two vertices *v*[1] and *v*[*k*].

*   **Connectivity Checking:** Verifying if the graph is connected, i.e., if there is a path between any pair of vertices *u*, *v* ∈ *V* .

### 8.2.2 Abstract Interface for Graph Class

To ensure that different graph representations follow a consistent structure, we define an abstract interface called `IGraph`. This interface specifies the operations that any graph class should implement, providing a uniform way to interact with different graph representations.

In this interface, we use template parameters `L1` and `L2` to allow for flexible customization of the internal list structures. `L1` represents the outer list structure, and `L2` represents the inner list structure. By using these template parameters, different graph implementations can customize `L1` and `L2` as needed. For example, using `Array` with `L2` will represent an adjacency matrix, while using `Linked List` will represent an adjacency list.

The combination of `L1` and `L2` (i.e., `L1` × `L2`) allows for flexible and efficient graph representations. The outer list `L1` represents all vertices (0 to *V* − 1), while the inner list `L2` represents the vertices connected to each vertex, as illustrated in Figure [8.6](#623387_1_En_8_Chapter.xhtml#Fig6).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig6_HTML.jpg)

Figure 8.6

Illustration of `L1` and `L2` in a graph representation. The outer list (`L1`) represents all vertices, and the inner lists (`L2`) represent the vertices connected to each vertex. This structure allows for flexible customization of the internal list structures. For instance, `L2` can be an `Array` or `Linked List`, facilitating the representation of graphs as adjacency matrices or adjacency lists, respectively

Figure [8.7](#623387_1_En_8_Chapter.xhtml#Fig7) shows the UML class diagram that presents the structure of the `IGraph` interface.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaa_HTML.png)

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaab_HTML.png)

The `IGraph` interface defines the following virtual and pure functions:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig7_HTML.jpg)

Figure 8.7

UML class diagram of the `IGraph` interface

*   `addVertex()`: Adds a new vertex to the graph

*   `removeVertex(int i)`: Removes the vertex `i` and all its associated edges from the graph

*   `addEdge(int i, int j)`: Adds an edge between vertices `i` and `j`

*   `removeEdge(int i, int j)`: Removes the edge between vertices `i` and `j`

*   `hasEdge(int i, int j) const`: Checks if there is an edge between vertices `i` and `j`

*   `printGraph() const`: Prints the graph representation

*   `vertexCount() const`: Returns the number of vertices in the graph

*   `edgeCount() const`: Returns the number of edges in the graph

*   `outEdges(int i) const`: Returns a list of vertices that are directly reachable from vertex `i`

*   `inEdges(int i) const`: Returns a list of vertices from which vertex `i` is directly reachable

*   `getGraph() const`: Returns a constant reference to the underlying graph data structure

*   `getDegree(int v) const`: Returns the degree of the vertex `v`

*   `getOutDegree(int v) const`: Returns the out-degree of the vertex `v` (for directed graphs)

*   `getInDegree(int v) const`: Returns the in-degree of the vertex `v` (for directed graphs)

By using the `IGraph` interface with the `L1` and `L2` template parameters, you can implement various graph representations while ensuring they all adhere to the same set of operations.

**Vertex Count**

The `vertexCount` function returns the number of vertices in the graph. This operation is *O*(1) as it simply returns the value of *V* .

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaac_HTML.png)

#### Finding Degree of Vertices

The degree of a vertex is the number of edges connected to it. For directed graphs, this includes both in-degree and out-degree.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaad_HTML.png)

Next, you will explore specific implementations of this interface using different graph representations.

### 8.2.3 Adjacency Matrix

The adjacency matrix is a 2D array of size *V* × *V* , where *V*  is the number of vertices in the graph. Each cell in the matrix *A*[*i*][*j*] indicates whether there is an edge from vertex *i* to vertex *j*.

**Definition:** An adjacency matrix for a graph *G* with vertices *V*  and edges *E* is a *V* × *V*  matrix *A* where *A*[*i*][*j*] = 1 if there is an edge from vertex *i* to vertex *j*, and *A*[*i*][*j*] = 0 otherwise. For weighted graphs, *A*[*i*][*j*] can store the weight of the edge.

**Symmetric for Undirected Graphs:** For undirected graphs, the adjacency matrix is symmetric, i.e., *A*[*i*][*j*] = *A*[*j*][*i*].

The structure of an adjacency matrix using `Array` for both `L1` and `L2` is illustrated in Figure [8.8](#623387_1_En_8_Chapter.xhtml#Fig8).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig8_HTML.jpg)

Figure 8.8

Illustration of an adjacency matrix where both `L1` and `L2` are represented using `Array`

#### Implementing `IGraph` with Adjacency Matrix

The following code demonstrates how to implement the `IGraph` interface using an adjacency matrix representation by customizing the `L1` and `L2` templates:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaae_HTML.png)

In this implementation, we define a class `GraphAdjMatrix` where both `L1` and `L2` are arrays, making it an adjacency matrix to store graph edges.

The class diagram in Figure [8.9](#623387_1_En_8_Chapter.xhtml#Fig9) shows the relationships and functions where `GraphAdjMatrix` inherits from `IGraph`, with composition of `DynamicArray`.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig9_HTML.jpg)

Figure 8.9

Class diagram of `GraphAdjMatrix` inheriting from `IGraph` with `DynamicArray<int>`

**Addition of Vertices**

The `addVertex` function adds a new vertex to the graph. This process involves two key steps: resizing all existing edge lists to include the new vertex and adding the new vertex to the vertex list itself, as shown in Figure [8.10](#623387_1_En_8_Chapter.xhtml#Fig10). The time complexity for adding a vertex is *O*(*V* ) due to the need to resize each row in the adjacency matrix.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig10_HTML.jpg)

Figure 8.10

Adding a vertex. (1) Resizing the edge lists to accommodate the new vertex. (2) Adding the new vertex to the vertex list

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaf_HTML.png)

**Removal of Vertices**

The `removeVertex` function removes a vertex and all its associated edges from the graph. This process involves two main steps: removing the row corresponding to the vertex and removing the column corresponding to the vertex from all other edge lists, as shown in Figure [8.11](#623387_1_En_8_Chapter.xhtml#Fig11). The time complexity for removing a vertex is *O*(*V* ) because each column in the adjacency matrix must be updated.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig11_HTML.jpg)

Figure 8.11

Removing a vertex. (1) Removing the row corresponding to the vertex. (2) Removing the column corresponding to the vertex

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaag_HTML.png)

**Addition and Removal of Edges**

The `addEdge` function adds an edge from vertex *i* to vertex *j*, with an optional weight parameter *w*. For unweighted graphs, *w* defaults to 1\. The `removeEdge` function removes the edge by setting the corresponding matrix entry to zero. Both operations run in *O*(1) time. Figure [8.12](#623387_1_En_8_Chapter.xhtml#Fig12) illustrates the process of changing the edge status.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig12_HTML.jpg)

Figure 8.12

Changing the edge status: 0 represents no connection (removing an edge), and 1 or *w* represents a connection (adding an edge)

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaah_HTML.png)

**Edge Existence Check**

The `hasEdge` function checks if there is an edge from vertex *i* to vertex *j*. It returns true if the matrix entry is non-zero, indicating the presence of an edge. This operation runs in *O*(1) time.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaai_HTML.png)

**Graph Printing**

The `printGraph` function prints the adjacency matrix, providing a visual representation of the graph. Each row corresponds to a vertex, and each column within a row represents the edges from that vertex to other vertices. The time complexity of this function is *O*(*V*²).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaj_HTML.png)

**Edge Count**

The `edgeCount` function counts and returns the number of edges in the graph by iterating through the adjacency matrix and counting non-zero entries. The time complexity of this function is *O*(*V*²).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaak_HTML.png)

**Outgoing and Incoming Edges**

The `outEdges` function returns a list of vertices that are directly reachable from vertex *i* (i.e., outgoing edges). It iterates through the row corresponding to vertex *i* and collects all vertices *j* where the matrix entry *A*[*i*][*j*] is non-zero. The `inEdges` function returns a list of vertices from which vertex *i* is directly reachable (i.e., incoming edges). It iterates through the column corresponding to vertex *i* and collects all vertices *j* where the matrix entry *A*[*j*][*i*] is non-zero. The time complexity for both functions is *O*(*V* ).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaal_HTML.png)

**Finding Degrees of Vertices**

The `getOutDegree` function returns the out-degree of a vertex *v* by counting the number of non-zero entries in the row corresponding to *v*. The `getInDegree` function returns the in-degree of a vertex *v* by counting the number of non-zero entries in the column corresponding to *v*. The time complexity for both functions is *O*(*V* ).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaam_HTML.png)

#### Example

Figure [8.13](#623387_1_En_8_Chapter.xhtml#Fig13) illustrates an example of an adjacency matrix representation for a simple graph. Each cell in the matrix contains the weight of the edge between two vertices, with 0 representing no connection.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig13_HTML.jpg)

Figure 8.13

Example of an adjacency matrix. This figure shows a simple graph represented as an adjacency matrix, where each cell contains the weights of the edges

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaan_HTML.png)

**Output**

The following output displays the adjacency matrix of the graph, the total number of vertices and edges, and lists the outgoing edges from vertex 0 and the incoming edges to vertex 3:

```
Graph adjacency matrix:
0 4 0 5 0
0 0 0 0 0
2 1 6 0 0
0 0 3 0 0
0 0 0 0 0
Number of vertices: 5
Number of edges: 6
Outgoing edges from vertex 0: 1 3
Incoming edges to vertex 3: 0
```

### 8.2.4 Adjacency List

The adjacency list is an array of lists. The size of the array is equal to the number of vertices. Each element of the array is a list containing all adjacent vertices of the corresponding vertex, along with the weight of the edges.

**Definition:** An adjacency list for a graph *G* with vertices *V*  and edges *E* consists of an array of *V*  lists. Each list at index *i* contains pairs (*j*, *w*), where *j* is a vertex such that there is an edge from vertex *i* to vertex *j*, and *w* is the weight of the edge.

The structure of an adjacency list using `Array` for `L1` and `SinglyLL` for `L2` is illustrated in Figure [8.14](#623387_1_En_8_Chapter.xhtml#Fig14).

#### Implementing with Adjacency List

The following code demonstrates how to implement the `IGraph` interface using an adjacency list representation by customizing the `L1` and `L2` templates:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaao_HTML.png)

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig14_HTML.jpg)

Figure 8.14

Illustration of an adjacency list where `L1` is represented using `Array` and `L2` is represented using `Linked List`. Each element of the array (`L1`) contains a type of linked list (`L2`) of vertices adjacent to the corresponding vertex, along with the weights of the edges

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaap_HTML.png)

In this implementation, we define a class `GraphAdjList` that uses an adjacency list to store graph edges by customizing the `L1` and `L2` templates as `DynamicArray` and `DLList`, respectively. The `IGraph` interface methods are inherited and implemented in the parent class.

The class diagram in Figure [8.15](#623387_1_En_8_Chapter.xhtml#Fig15) illustrates the relationships and functions where `GraphAdjList` inherits from `IGraph`, with composition of `DynamicArray<int>` and `DLList<int>`.

**Addition of Vertices**

The `addVertex` function adds a new vertex to the graph by adding a new list to the adjacency list, as shown in Figure [8.16](#623387_1_En_8_Chapter.xhtml#Fig16). This operation is efficient, with a time complexity of *O*(1).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig15_HTML.jpg)

Figure 8.15

Class diagram of `GraphAdjList` inheriting from `IGraph` with `DynamicArray` and `DLList`

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaq_HTML.png)

**Removal of Vertices**

The `removeVertex` function removes a vertex and all its associated edges from the graph. This involves two main steps: removing the list for the vertex and searching through all other lists to remove references to the removed vertex, as shown in Figure [8.17](#623387_1_En_8_Chapter.xhtml#Fig17). The time complexity for removing a vertex is *O*(*V* + *E*) due to the need to update all lists.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig17_HTML.jpg)

Figure 8.17

Removing a vertex. (1) Removing the list for the vertex. (2) Searching through all other lists to remove references to the removed vertex

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig16_HTML.jpg)

Figure 8.16

Adding a vertex: adding a new list for the new vertex in the adjacency list

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaar_HTML.png)

**Edge Existence Check**

The `hasEdge` function checks if there is an edge from vertex *i* to vertex *j*. It iterates through the list at index *i* and returns true if vertex *j* is found. This operation runs in *O*(*E*) in the worst case.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaas_HTML.png)

**Addition and Removal of Edges**

The `addEdge` function in the `GraphAdjList` class adds an edge between two vertices *i* and *j*, with an optional weight parameter *w*. For an unweighted graph, *w* defaults to 1\. The `removeEdge` function removes the edge between the specified vertices.

The time complexity for adding an edge is *O*(1), as it involves appending a new element to the adjacency list. The time complexity for removing an edge is *O*(*E*∕*V* ) on average, as it may require searching through the adjacency list of vertex *i* to find and remove the edge to vertex *j*.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaat_HTML.png)

**Graph Printing**

The `print` function prints the adjacency list, providing a visual representation of the graph. Each index corresponds to a vertex, and the list at each index represents the edges from that vertex to other vertices. The time complexity of this function is *O*(*V* + *E*).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaau_HTML.png)

**Edge Count**

The `edgeCount` function counts and returns the number of edges in the graph by iterating through all the adjacency lists and counting their elements. The time complexity of this function is *O*(*V* + *E*).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaav_HTML.png)

**Outgoing and Incoming Edges**

The `outEdges` function returns a list of vertices that are directly reachable from vertex *i* (i.e., outgoing edges). It iterates through the list at index *i* and collects all vertices. The `inEdges` function returns a list of vertices from which vertex *i* is directly reachable (i.e., incoming edges). The time complexity for `outEdges` is *O*(*E*) and for `inEdges` is *O*(*V* +  *E*).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaw_HTML.png)

**Finding Degrees of Vertices**

The `getOutDegree` function simply returns the size of the adjacency list of vertex *v*. The `getInDegree` function iterates through all vertices and counts how many times the given vertex *v* appears in their adjacency lists. The time complexity for `getInDegree` is *O*(*V* + *E*), and for `getOutDegree`, it is *O*(1).

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaax_HTML.png)

#### Example

Here is an example of an adjacency list representation for a simple graph.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig18_HTML.jpg)

Figure 8.18

Example of an adjacency list. This figure shows a simple graph represented as an adjacency list, where each vertex points to a list of its adjacent vertices

Figure [8.18](#623387_1_En_8_Chapter.xhtml#Fig18) illustrates an adjacency list for a graph with vertices connected by edges. Each vertex has a list of adjacent vertices, showcasing the connections in the graph.

### 8.2.5 Other Representations

#### Edge List

The **edge list** is a straightforward representation of a graph that consists of a list of all edges. Each edge is represented as a pair of vertices (*i*, *j*), and for weighted graphs, each pair can also include the edge’s weight (*i*, *j*, *w*).

This representation is simple and efficient for graphs with a relatively small number of edges compared to vertices, making it particularly useful for sparse graphs.

#### Incidence Matrix

The **incidence matrix** is a 2D array of size *V* × *E*, where *V*  is the number of vertices and *E* is the number of edges. Each cell *A*[*i*][*j*] indicates whether vertex *i* is incident to edge *j*. Specifically, *A*[*i*][*j*] = 1 if vertex *i* is an endpoint of edge *j*, and 0 otherwise.

This representation is particularly useful in applications that require direct manipulation of edges based on their relationship to vertices, such as network flows and bipartite graph algorithms.

### 8.2.6 Conclusion

In this section, we covered various representations of graphs, specifically using the adjacency matrix and adjacency list. Each representation has its advantages and trade-offs, depending on the type of operations and the characteristics of the graph being modeled.

In the next section, we will delve deeper into specific operations and modifications for these graph representations, focusing on graph traversals and advanced operations such as checking connectivity and performing path existence queries.

## 8.3 Graph Traversals and Advanced Operations

In this section, we will explore the fundamental operations used to navigate through the vertices and edges of a graph. Two primary traversal techniques are Depth-First Traversal (DFS) and Breadth-First Traversal (BFS). Additionally, we will delve into advanced operations such as checking connectivity and performing path existence queries. Let’s start with the basics and build up to more complex functionalities.

### 8.3.1 Depth-First Traversal (DFS)

**Depth-First Traversal (DFS)** is a method of exploring a graph by starting at a source vertex and exploring as far as possible along each branch before backtracking.

#### Concept and Uses

DFS follows the Last In, First Out (LIFO) principle using a stack (either explicitly or via recursion). It is particularly useful in various scenarios, such as

*   Pathfinding and maze-solving algorithms

*   Topological sorting

*   Detecting cycles in graphs

*   Finding connected components in a graph

#### Implementing DFS in Graphs

Let’s see how DFS can be implemented using an adjacency list. We’ll use a utility function `DFSUtil` that performs the actual traversal. This function uses a stack to manage the vertices to be explored, ensuring a LIFO order of traversal. The `DFS` function initializes a visited array and calls `DFSUtil` for the specified start vertex. The `DFS()` function iterates through all vertices to handle disconnected components, calling `DFSUtil` for any unvisited vertex.

The **time complexity** of DFS is *O*(*V* + *E*). Each vertex *V*  is pushed and popped from the stack once, and each edge *E* is considered once.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaay_HTML.png)

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaz_HTML.png)

Figure [8.19](#623387_1_En_8_Chapter.xhtml#Fig19) shows an example of Depth-First Search starting at node 0\. Nodes are numbered with the order in which they are added to the stack, from 0 to 9\. The edges used to add the next nodes to the stack are colored in red.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig19_HTML.jpg)

Figure 8.19

Example of Depth-First Search starting at node 0\. Nodes are numbered with the order in which they are added to the stack, from 0 to 9\. Edges used to add the next nodes to the stack are colored in red

### 8.3.2 Breadth-First Traversal (BFS)

Breadth-First Traversal (BFS) explores a graph level by level. Imagine that you are spreading out from a central point, covering all neighboring areas before moving further out. This technique is ideal for finding the shortest path in unweighted graphs.

#### Concept and Uses

BFS follows the First In, First Out (FIFO) principle using a queue. It is used in various applications, including

*   Finding the shortest path in unweighted graphs

*   Level-Order Traversal in trees

*   Checking bipartiteness of a graph

#### Implementing BFS in Graphs

Now, let’s implement BFS using an adjacency list. This function uses a queue to manage the vertices to be explored, ensuring a FIFO order of traversal. The function initializes a visited array and starts from the specified vertex `s`. It processes each vertex by marking it visited and enqueuing its unvisited neighbors.

The **time complexity** of BFS is *O*(*V* + *E*). Each vertex is enqueued and dequeued once, and each edge is considered once.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaaa_HTML.png)

Figure [8.20](#623387_1_En_8_Chapter.xhtml#Fig20) shows an example of Breadth-First Search starting at node 0\. The nodes are numbered with the order in which they are added to the queue, from 0 to 9\. The edges used to add the next nodes to the queue are colored in red.

### 8.3.3 Advanced Graph Operations

Beyond basic traversals, graphs often require more sophisticated operations. Let’s enhance the functionality of graph data structures by checking for connectivity and performing path existence queries.

#### Checking for Connectivity

Checking for connectivity involves determining if there is a path between any two vertices in the graph. This can be achieved using graph traversal algorithms like DFS or BFS.

In this implementation, `isConnected` checks if all vertices are reachable from the starting vertex (0). It uses DFS to mark all reachable vertices and then verifies if all vertices are visited.

The **time complexity** for checking connectivity is *O*(*V* + *E*), as it uses DFS which traverses all vertices and edges.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig20_HTML.jpg)

Figure 8.20

Example of Breadth-First Search starting at node 0\. Nodes are numbered with the order in which they are added to the queue, from 0 to 9\. Edges used to add the next nodes to the queue are colored in red

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaab_HTML.png)

#### Path Existence Queries

Path existence queries determine whether there is a path between two vertices. This is useful in many real-world applications, like finding if there is a route between two locations on a map.

In this implementation, `pathExists` uses DFS to determine if there is a path from `src` to `dest`. The recursive function marks the source vertex as visited and explores its neighbors. If it reaches the destination, it returns true.

The **time complexity** for path existence queries is *O*(*V* + *E*), as it uses DFS which traverses all vertices and edges.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaac_HTML.png)

### 8.3.4 Graph Traversal Class Updates

To summarize, here is the updated class definition for `GraphAdjList`, which includes methods for both DFS and BFS, as well as advanced operations like checking connectivity and path existence queries:

![](images/623387_1_En_8_Chapter/623387_1_En_8_Figaaad_HTML.png)

**Design Considerations**

When designing DFS and BFS for a graph, consider the following points:

*   Ensure the graph’s vertices and edges are accurately represented.

*   Handle disconnected graphs by initiating traversal from all unvisited vertices.

*   Avoid stack overflow in deep or infinite graphs by using an iterative approach for DFS if necessary.

*   Optimize space usage by keeping track of visited vertices to avoid reprocessing in BFS.

In this section, we covered both fundamental and advanced graph operations. We explored the concepts, implementations, and design considerations for Depth-First Traversal (DFS), Breadth-First Traversal (BFS), checking connectivity, and path existence queries. With these tools, you can effectively navigate and manipulate graph data structures in your applications.

## 8.4 Performance Considerations

This section discusses the performance considerations for graph operations, storage requirements, and the trade-offs involved in choosing different graph representations, specifically adjacency matrix vs. adjacency list.

### 8.4.1 Time Complexity of Graph Operations

The time complexity of graph operations varies depending on the representation of the graph. Table [8.2](#623387_1_En_8_Chapter.xhtml#Tab2) summarizes the time complexities for insertion, deletion, and search operations in different graph representations.

Table 8.2

Comparison of Time Complexity for Different Graph Operations

| **Operation** | **Adjacency Matrix** | **Adjacency List** |
| --- | --- | --- |
| Insertion of Vertex | *O*(*V*²) | *O*(1) |
| Removal of Vertex | *O*(*V*²) | *O*(*V* + *E*) |
| Insertion of Edge | *O*(1) | *O*(1) |
| Removal of Edge | *O*(1) | *O*(*E*∕*V* ) on average, *O*(*E*) worst case |
| Check Edge Existence | *O*(1) | *O*(*E*∕*V* ) on average, *O*(*E*) worst case |
| Iterate Over All Edges | *O*(*V*²) | *O*(*V* + *E*) |

**Summary of Key Operations**

*   **Adjacency Matrix:** Efficient for dense graphs where the number of edges is close to *V*². Operations such as insertion, deletion, and edge existence checks are very fast. However, inserting or removing a vertex requires resizing the entire matrix, which is time-consuming.

*   **Adjacency List:** Efficient for sparse graphs where the number of edges is much less than *V*². Allows for fast insertion of vertices and edges. However, removing a vertex or an edge can be slower compared to the adjacency matrix due to the need to update multiple lists.

### 8.4.2 Space Complexity

The space complexity of a graph depends on its representation and the density of the graph (i.e., the number of edges relative to the number of vertices). Table [8.3](#623387_1_En_8_Chapter.xhtml#Tab3) compares the space complexity for adjacency matrix and adjacency list representations.

Table 8.3

Comparison of Space Complexity for Different Graph Representations

| **Representation** | **Space Complexity** | **Suitability** |
| --- | --- | --- |
| Adjacency Matrix | *O*(*V*²) | Dense Graphs (*E* ≈ *V*²) |
| Adjacency List | *O*(*V* + *E*) | Sparse Graphs (*E* ≪ *V*²) |

### 8.4.3 Choosing the Right Representation

Choosing the appropriate graph representation depends on the graph’s density and the specific requirements of the operations to be performed. For dense graphs with a high number of edges, the adjacency matrix is beneficial due to its constant-time edge operations. For sparse graphs, the adjacency list is preferred due to its lower space complexity and efficient edge iteration capabilities.

#### When to Use Which Representation

**Use Adjacency Matrix If**

*   The graph is dense (i.e., the number of edges is close to *V*²).

*   Quick edge existence checks are crucial.

*   The graph structure does not change frequently, and space is not a constraint.

**Use Adjacency List If**

*   The graph is sparse (i.e., the number of edges is much less than *V*²).

*   Efficient memory usage is necessary.

*   The graph structure changes frequently, requiring dynamic edge insertions and deletions.

Understanding the trade-offs between different graph representations allows for informed decisions based on the specific requirements of the application. Each representation has its advantages and disadvantages, making it suitable for different scenarios.

This section provided an overview of performance considerations for graph data structures, including time complexity, space complexity, and trade-offs when choosing different graph representations.

## 8.5 Summary

In this chapter, we explored the versatile and powerful data structure known as graphs. We began with an introduction to the basic concepts and terminology of graphs, covering vertices, edges, and various graph properties such as connectedness, planarity, and bipartiteness.

We then delved into different ways to represent graphs, focusing on adjacency matrices and adjacency lists. These representations were thoroughly discussed, including their implementation and the trade-offs involved in terms of time and space complexity.

Graph traversal techniques, specifically Depth-First Search (DFS) and Breadth-First Search (BFS), were covered in detail. We provided implementations and discussed their uses, concepts, and complexities.

Advanced graph operations were also examined, such as checking connectivity and determining the path existence between vertices. These operations are crucial for real-world applications such as network analysis and pathfinding.

Finally, we discussed performance considerations, comparing the efficiency of various graph operations and representations. This comprehensive understanding equips you with the knowledge to choose the appropriate graph representation and perform efficient graph operations based on the specific requirements of your application.

![](images/623387_1_En_8_Chapter/623387_1_En_8_Fig21_HTML.jpg)

Figure 8.21

Class diagram for graph implementations. This diagram includes `GraphAdjMatrix`, `GraphAdjList`, and their relationships with other classes

The class diagram in Figure [8.21](#623387_1_En_8_Chapter.xhtml#Fig21) provides an overview of the graph implementations discussed in this chapter, showcasing the relationships and interactions between the various components.

**Problems**

**Discussion**

1.  Explain the differences between directed and undirected graphs. Provide examples of real-world scenarios where each type would be applicable.

2.  Compare and contrast adjacency matrices and adjacency lists. What are the main advantages and disadvantages of each representation?

3.  Describe the Depth-First Search (DFS) algorithm. What are its main uses and in what scenarios is it most effective?

4.  Explain the Breadth-First Search (BFS) algorithm. How does it differ from DFS, and what are its primary applications?

5.  In what situations would it be more beneficial to use an adjacency matrix over an adjacency list? Explain your reasoning with examples.

6.  What are the key considerations when designing a graph data structure for a dynamic environment where edges and vertices are frequently added or removed?

7.  How can graph traversal algorithms like DFS and BFS be used to check for connectivity in a graph? Provide a step-by-step explanation.

8.  Discuss the time and space complexities of graph operations (insertion, deletion, and search) for both adjacency matrices and adjacency lists.

9.  Describe a real-world application where path existence queries are crucial. How would you implement this in a graph data structure?

10.  How do the concepts of graph density and connectivity influence the choice of algorithms and data structures for graph traversal and modification?

**Multiple Choice Questions**

1.  Which of the following graph representations is more space-efficient for a sparse graph?
    1.  Adjacency matrix

    2.  Incidence matrix

    3.  Adjacency list

    4.  Edge list

2.  What is the time complexity of checking if an edge exists between two vertices in an adjacency matrix?
    1.  *O*(1)

    2.  *O*(*V* )

    3.  *O*(*E*)

    4.  ![$$O(\log V)$$](images/623387_1_En_8_Chapter/623387_1_En_8_Chapter_TeX_IEq9.png)

3.  In which graph representation are all neighbors of a vertex stored in a list associated with that vertex?
    1.  Adjacency matrix

    2.  Incidence matrix

    3.  Adjacency list

    4.  Edge list

4.  Which of the following algorithms can be used to detect cycles in a graph?
    1.  Depth-First Search (DFS)

    2.  Breadth-First Search (BFS)

    3.  Dijkstra’s Algorithm

    4.  Prim’s Algorithm

5.  What is the space complexity of an adjacency matrix for a graph with *V*  vertices?
    1.  *O*(*V* )

    2.  *O*(*E*)

    3.  *O*(*V* + *E*)

    4.  *O*(*V*²)

6.  In a Breadth-First Search (BFS), what data structure is typically used to manage the vertices to be explored?
    1.  Stack

    2.  Queue

    3.  Priority queue

    4.  Linked list

7.  Which graph traversal algorithm is best suited for finding the shortest path in an unweighted graph?
    1.  Depth-First Search (DFS)

    2.  Breadth-First Search (BFS)

8.  What is the primary advantage of using an adjacency list over an adjacency matrix?
    1.  Faster edge existence checks

    2.  Lower space complexity for sparse graphs

    3.  Easier to implement

    4.  Better suited for dense graphs

9.  How can you determine if a graph is connected?
    1.  By performing a Depth-First Search (DFS) or Breadth-First Search (BFS) and checking if all vertices are visited

    2.  By counting the number of edges

    3.  By checking the degree of each vertex

10.  Which of the following is a key characteristic of a dense graph?
    1.  The number of edges is close to the square of the number of vertices.

    2.  The number of edges is much less than the number of vertices.

    3.  There are no cycles.

    4.  All vertices have the same degree.

11.  What is the time complexity of iterating over all edges in an adjacency list?
    1.  *O*(*V* )

    2.  *O*(*E*)

    3.  *O*(*V*²)

    4.  *O*(*V* + *E*)

12.  Which of the following is not a typical use of Depth-First Search (DFS)?
    1.  Pathfinding in mazes

    2.  Topological sorting

    3.  Finding connected components

    4.  Finding shortest paths in weighted graphs

13.  What is the primary disadvantage of using an adjacency matrix for representing sparse graphs?
    1.  Difficult to implement

    2.  High space complexity

    3.  Slow edge existence checks

    4.  Inefficient iteration over edges

14.  Which of the following graph traversal algorithms is guaranteed to visit all vertices exactly once in a connected graph?
    1.  Depth-First Search (DFS)

    2.  Breadth-First Search (BFS)

    3.  Both DFS and BFS

    4.  Neither DFS nor BFS

15.  In an undirected graph, how many edges are present if the adjacency matrix is fully populated (i.e., dense graph)?
    1.  *V* 

    2.  *V*²

    3.  *V* (*V* − 1)∕2

    4.  *V* (*V* − 1)

**Programming Problems**

1.  **Graph Connectivity:** Write a function that determines if a graph is connected using Depth-First Search (DFS). Discuss the time complexity of your solution.

2.  **Shortest Path in Unweighted Graph:** Implement a function to find the shortest path between two vertices in an unweighted graph using BFS. Analyze the time complexity of your solution.

3.  **Detect Cycle in Directed Graph:** Write a function to detect a cycle in a directed graph using Depth-First Search (DFS). Provide a complexity analysis of your approach.

4.  **Connected Components:** Implement a function to find all connected components in an undirected graph using DFS. Explain the logic and analyze its time complexity.

5.  **Topological Sort:** Write a function to perform a topological sort on a directed acyclic graph (DAG). Discuss the applications of topological sorting and analyze its time complexity.

6.  **Graph Coloring:** Implement a function to determine if a graph can be colored using two colors such that no two adjacent vertices share the same color (i.e., bipartite graph). Analyze the complexity of your solution.

# 9. Specialized Data Structures and Techniques

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figa_HTML.png)

**Objective**

In this chapter, we will explore specialized data structures that offer unique solutions to specific computational problems. These structures are designed to enhance performance in terms of speed and memory usage in scenarios where fundamental data structures may not be sufficient. By the end of this chapter, you will have a comprehensive understanding of these advanced data structures and their practical applications. Here’s what you can look forward to:

1.  **Exploring Heaps:** We will begin with heaps, both Max-Heaps and Min-Heaps, discussing their properties, applications, and operations like insertion, deletion, and heapification.

2.  **Priority Queues:** Learn about priority queues, which are often implemented using heaps, and understand how they manage tasks efficiently by always keeping the highest (or lowest) priority element accessible. You will explore their structure, operations, and performance in various use cases.

3.  **Building and Using Maps:** Learn about map data structures, focusing on key-value pairs, hash functions, and collision handling using chained hash tables. You will understand how to implement and utilize maps efficiently.

4.  **Space-Efficient Linked Lists:** Discover how space-efficient linked lists minimize pointer overhead by storing multiple elements in each node. We will cover their structure, operations, and performance benefits.

5.  **Understanding Skip Lists:** Dive into skip lists, a probabilistic data structure that allows fast search, insertion, and deletion operations. You will learn about their layered structure, rules, and implementation.

6.  **Performance Analysis and Applications:** Finally, we will analyze the performance of these specialized data structures and explore their applications in various real-world scenarios. This will include a comparison with other data structures and a discussion on their advantages.

## 9.1 Introduction

In the world of computer science, data structures play a crucial role in organizing and managing data efficiently. While basic structures like arrays, linked lists, and trees form the foundation, specialized data structures offer unique solutions to complex problems. In this chapter, we will explore a variety of advanced data structures designed to enhance performance regarding speed and memory usage in specific scenario. By diving into heaps, maps, space-efficient linked lists, and skip lists, you will learn how to optimize algorithms and tackle computational challenges more effectively. Let’s explore the functionality of these specialized data structures, their implementation specifics, and their real-world uses. By the conclusion of this chapter, you will have the expertise to select and apply the appropriate data structure for any problem, guaranteeing that your solutions are both effective and refined.

## 9.2 Heaps

### 9.2.1 Introduction to Heaps

**Heaps** are specialized tree-based data structures that satisfy the heap property, making them ideal for implementing priority queues.

Heaps are commonly used in scenarios where quick access to the *largest* or *smallest* element is required, such as in scheduling algorithms, graph algorithms (like Dijkstra’s shortest path), and efficient priority queues. Therefore, there are two types of heaps: **Max-Heap** and **Min-Heap**.

In a Max-Heap, for any given node `u`, the value of `u` is greater than or equal to the values of its children (successors), ensuring that the largest element is at the root. Mathematically:

![$$\displaystyle \begin{aligned} \forall \, \text{node} \, \mathtt{u}, \, \text{value}(\mathtt{u}) \geq \text{value}(\text{successor}(\mathtt{u})) \end{aligned}$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_Equa.png)

Conversely, in a Min-Heap, the value of `u` is less than or equal to the values of its children (successors), ensuring that the smallest element is at the root. Mathematically:

![$$\displaystyle \begin{aligned} \forall \, \text{node} \, \mathtt{u}, \, \text{value}(\mathtt{u}) \leq \text{value}(\text{successor}(\mathtt{u})) \end{aligned}$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_Equb.png)

As shown in Figure [9.1](#623387_1_En_9_Chapter.xhtml#Fig1), the structure of a heap can either be a Max-Heap (1) or a Min-Heap (2) depending on whether the root is the maximum or minimum element in the heap.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig1_HTML.jpg)

Figure 9.1

An illustration of (1) a Max-Heap where the value of node `u` is greater than or equal to the values of its successors and (2) a Min-Heap where the value of node `u` is less than or equal to the values of its successors. This ensures the root of the heap is the largest element in a Max-Heap and the smallest element in a Min-Heap

#### Properties of Heaps

Heaps have several essential properties:

*   **Complete Binary Tree:** A heap is a complete binary tree, meaning all levels are fully filled except possibly for the last level, which is filled from left to right (see “Types of Binary Trees” in Chapter 7).

*   **Heap Property:** The specific heap property (max or min) must be satisfied by every parent-child (successor) relationship.

**Max-Heap**

A Max-Heap ensures that the largest element is always at the root. Each parent node has a value greater than or equal to its children’s values.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig2_HTML.jpg)

Figure 9.2

An example of a Max-Heap

▪ Example 9.1

**Max-Heap Property**

In the example shown in Figure [9.2](#623387_1_En_9_Chapter.xhtml#Fig2): ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq1.png)

*   The root node (15) is the largest element.

*   The value of the root node (15) is greater than its children (10 and 12).

*   The value of node 10 is greater than its children (8 and 9).

*   The value of node 12 is greater than its child (11).

*   The value of node 8 is greater than its children (4 and 7).

**Min-Heap**

A Min-Heap ensures that the smallest element is always at the root. Each parent node has a value less than or equal to its children’s values.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig3_HTML.jpg)

Figure 9.3

An example of a Min-Heap

▪ Example 9.2

**Min-Heap Property**

In the example shown in Figure [9.3](#623387_1_En_9_Chapter.xhtml#Fig3): ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq2.png)

*   The root node (1) is the smallest element.

*   The value of the root node (1) is less than its children (3 and 6).

*   The value of node 3 is less than its children (5 and 9).

*   The value of node 6 is less than its children (8 and 7).

*   The value of node 5 is less than its children (10 and 12).

### 9.2.2 Binary Heaps

Binary heaps are the most common form of heaps, implemented using arrays for efficient access and manipulation.

As shown in Figure [9.4](#623387_1_En_9_Chapter.xhtml#Fig4), binary heaps can be efficiently represented using arrays. The array representation allows easy access to the parent and child nodes. For a node at index *i*:

*   The parent node is at index ⌊(*i* − 1)∕2⌋.

*   The left child is at index 2*i* + 1.

*   The right child is at index 2*i* + 2.

The following code defines a `BinaryHeap` class with basic functions to access parent and child nodes, as well as other essential heap operations:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig4_HTML.jpg)

Figure 9.4

A representation of binary heaps using trees and corresponding arrays. (1) The Max-Heap tree on the right has the root node 15 and is represented by the array. (2) The Min-Heap tree on the left has the root node 1 and is represented by the array

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaa_HTML.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaab_HTML.png)

The class diagram (refer to Figure [9.5](#623387_1_En_9_Chapter.xhtml#Fig5)) provides an overview of the structure and relationships within the `BinaryHeap` class.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig5_HTML.jpg)

Figure 9.5

Class diagram of `BinaryHeap`

**Heap Operations**

Heaps support several fundamental operations, including insertion, deletion, and heapification. The following are typical implementations for binary heaps.

#### Insertion

Insertion in a heap involves adding a new element at the end of the heap (tree or array) to maintain the complete tree property and then “bubbling up” the element to its correct position to restore the heap property. This process is also known as “heapify-up.”

▪ Example 9.3

**Inserting a Value into a Min-Heap**

As shown in Figure [9.6](#623387_1_En_9_Chapter.xhtml#Fig6), inserting the element 2 into the Min-Heap starts by adding the new element at the end of the array. It then bubbles up to maintain the heap property. Initially, 2 is swapped with 9, then with 3, ensuring the heap property is maintained. The root node (1) remains the smallest element. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq3.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig6_HTML.jpg)

Figure 9.6

Insertion of the element 2 into a Min-Heap. The new element 2 is added at the end of the array and then bubbled up to its correct position. Initially, 2 is swapped with 9, then with 3, ensuring the heap property is maintained. The root node (1) remains the smallest element

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaac_HTML.png)

The `add` function inserts a new element at the end of the heap array and then calls `heapifyUp` to ensure the heap property is maintained by swapping the new element with its parent until it is in the correct position.

#### Deletion (Remove Min/Max)

Deletion typically involves removing the root element, which is either the maximum or minimum element in the heap, depending on whether it is a **Max-Heap** or **Min-Heap**. The last element in the heap is then moved to the root position, and the heap property is restored by “bubbling down” this element. This process is known as “heapify-down.”

▪ Example 9.4

**Deletion in a Min-Heap**

As illustrated in Figure [9.7](#623387_1_En_9_Chapter.xhtml#Fig7), the root element (1) is removed from the Min-Heap. The last element (7) is moved to the root position, and then the heap property is restored by “bubbling down” the new root. Initially, 7 is swapped with 3, then with 5, ensuring the heap property is maintained. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq4.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig7_HTML.jpg)

Figure 9.7

Removal of the minimum element (1) from a Min-Heap. The root element (1) is swapped with the last element (7), and then the heap property is restored by “bubbling down” the new root. The new root (7) is swapped with 3 and then with 5 to maintain the Min-Heap property

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaad_HTML.png)

The `deleteRoot` function removes the root element by swapping it with the last element in the heap, then calling `heapifyDown` to restore the heap property.

#### Remove an Element

This operation removes a specific value from the heap and maintains the heap property.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig8_HTML.jpg)

Figure 9.8

Removal of the element 3 from a Min-Heap. The element 3 is located and replaced with the last element (7). The heap property is restored by “bubbling down” the new value (7), which is swapped with 5 to maintain the Min-Heap property

▪ Example 9.5

**Removing an Element in a Min-Heap**

As illustrated in Figure [9.8](#623387_1_En_9_Chapter.xhtml#Fig8), the element 3 is removed from the Min-Heap. After locating the element 3, it is replaced with the last element (7). To maintain the Min-Heap property, the new value (7) is bubbled down by swapping it with 5\. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq5.png)

Here is the code that performs the remove operation:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaae_HTML.png)

In the `remove` function, the element to be removed is first located using the `indexOf` function. If the element is found, it is replaced with the last element in the heap array. The `heapifyDown` function is then called to restore the heap property by bubbling down the replaced element to its correct position.

#### Heapify

The heapify operation is used to build a heap from an arbitrary array of elements. It ensures that the heap property is satisfied for all elements in the array. The heapify process can be performed efficiently in *O*(*n*) time using a bottom-up approach.

▪ Example 9.6

**Heapify**

As illustrated in Figure [9.9](#623387_1_En_9_Chapter.xhtml#Fig9), the heapify operation transforms an arbitrary array into a Min-Heap. Initially, the element 3 at index 2 is swapped with 1, its smaller child. Next, the element 8 at index 1 is swapped with 2, maintaining the Min-Heap property. Finally, the root element 7 is bubbled down, resulting in a valid Min-Heap. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq6.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaf_HTML.png)

The `buildHeap` function starts from the last non-leaf node and applies the `heapify` `Down` function to each node in a bottom-up manner. This ensures that all subtrees are valid heaps, resulting in an overall heapified array.

**Note:** When building the heap from an array, avoid unnecessary copying of the array. Use the original array and build the heap in place.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig9_HTML.jpg)

Figure 9.9

Illustration of the heapify operation. Starting with the array representation of a tree, the heapify operation adjusts the elements to maintain the heap property. The process involves “bubbling down” elements to their correct positions

#### Peek

The `peek` function retrieves the root element of the heap without removing it. This function is particularly useful in priority queues (discussed in the next section) where you want to inspect the highest priority element without modifying the heap.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaag_HTML.png)

#### Heap Sort Algorithm

Heap sort is a comparison-based sorting algorithm that leverages the heap data structure to sort elements. The algorithm involves building a heap from the input data and then repeatedly extracting the maximum (for a Max-Heap) or minimum (for a Min-Heap) element from the heap and placing it at the end of the sorted array.

▪ Example 9.7

**Heap Sort with a Min-Heap**

Consider the array [4, 10, 3, 5, 1]. The heap sort process is as follows:

*   Build a Min-Heap: [1, 4, 3, 10, 5]

*   Swap the root with the last element and reduce the heap size: [5, 4, 3, 10, 1]

*   Heapify the root: [3, 4, 5, 10, 1]

*   Repeat the process:
    *   Swap: [3, 4, 5, 10, 1] → [10, 4, 5, 3, 1]

    *   Heapify: [4, 10, 5, 3, 1]

    *   Swap: [4, 10, 5, 3, 1] → [5, 10, 4, 3, 1]

    *   Heapify: [4, 10, 5, 3, 1]

    *   Swap: [4, 10, 5, 3, 1] → [10, 5, 4, 3, 1]

    *   Heapify: [5, 10, 4, 3, 1]

The sorted array in descending order is [10, 5, 4, 3, 1]. Reversing this gives the sorted array in ascending order: [1, 3, 4, 5, 10]. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq7.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaah_HTML.png)

In the `heapSort` function, the smallest element (root of the heap) is swapped with the last element in the heap and removed from the heap. The `heapifyDown` function is called to restore the heap property, and this process is repeated until all elements are sorted.

#### Performance Analysis

Heap sort is an efficient sorting algorithm with a time complexity of ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq8.png). This efficiency comes from the heap operations, which ensure that both insertion and removal operations run in ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq9.png) time. The algorithm performs well with large datasets and is not sensitive to the initial ordering of the data.

*   **Time Complexity:** The heap construction phase takes *O*(*n*) time, and each of the *n* removal operations takes ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq10.png) time, leading to an overall time complexity of ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq11.png).

*   **Space Complexity:** Heap sort has a space complexity of *O*(1) because it is an in-place sorting algorithm that requires no additional storage beyond the input array.

### 9.2.3 Optimizing Binary Heap Operations

Optimizing the performance of binary heap operations can lead to significant improvements in efficiency, particularly for large data or frequent operations.

#### Optimized HeapifyDown

In the `heapifyDown` function, our aim is to minimize the number of swaps by determining the smallest (or largest, in the case of a Max-Heap) among the current node and its children before performing any swaps. This approach ensures that only the necessary swaps are made, reducing the overall number of swaps.

Implementing `heapifyDown` iteratively avoids the overhead associated with recursive function calls and eliminates the risk of stack overflow in deep-recursion scenarios. The iterative approach uses a loop that continues until the heap property is restored, making it generally more efficient than a recursive implementation.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaai_HTML.png)

The function starts by checking the children on the left and right of the current node to determine the smallest element. If either child is smaller than the current node, a swap is performed, and the process continues iteratively. The loop ends when the current node is smaller than both of its children, ensuring that the heap property is maintained.

#### Batch Insertions

If multiple elements need to be inserted, consider inserting them all at once and then performing a single `buildHeap` operation. This reduces the number of heapify operations needed and optimizes the overall insertion time.

### 9.2.4 Customizing Binary Heaps with `HeapType`

In the previous section, we discussed the standard implementation of binary heaps, which could be either a Min-Heap or a Max-Heap. To make our `BinaryHeap` class more customizable, we introduce an enumeration `HeapType` that allows the heap to be configured as either a Min-Heap or a Max-Heap at the time of creation.

#### HeapType Enumeration

The `HeapType` enumeration is defined as follows:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaj_HTML.png)

This enumeration enables the user to specify the desired heap type when instantiating a `BinaryHeap` object. Depending on the `HeapType` provided, the heap will either maintain the smallest element at the root (Min-Heap) or the largest element at the root (Max-Heap).

#### Customizing the `BinaryHeap` Class

The `BinaryHeap` class has been modified to include a `HeapType` member, which is initialized through the constructor. The class now supports both Min-Heaps and Max-Heaps using the same underlying implementation, with the behavior controlled by the `HeapType`.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaak_HTML.png)

**Helper Functions for Comparison**

A key change in this implementation is the introduction of a comparison helper function, `compare`, which determines the correct order of elements based on the heap type.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaal_HTML.png)

**Updating Heapify Functions**

The `heapifyUp` and `heapifyDown` functions have been updated to use the `compare` function, ensuring that elements are correctly ordered according to the specified heap type.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaam_HTML.png)

These changes ensure that the `BinaryHeap` class is flexible and can be used to implement Min-Heaps and Max-Heaps efficiently, depending on the needs of the application.

#### Benefits of Customization

This customization allows for a single, unified implementation of the `BinaryHeap` class that can cater to different use cases. Whether the application requires a priority queue that prioritizes the smallest or the largest element, this flexible implementation provides a robust solution. The use of the `HeapType` enumeration enhances code readability and maintainability, as the heap’s behavior is clearly defined and controlled through the constructor.

Overall, this update makes the `BinaryHeap` class a more powerful and adaptable data structure, suitable for a wide range of applications that rely on heap-based algorithms.

## 9.3 Priority Queues

### 9.3.1 Introduction to Priority Queues

A **priority queue** is a data structure that manages elements based on their priority rather than their insertion order. This makes priority queues particularly useful in scenarios such as task scheduling, where tasks with higher priority need immediate attention.

Priority queues are commonly implemented using a **heap**, a dynamic structure that efficiently maintains the highest (or lowest) priority element at the root. This arrangement allows for quick access and modification of elements based on their priority.

### 9.3.2 Implementing a Priority Queue with a Heap

As shown in Figure [9.10](#623387_1_En_9_Chapter.xhtml#Fig10), the priority queue is built using a Max-Heap, where each element is represented as a `PQNode` that contains data and its associated priority. The heap structure ensures that the node with the highest priority is always at the root, facilitating efficient operations on the highest priority elements.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig10_HTML.jpg)

Figure 9.10

An illustration of a Max-Heap with an array representation where each element is a `PQNode` containing data and priority. The heap orders nodes by priority, keeping the highest priority node at the root

#### Node Structure Definition

The `PQNode` class represents each element in the priority queue, storing both data and its priority. This structure supports comparison operations, ensuring that the heap can correctly organize nodes by priority.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaan_HTML.png)

#### Priority Queue Class Definition

The `PriorityQueue` class uses a customized `BinaryHeap` with a `MAX_HEAP` configuration. This ensures that the highest priority element is always at the root, making it ideal for scenarios where tasks with the highest priority need to be processed first.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaao_HTML.png)

Figure [9.11](#623387_1_En_9_Chapter.xhtml#Fig11) shows the class diagram of the `PriorityQueue` and its relationship with `BinaryHeap` and `PQNode`.

### 9.3.3 Priority Queue Operations

The following sections describe the key operations of the `PriorityQueue` class, including insertion, removal, and peeking at the highest priority element.

#### Insertion

The `add` function inserts a new `PQNode` into the heap based on its priority, maintaining the heap property. This operation runs in ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq12.png) time due to the underlying heap structure.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig11_HTML.jpg)

Figure 9.11

Class diagram of `PriorityQueue` showing its composition with `BinaryHeap` and its relationship with `PQNode`

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaap_HTML.png)

#### Pop Operation

The `pop` function removes and returns the element with the highest priority, adjusting the heap to maintain the Max-Heap property. This operation is efficient with a time complexity of ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq13.png).

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaq_HTML.png)

#### Peek Operation

The `peek` function retrieves the element with the highest priority without removing it, allowing you to inspect the top element of the priority queue efficiently. This operation runs in *O*(1) time.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaar_HTML.png)

### 9.3.4 Performance Analysis

The efficiency of a priority queue implemented with a heap is closely related to the performance of the underlying heap operations:

*   **Insertion:** ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq14.png) due to reordering the heap when adding new elements

*   **Pop:** ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq15.png) as it involves removing the root and rebalancing the heap

*   **Peek:** *O*(1) as it simply accesses the root without modifying the heap

**Note:** The use of a Max-Heap configuration allows the `PriorityQueue` to efficiently manage elements based on their priority, ensuring that the highest priority element is always quickly accessible.

This structure provides an efficient and scalable approach to managing elements based on priority, making it suitable for a variety of high-performance applications

## 9.4 Maps

### 9.4.1 Introduction to Maps

**Maps**, also known as dictionaries or associative arrays, are data structures that store key-value pairs. They provide an efficient way to associate data (**values**) with unique identifiers (**keys**). Maps are widely used in various applications, such as implementing databases, caching mechanisms, etc.

### 9.4.2 Key-Value Pairs

A **key-value pair** consists of a unique **key** and its associated **value**. The **key** acts as a unique identifier for the associated value. Keys are used to identify and access values quickly, making them essential for the efficient performance of maps. Keys must be unique within a map to ensure that each value can be accurately and efficiently retrieved. Examples of keys include

*   Employee IDs

*   Product codes

*   Usernames

The **value** is the data associated with a specific key. When a key is provided, the map uses it to quickly locate and retrieve the corresponding value. Values can be any type of data, such as

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig12_HTML.jpg)

Figure 9.12

Example of key-value pairs: each unique key (Employee ID) is associated with a value (Employee Name)

*   Names of employees

*   Descriptions of products

*   User profiles

As shown in Figure [9.12](#623387_1_En_9_Chapter.xhtml#Fig12), each unique key (Employee ID) is associated with a value (Employee Name). This demonstrates how maps store and retrieve data efficiently. For instance, keys 101, 102, and 103 are associated with values ”Alice,” ”Bob,” and ”Charlie,” respectively.

Figure [9.13](#623387_1_En_9_Chapter.xhtml#Fig13) illustrates the structure of a key-value pair. The separation of the key and value into distinct components allows maps to perform efficient lookups, updates, and deletions. This structure is fundamental in various applications, from databases to caching systems.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig13_HTML.jpg)

Figure 9.13

The structure of a key-value pair

### 9.4.3 Map Structure

The primary operations supported by maps include insertion, deletion, and lookup of key-value pairs. The efficiency of these operations is crucial for the performance of applications that rely on maps.

As shown in Figure [9.14](#623387_1_En_9_Chapter.xhtml#Fig14), the map structure consists of an array of buckets, each pointing to the head of a linked list. This approach, known as separate chaining, is used to handle collisions. When multiple keys hash to the same bucket, their key-value pairs are stored in the linked list associated with that bucket.

▪ Example 9.8

**Key-Value Pairs in Map**

In this example (see Figure [9.14](#623387_1_En_9_Chapter.xhtml#Fig14)): ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq16.png)

*   ”Alice” with key 101 and ”David” with key 111 are both stored in bucket 0.

*   ”Bob” with key 102 is stored in bucket 3.

*   ”Charlie” with key 103 is stored in bucket 4.

The array contains a fixed number of buckets, typically denoted by *m*. The array can be resized, but this requires rehashing to ensure keys are placed in their proper new locations.

### 9.4.4 Implementing a Map

We will build a simple map data structure in C++ using a `ChainedHashTable` for separate chaining to handle collisions. The `ChainedHashTable` class was implemented in Chapter 6 and will be used here as part of the `Map` implementation.

#### Pair Implementation

Let’s start by defining the `Pair` structure that holds the key-value pairs. The `Pair` structure encapsulates a key and its corresponding value, providing constructors for initialization, operator overloading for comparisons, and implicit conversion for easy access.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig14_HTML.jpg)

Figure 9.14

Structure of the map with array of buckets and linked lists for separate chaining

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaas_HTML.png)

The `Pair` structure ensures that each key is unique and can be efficiently compared and stored within the `ChainedHashTable`.

#### Map Class Definition

Next, we define the `Map` class, which uses `ChainedHashTable` with templates to handle the `Pair` structure, allowing for flexible key-value pair storage. This class provides essential operations such as adding, removing, and retrieving key-value pairs.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaat_HTML.png)

The `Map` class leverages the underlying `ChainedHashTable` for efficient management of key-value pairs, utilizing separate chaining to handle collisions.

The class diagram (refer to Figure [9.15](#623387_1_En_9_Chapter.xhtml#Fig15)) provides an overview of the structure and relationships within the `Map` class. In this implementation, the `Map` class is composed of a `ChainedHashTable`, a generic structure that implements the `ISet` interface. This allows it to store collections of `Pair` objects, where each `Pair` encapsulates a key-value relationship.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig15_HTML.jpg)

Figure 9.15

Class diagram of `Map` showing its relationship with `ChainedHashTable`, `Pair`, and `ISet`

#### Add Operation

Next, let’s implement the add operation. This function adds a key-value pair to the map, handling collisions by appending the pair to the appropriate linked list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaau_HTML.png)

In this code, the `add` function creates a new `Pair` object with the given key and value and then calls the `add` method on the `ChainedHashTable` to insert it.

#### Deletion Operation

The deletion operation removes a key-value pair from the map. It involves finding the appropriate linked list using the hash function and then removing the pair from the linked list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaav_HTML.png)

In this code, the `remove` function creates a temporary `Pair` object with the given key and a default value and then calls the `remove` method on the `ChainedHashTable` to remove the pair.

#### Lookup Operation

The lookup operation retrieves the value associated with a given key. It uses the hash function to find the appropriate linked list and then searches for the key in that list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaw_HTML.png)

In this code, the `get` function creates a temporary `Pair` object with the given key and a default value, checks if the `ChainedHashTable` contains the pair, and then iterates through the linked list at the appropriate bucket to find and return the value associated with the key. If the key is not found, an exception is thrown.

#### Display Operation

Finally, let’s implement a function to print the contents of the map. This function iterates through each bucket and prints the key-value pairs.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaax_HTML.png)

In this code, the `print` function calls the `print` method of the `ChainedHashTable`, which iterates through each bucket and prints the key-value pairs stored in that bucket.

#### Complete Example

Here is a complete example that demonstrates the usage of the `Map` class:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaay_HTML.png)

In the `main` function, we create a `Map` object with ten buckets, insert key-value pairs, print the map, look up a value, and remove a key-value pair.

#### Performance Analysis

The performance of the map operations is crucial for many applications. Here is a brief analysis:

*   **Insertion:** The average time complexity for insertion is *O*(1) due to the efficient handling of collisions using separate chaining. However, in the worst case, it can degrade to *O*(*c*), where *c* is the length of the longest chain.

*   **Deletion:** The average time complexity for deletion is *O*(1) for similar reasons. In the worst case, the time complexity can also degrade to *O*(*c*).

*   **Lookup:** The average time complexity for lookup is *O*(1), making maps highly efficient for quick data retrieval. As with insertion and deletion, the worst-case time complexity is *O*(*c*).

In conclusion, maps are versatile and efficient data structures that are widely used in various applications. By understanding their implementation and performance characteristics, you can make better decisions when designing systems that require efficient data storage and retrieval.

## 9.5 A Space-Efficient Linked List

A space-efficient linked list is a variation of traditional linked lists designed to reduce pointer overhead by storing multiple elements in each node. Instead of each node containing a single data value and pointers, each node contains an array of data values. This design minimizes the number of pointers, thereby reducing memory usage and potentially improving cache performance.

### 9.5.1 Structure of a Space-Efficient Linked List

In a space-efficient linked list, each node contains an array of data values and pointers to both the next and previous nodes. This structure reduces the number of pointers needed, as multiple data values are stored within each node.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig16_HTML.jpg)

Figure 9.16

Structure of a space-efficient linked list node. Each node contains an array of data values and pointers to the next and previous nodes

As shown in Figure [9.16](#623387_1_En_9_Chapter.xhtml#Fig16), each node stores an array of data values, effectively reducing the number of nodes and pointers compared to traditional linked lists. This compact design not only lowers memory usage but also improves cache locality, enhancing performance during traversal and manipulation.

#### Example: Pointer Complexity

To understand the benefits of a space-efficient linked list, let’s compare the number of pointers needed for storing 1000 records in singly-linked lists, doubly-linked lists, and space-efficient linked lists with different array sizes.

In a singly-linked list, each node contains a single data value and a pointer to the next node. Therefore, for 1000 records, we need 1000 pointers. In a doubly-linked list, each node contains a single data value and pointers to both the next and previous nodes. Therefore, for 1000 records, we need 2000 pointers (1000 next pointers + 1000 previous pointers).

In a space-efficient linked list, each node contains an array of data values. Let’s consider two scenarios: using an array size of *m* = 50 and *m* = 200\. If we divide 1000 records into arrays of size 50, we will have 20 nodes, each containing 50 data values. The number of pointers needed is 40 (20 next pointers + 20 previous pointers). If we divide 1000 records into arrays of size 200, we will have 5 nodes, each containing 200 data values. The number of pointers needed is 10 (5 next pointers + 5 previous pointers).

Table 9.1

Comparison of Space Complexity for Different Linked Lists

| **Linked List Type** | **Pointers per Node** | **Total Number of Pointers** | **Additional Space Complexity** |
| --- | --- | --- | --- |
| Singly-Linked List | 1 | 1000 | *O*(*n*) |
| Doubly-Linked List | 2 | 2000 | *O*(2*n*) ≈ *O*(*n*) |
| Space-Efficient (*m* = 50) | 2 | 40 | *O*(*n*∕*m*) |
| Space-Efficient (*m* = 200) | 2 | 10 | *O*(*n*∕*m*) |

As shown in Table [9.1](#623387_1_En_9_Chapter.xhtml#Tab1), a singly-linked list with 1000 records requires 1000 pointers. A doubly-linked list with 1000 records requires 2000 pointers. A space-efficient linked list with an array size of *m* = 50 requires 40 pointers, significantly reducing the pointer overhead. A space-efficient linked list with an array size of *m* = 200 requires only 10 pointers, further reducing the pointer overhead.

It is important to note that the additional space complexity shown in the table is in addition to the space required for storing the data itself. By reducing the number of pointers through the use of space-efficient linked lists, we achieve lower memory overhead and potentially better cache performance, especially for large datasets. However, it’s important to balance the node array size and the complexity of operations to suit the specific needs of the application.

### 9.5.2 Node Definition

A node in a space-efficient linked list stores multiple data elements in an array within each node, reducing the number of pointers required. This section defines the `ListNode` class used in the implementation of a space-efficient linked list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaz_HTML.png)

In this implementation, each `ListNode` contains:

*   `dataArray`: A dynamically allocated array of data values

*   `size`: The current number of elements stored in the array

*   `capacity`: The maximum number of elements the array can hold

*   `next` and `prev`: Pointers to the next and previous nodes, respectively, allowing bidirectional traversal of the list

#### Constructor and Destructor for ListNode

The constructor initializes the node by allocating memory for the data array and setting the size and pointer fields appropriately. The destructor releases the memory allocated for the data array, ensuring proper resource management.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaaa_HTML.png)

### 9.5.3 Implementation of Space-Efficient Linked List

The operations on a space-efficient linked list are similar to those on a traditional linked list, but they need to account for the fact that each node contains an array of data values.

#### Class Definition for SEList

We define the `SEList` class, which inherits from the `IList` interface and uses a dummy node to simplify edge cases, such as insertion and deletion at the boundaries.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaab_HTML.png)

The class diagram (refer to Figure [9.17](#623387_1_En_9_Chapter.xhtml#Fig17)) provides an overview of the structure and relationships within the `SEList` class. The `SEList` class inherits from the `IList` interface and is composed of multiple `ListNode` objects.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig17_HTML.jpg)

Figure 9.17

Class diagram of `SEList`, illustrating its inheritance from `IList` and its composition with `ListNode`

#### Constructor and Destructor

The constructor initializes the list with a dummy node and sets the node array size. The destructor clears the list and deletes the dummy node, ensuring all allocated memory is properly released.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaac_HTML.png)

#### Clear and Print Functions

The `clear` function removes all nodes from the list, resetting it to an empty state. The `print` function displays the elements of the list sequentially, while `printSubLists` provides a more structured view, showing the elements within each sublist separated by a custom delimiter.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaad_HTML.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaae_HTML.png)

#### Accessing Operations

In a space-efficient linked list, elements are distributed across multiple nodes, each containing an array. When accessing an element, the list is viewed as a contiguous array, but the actual storage is split among nodes. For example, consider an array of size *n* divided into two nodes, each with an array size *m*.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig18_HTML.jpg)

Figure 9.18

Illustration of array indexing in a space-efficient linked list

As shown in Figure [9.18](#623387_1_En_9_Chapter.xhtml#Fig18), Node 1 contains elements indexed from 0 to *m* − 1, and Node 2 contains elements indexed from *m* to 2*m* − 1\. To access the element at index 5, it is located in Node 2 at local index 1 (since 5 − *m* = 1). Array indexing is calculated by first navigating to the correct node and then using the local index within that node.

The `operator[]` function provides a convenient mechanism for accessing elements by their index. By overloading the `operator[]`, we can retrieve elements similarly to standard arrays. The `get` function leverages this operator to return the element at the specified index, ensuring consistent range checking to prevent out-of-bounds errors. Conversely, the `set` function identifies the appropriate node and the specific index within that node to update the value, maintaining the list structure’s integrity.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaaf_HTML.png)

#### Lookup Operation

The `indexOf` function finds the index of the specified item in the list by traversing the list, checking each element in the node’s array. If the item is found, it returns the index. If the item is not found, it returns –1.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaag_HTML.png)

#### Insertion Operation

In traditional linked lists, inserting a node at a specific position involves navigating to the desired location and adjusting a few pointers. However, in a space-efficient linked list where each node contains an array of elements, the process becomes more complex due to the need to manage array boundaries and potentially shift elements. To simplify the shifting of all elements, we can opt to split the array if it is full. Figure [9.19](#623387_1_En_9_Chapter.xhtml#Fig19) illustrates the steps involved in the `insertAt` operation. The `insertAt` function performs the following steps:

1.  **Navigate to the Appropriate Node:** Traverse the list to find the node that contains the desired index.

2.  **Handle Cases**
    *   **Case 1: If the List Is Empty:** If the list is empty, insert into a new node.

    *   **Case 2: If Inserting at the End:** If inserting at the end of the list, either append to the last node or create a new one.

    *   **Case 3: Split the Node If Full:** If the node is full, split it into two nodes and adjust pointers accordingly.

    *   **Case 4: Shift Elements and Insert:** If the node is not full, shift elements within the node to make room for the new element and insert it at the correct position.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaah_HTML.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaai_HTML.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig19_HTML.jpg)

Figure 9.19

Illustration of the Insert At operation. If the node is full, the steps are as follows: (1) create a new `ListNode`, (2) calculate the middle point, (3) copy the right half to the new `ListNode`, (4) adjust the current `ListNode` size, and (5) adjust pointers

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaaj_HTML.png)

#### Removal Operation

The `removeAt` function removes an item at a specified index. It performs the following steps:

1.  **Navigate to the Appropriate Node:** Traverse the list to find the node that contains the desired index.

2.  **Shift Elements:** Shift elements within the node to fill the gap created by the removed element.

3.  **Delete the Node If Empty:** If the node becomes empty after removal, delete it and adjust the pointers accordingly.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaak_HTML.png)

#### Push Front and Push Back

The `pushFront` and `pushBack` functions insert items at the beginning and end of the list, respectively. These operations are essential for efficiently managing elements in a space-efficient linked list, allowing for dynamic growth at both ends.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaal_HTML.png)

#### Pop Front and Pop Back

The `popFront` and `popBack` functions remove items from the beginning and end of the list, respectively. These functions are crucial for manipulating the list from both ends, providing flexibility in managing the elements.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaam_HTML.png)

#### Top Front and Top Back

The `topFront` and `topBack` return items at the beginning and end of the list without removing them. These functions are useful for peeking at the elements at both ends of the list, allowing access to the front and back elements efficiently.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaan_HTML.png)

### 9.5.4 Performance Analysis

In an optimized linked list, each node holds an array of elements, which decreases the number of pointers required compared to conventional linked lists. This lowers memory usage and can enhance performance efficiency. Nonetheless, some operations, like inserting or deleting elements at particular positions, may become more complex due to the need to manage arrays within nodes.

*   **Time Complexity**
    *   **Insertion or Removal at Specific Location:** *O*(*n*∕*m* + *m*) – Navigating to the appropriate node takes *O*(*n*∕*m*) time, and shifting elements within the node takes *O*(*m*) time. This combined time accounts for both traversal and adjustment within nodes.

    *   **Access (Get, Set):** *O*(*n*∕*m*) – Accessing elements requires locating the correct node, which takes *O*(*n*∕*m*) time, as nodes store multiple elements, making access faster compared to traditional linked lists.

*   **Space Complexity:** *O*(*n* + *n*∕*m*) – The number of pointers needed is reduced to *O*(*n*∕*m*), in addition to the space required for storing the data itself. In comparison, a traditional singly-linked list requires 2*n* pointers (one for each element and one for the next pointer), and a doubly-linked list requires 3*n* pointers (one for each element, one for the next pointer, and one for the previous pointer).

### 9.5.5 Advantages and Trade-Offs

The space-efficient linked list offers several advantages over traditional linked lists:

*   **Reduced Pointer Overhead:** By storing multiple data values in each node, the number of pointers is significantly reduced, leading to lower memory overhead.

*   **Improved Cache Performance:** Accessing an array of data values within a node can lead to better cache performance compared to accessing individual nodes scattered in memory.

However, there are also some trade-offs:

*   **Complexity of Operations:** Insertion, deletion, and traversal operations become more complex due to the need to manage arrays within nodes.

*   **Memory Allocation:** Nodes require dynamic memory allocation for their arrays, which can cause increased complexity in memory management.

In summary, a space-efficient linked list provides a balance between the flexibility of linked lists and the space efficiency of arrays. By understanding the structure and operations of this data structure, developers can make informed decisions about when and how to use it in their applications. The reduction in pointer overhead and improved cache performance make it a compelling choice for scenarios where space efficiency and performance are crucial, though it requires careful management of insertion and deletion operations.

## 9.6 Skip Lists

**Skip lists** are a probabilistic data structure that allows fast search, insertion, and deletion operations within an **ordered** sequence of elements. They are an alternative to balanced trees and are often easier to implement. Skip lists use a layered linked list structure, where each layer skips multiple elements to enable faster traversal.

### 9.6.1 Introduction to Skip Lists

Skip lists use multiple levels of linked lists to maintain order and allow for efficient search operations. The idea is to have multiple layers where each layer is a subset of the previous one, with the bottom layer containing all the elements in sorted order. Higher layers provide “shortcuts” to speed up the search process.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig20_HTML.jpg)

Figure 9.20

Structure of a skip list. The bottom layer contains all elements in sorted order, while higher layers provide shortcuts

As illustrated in Figure [9.20](#623387_1_En_9_Chapter.xhtml#Fig20), a skip list consists of multiple levels. The lowest level contains all the elements, and each higher level acts as an express lane, skipping multiple elements of the lower level.

### 9.6.2 Skip List Structure and Rules

The structure and behavior of a skip list are governed by the following rules.

#### Levels and Nodes

The skip list consists of multiple levels of linked lists, and each node within these levels has specific characteristics:

*   **Multiple Levels:** The bottom level (level 0) contains all the elements in sorted order. Each higher level acts as an express lane that skips multiple elements.

*   **Nodes:** Each node in a skip list contains a value and multiple forward pointers, one for each level (see Figure [9.21](#623387_1_En_9_Chapter.xhtml#Fig21)).

*   **Number of Levels:** The number of levels for each node is determined randomly, typically using a geometric distribution with a fixed probability *p*. For example, with *p* = 0.5, the probability that a node appears in level *i* is *p*^(*i*).

*   **Maximum Level:** The maximum level of any node is capped by a predefined limit, which is usually logarithmic to the number of elements in the skip list.

**Note:** The maximum number of levels in a skip list grows logarithmically with the number of elements *n*. Approximately half of the nodes are at level 1, a quarter at level 2, an eighth at level 3, and so forth. This distribution ensures that operations like search, insertion, and deletion can be performed in ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq17.png) time on average.

#### Insertion Rules

The following rules must be followed when inserting a new element into a skip list:

*   **Insert at All Levels:** When inserting a new element, it is added to all levels from level 0 up to the randomly assigned level.

*   **Maintain Order:** Each level must maintain the order of elements. The forward pointers of the nodes are updated to ensure that the new node is correctly placed at each level.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig21_HTML.jpg)

Figure 9.21

Illustration of a skip list node. Each node contains a value and multiple forward pointers, with the number of forward pointers determined randomly. In this example, the node has forward pointers at levels *L*[0], *L*[1], *L*[2], and *L*[3]. The pointer at level *L*[1] skips to Node *X*, the pointer at level *L*[2] skips to Node *Y* , and the pointer at level *L*[3] skips to Node *Z*. The data values maintain the order such that Data(*X*) < Data(*Y* ) < Data(*Z*)

#### Search Rules

To search for an element in a skip list, the following rules are followed:

*   **Start from the Top:** To search for an element, the process starts from the highest level and moves forward as long as the next element is less than the search value.

*   **Drop Down a Level:** If moving forward is not possible (either the next element is greater than or equal to the search value, or the end of the level is reached), the search drops down to the next lower level and continues.

*   **Reach the Target:** This process continues until the search either finds the target element or reaches level 0 and confirms the element is not present.

#### Deletion Rules

The following rules must be observed when deleting an element from a skip list:

*   **Remove from All Levels:** When deleting an element, it is removed from all levels where it appears.

*   **Update Pointers:** The forward pointers of the preceding nodes are updated to bypass the deleted node and maintain the skip list structure.

### 9.6.3 Node Structure Definition

First, we define the `SKNode` structure that contains a value and an array of forward pointers. The `forward` array stores pointers to nodes at different levels, allowing each node to participate in multiple layers of the skip list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaao_HTML.png)

### 9.6.4 Skip List Class Definition

Next, we define the `SkipList` class, which manages the nodes and provides the necessary operations for searching, insertion, and deletion. The `SkipList` class inherits from the `ISet` interface.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaap_HTML.png)

The class diagram (refer to Figure [9.22](#623387_1_En_9_Chapter.xhtml#Fig22)) provides an overview of the structure and relationships within the `SkipList` class. The `SkipList` class inherits from the `ISet` interface and is composed of multiple `SKNode` objects, each containing an array of forward pointers.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig22_HTML.jpg)

Figure 9.22

Class diagram of `SkipList` showing its inheritance from `ISet` and its composition with `SKNode`

### 9.6.5 Implementing Operations

#### Constructor and Destructor

The constructor initializes the skip list with a maximum level and probability, setting up the head node and seeding the random number generator. The destructor cleans up allocated memory by deleting the head node.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaaq_HTML.png)

#### Random Level Generation

The `randomLevel` function generates a random level for node insertion based on the specified probability. This function helps maintain the probabilistic balancing of the skip list.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaar_HTML.png)

#### Lookup Operation

Searching in a skip list involves traversing the express lanes at higher levels and dropping down to lower levels as needed. This process allows for efficient location of the target element.

The step-by-step lookup process is as follows:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig23_HTML.jpg)

Figure 9.23

Example of skip list with element lookup. The element 19 is found by traversing the levels and moving forward

1.  **Start from the Top Level:** Begin the search at the highest level of the skip list.

2.  **Traverse Forward:** Move forward in the current level as long as the next node’s value is less than the target value.

3.  **Drop Down a Level:** If moving forward is not possible, drop down to the next lower level and continue the search.

4.  **Check the Bottom Level:** Once at the bottom level, check if the current node’s forward pointer points to the target value.

▪ Example 9.9

**Lookup Operation**

Consider a skip list with levels 0 to 3 and the following elements: 1, 3, 7, 9, 12, 19, 25, 30\. Let’s go through an example where we search for an element (e.g., 19) in the existing skip list (see Figure [9.23](#623387_1_En_9_Chapter.xhtml#Fig23)). In this process, the element 19 is found by traversing the levels and moving forward, skipping unnecessary nodes.

*   **Start from the Top Level:** At level 3, the head’s `forward[3]` points to node 9, which is less than 19, so we skip to the node with value 9.

*   **Traverse Forward:** Since there is no `forward[3]` from node 9, we drop down to level 2.

*   **Drop Down a Level:** At level 2, node 9 does not have a `forward[2]` pointer, so we drop down to level 1.

*   **Traverse Forward:** At level 1, node 9’s `forward[1]` points to node 12, which is less than 19, so we skip to node 12.

*   **Drop Down a Level:** At level 1, node 12’s `forward[1]` points to node 25, which is greater than 19, so we drop down to level 0.

*   **Check the Bottom Level:** Finally, at level 0, the `forward[0]` pointer from node 12 points to node 19, confirming the target value.

In this process, the element 19 is found by traversing the levels and moving forward, skipping unnecessary nodes.

![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq18.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaas_HTML.png)

#### Insertion Operation

Inserting a new element into a skip list involves several critical steps to ensure the element is placed correctly across multiple levels, maintaining the skip list’s efficiency and order. The process also includes checks to prevent duplicate entries.

The step-by-step insertion process is as follows:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig24_HTML.jpg)

Figure 9.24

Example of skip list with element insertion. The new element 15 is added at levels 0 and 1, and the pointers are updated accordingly

1.  **Navigate to the Insert Position:** Start at the highest level and traverse the skip list to find the appropriate position for the new element at each level.

2.  **Handle Duplicate Check:** Before insertion, check if the value already exists in the skip list to prevent duplicates.

3.  **Determine the Level:** Use a random level assignment to determine the number of levels for the new node.

4.  **Insert the Node:** Insert the new node by updating the forward pointers at each level where the node should appear.

▪ Example 9.10

**Skip List Operations**

Consider a skip list with levels 0 to 3 and the following elements: 1, 3, 7, 9, 12, 19, 25, 30\. Let’s go through an example where we insert a new element (e.g., 15) into the existing skip list (see Figure [9.24](#623387_1_En_9_Chapter.xhtml#Fig24)).

1.  **Random Level Assignment:** Suppose the random level assigned to the new node with value 15 is 1.

2.  **Find Insert Position:**
    *   Start at the highest level (level 3). The head’s `forward[3]` points to node 9, which is less than 15, so we skip to the node with value 9.

    *   At level 3, there are no further forward pointers, so we drop down to level 2.

    *   At level 2, node 9 does not have a `forward[2]` pointer, so we drop down to level 1.

    *   At level 1, node 9’s `forward[1]` points to node 12, which is less than 15, so we skip to node 12.

    *   Drop down to level 0\. Node 12’s `forward[0]` points to node 19, which is greater than 15, so the correct position for 15 is between nodes 12 and 19.

3.  **Insert the Node:** Update the forward pointers at levels 0 and 1 to include the new node with value 15\. At level 1, node 12’s `forward[1]` now points to the new node 15, and node 15’s `forward[1]` points to node 25\. Similarly, at level 0, node 12’s `forward[0]` points to the new node 15, and node 15’s `forward[0]` points to node 19.

During this process, `update[i]` arrays are used to track the nodes where updates are needed for each level.

After insertion, the structure of the skip list is updated, and the forward pointers are adjusted to maintain the correct order. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq19.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaat_HTML.png)

#### Deletion Operation

Deletion in a skip list involves removing the element from all levels where it appears. This operation ensures that the skip list structure remains consistent after the element is removed.

The step-by-step deletion process is as follows:

![](images/623387_1_En_9_Chapter/623387_1_En_9_Fig25_HTML.jpg)

Figure 9.25

Example of skip list with element deletion. The element 15 is removed, and the pointers are updated accordingly

1.  **Find the Element:** Starting from the highest level, traverse the skip list to locate the node that precedes the element to be deleted at each level.

2.  **Check for Existence:** Confirm that the element exists in the skip list before proceeding with the deletion.

3.  **Update Pointers:** Adjust the forward pointers of the preceding nodes to bypass the node being deleted.

4.  **Remove the Node:** Delete the node from memory to complete the deletion process and decrease the size of the list.

▪ Example 9.11

**Deletion in a Skip List**

Consider a skip list with levels 0 to 3 and the following elements: 1, 3, 7, 9, 12, 15, 19, 21, 25, 30\. Let’s go through an example where we delete an element (e.g., 15) from the existing skip list (see Figure [9.25](#623387_1_En_9_Chapter.xhtml#Fig25)).

1.  **Find the Element:**
    *   Start at the highest level (level 3). Since the head’s `forward[3]` points to node 9, which is less than 19, move to node 9.

    *   At level 3, there are no further forward pointers, so we drop down to level 2.

    *   At level 2, node 9 does not have a `forward[2]` pointer to node 15, so drop down to level 1.

    *   At level 1, traverse through nodes 12 to find the position before 15.

    *   Finally, at level 0, locate the node immediately before 15.

2.  **Check for Existence:** Ensure that the element 15 exists in the list before proceeding.

3.  **Update Pointers:** Adjust the forward pointers at each level to bypass the node containing 15.

4.  **Remove the Node:** Delete the node from memory and update the size of the skip list.

After deletion, the structure of the skip list is updated, and the forward pointers are adjusted to maintain the correct order. ![$$\blacksquare $$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq20.png)

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaau_HTML.png)

#### Display Operation

Finally, let’s implement a function to display the contents of the skip list. This function prints each level of the skip list, showing the values contained at that level in sequence.

![](images/623387_1_En_9_Chapter/623387_1_En_9_Figaaav_HTML.png)

In this code, the `print` function prints the values at each level of the skip list, starting from the highest level down to level 0\. By iterating over the forward pointers at each level, it displays the sequence of nodes in the skip list, providing a clear visualization of its layered structure.

### 9.6.6 Performance Analysis

The performance of skip list operations is crucial for many applications. The average time complexity for insertion, deletion, and lookup operations in a skip list is ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq21.png). This efficiency is due to the random level assignment and the multiple levels that provide shortcuts, allowing for quick traversal and access.

#### Comparison with Other Data Structures

Skip lists offer several advantages over other data structures, such as balanced trees:

*   **Simplicity:** Skip lists are easier to implement and understand compared to balanced trees.

*   **Efficiency:** Skip lists offer similar average time complexity for search, insertion, and deletion operations as balanced trees.

*   **Flexibility:** Skip lists can easily handle concurrent updates and searches, making them suitable for multithreaded applications.

In conclusion, skip lists are versatile and efficient data structures that offer an alternative to balanced binary search trees. Their simplicity, combined with ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq22.png) average time complexity for common operations, makes them an attractive choice for many real-world applications. By understanding their implementation and performance characteristics, you can make better decisions when designing systems that require efficient data storage and retrieval.

**Note:**

The performance of skip lists can be fine-tuned by adjusting the maximum level and probability parameters, allowing you to optimize the structure for specific application requirements.

## 9.7 Summary

This chapter presented a comprehensive examination of specialized data structures and techniques, offering insights into their implementation and applications. We started with an introduction to heaps, exploring both Max-Heaps and Min-Heaps, and their properties. We then moved on to the implementation details, including insertion, deletion, and heapification operations, highlighting their efficiency and performance benefits.

Following heaps, we delved into maps, focusing on their structure, key-value pairs, and operations. We provided a step-by-step guide to building a map data structure in C++, using a chained hash table for collision handling. The map section emphasized the importance of efficient insertion, deletion, and lookup operations.

Next, we explored space-efficient linked lists, which minimize pointer overhead by storing multiple elements in each node. The space-efficient linked list section included a detailed explanation of the node structure, implementation of operations, and performance analysis, showcasing the advantages and trade-offs of using space-efficient linked lists.

Finally, we introduced skip lists, a probabilistic data structure that allows fast search, insertion, and deletion operations. We discussed the skip list’s layered structure and the rules governing its operation and provided a complete implementation in C++. The performance analysis section compared skip lists with other data structures, highlighting their simplicity, efficiency, and flexibility.

By the end of this chapter, readers will have a solid understanding of these specialized data structures, their implementation, and their practical applications. This knowledge will enable the design of more efficient algorithms and data management solutions in various computational scenarios.

**Problems**

**Discussion**

1.  Discuss the advantages of using skip lists over balanced binary search trees. In what scenarios might a skip list be preferred?

2.  Explain how separate chaining helps in resolving collisions in hash tables. Provide examples of real-world applications where this technique is used.

3.  Describe the process of inserting an element into a skip list. How does the random level assignment affect the performance of the skip list?

4.  Compare and contrast the use of maps and skip lists. What are the key differences in their implementations and use cases?

5.  Discuss the impact of the probability *p* in the random level assignment of skip lists. How does changing *p* affect the performance and structure of the skip list?

6.  Given a skip list with the following elements: 2, 4, 6, 8, 10, 12, 14, 16\. Illustrate the process of inserting the element 9\. Show the skip list structure before and after the insertion.

**Multiple Choice Questions**

1.  Which of the following statements about skip lists is true?
    1.  Skip lists use a single linked list to store elements.

    2.  Skip lists guarantee *O*(1) time complexity for insertion.

    3.  Skip lists are a probabilistic alternative to balanced binary search trees.

    4.  Skip lists do not support deletion operations.

2.  The time complexity of searching for an element in a skip list is:
    1.  *O*(1)

    2.  *O*(*n*)

    3.  ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq23.png)

    4.  ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq24.png)

3.  In the context of maps, which of the following is true?
    1.  Maps can only store integer keys.

    2.  Maps do not support deletion of key-value pairs.

    3.  Maps associate unique keys with values for efficient retrieval.

    4.  Maps cannot handle collisions.

4.  Which of the following best describes the role of a key in a map data structure?
    1.  It acts as a unique identifier for the associated value.

    2.  It stores the data value.

    3.  It determines the maximum size of the map.

    4.  It links to the next key-value pair in the map.

5.  What is the primary advantage of using skip lists over traditional linked lists?
    1.  Skip lists are easier to implement.

    2.  Skip lists provide faster search operations due to multiple levels.

    3.  Skip lists use less memory.

    4.  Skip lists do not require random level assignments.

6.  In a skip list, what happens when the randomly assigned level of a new node is higher than the current maximum level?
    1.  The new node is assigned to the bottom level only.

    2.  The new node is discarded.

    3.  The skip list is resized.

    4.  The maximum level of the skip list is increased to accommodate the new node.

7.  Which of the following is NOT a typical application of maps?
    1.  Storing user profiles with unique IDs

    2.  Implementing a stack data structure

    3.  Creating a phone book with names and phone numbers

    4.  Managing configurations with settings and values

8.  In a hash table, what is the primary purpose of a hash function?
    1.  To encrypt the data

    2.  To map keys to bucket indices

    3.  To sort the keys

    4.  To resize the hash table

9.  Which of the following best describes the purpose of forward pointers in a skip list node?
    1.  They store the data values.

    2.  They link nodes at different levels, allowing efficient traversal.

    3.  They determine the node’s position in the skip list.

    4.  They indicate the node’s level.

10.  What is the main reason for using separate chaining in hash tables?
    1.  To handle deletions efficiently

    2.  To manage collisions by linking all elements that hash to the same bucket

    3.  To minimize memory usage

    4.  To improve the speed of search operations

11.  How is the maximum level of a node in a skip list typically determined?
    1.  By the number of elements in the skip list

    2.  By a fixed value set during initialization

    3.  Randomly, using a geometric distribution with a fixed probability *p*

    4.  By the depth of the binary tree equivalent

12.  In a skip list, what is the expected height of the tallest node when *n* elements are inserted?
    1.  *O*(1)

    2.  ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq25.png)

    3.  *O*(*n*)

    4.  ![$$O(\sqrt {n})$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq26.png)

13.  Which of the following is the most significant disadvantage of using skip lists?
    1.  Complexity in implementation

    2.  Higher memory overhead compared to binary search trees

    3.  Slower average-case performance compared to linked lists

    4.  Requirement for external libraries

14.  When using separate chaining in a hash table, what happens to the time complexity of insertion when the load factor exceeds 1?
    1.  It remains *O*(1).

    2.  It degrades to *O*(*n*) in the worst case.

    3.  It changes to ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq27.png).

    4.  It changes to ![$$O(\sqrt {n})$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq28.png).

15.  What is the amortized time complexity of resizing a dynamic array used in a hash table during rehashing?
    1.  *O*(1)

    2.  ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq29.png)

    3.  *O*(*n*)

    4.  ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq30.png)

16.  In a skip list, if a node with a high level is removed, what is the impact on the search efficiency of the skip list?
    1.  It improves.

    2.  It remains unchanged.

    3.  It temporarily degrades until the list balances itself through insertions.

    4.  It becomes unpredictable.

17.  Which scenario could lead to the worst-case time complexity for searching in a skip list?
    1.  High variance in node levels

    2.  Extremely high probability value for level assignment

    3.  Skewed distribution of node levels causing many nodes at the lowest level

    4.  Uniform distribution of node levels

18.  What is the primary benefit of using a geometric distribution for node level assignment in skip lists?
    1.  Simplifies implementation

    2.  Ensures balance by making high levels exponentially less frequent

    3.  Maximizes space efficiency

    4.  Guarantees a fixed maximum level

19.  How does the expected number of pointers in a skip list node relate to the total number of nodes *n*?
    1.  *O*(1)

    2.  ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq31.png)

    3.  *O*(*n*)

    4.  ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq32.png)

20.  If the load factor of a hash table is kept constant by resizing, what is the amortized time complexity of insertion?
    1.  *O*(1)

    2.  ![$$O(\log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq33.png)

    3.  *O*(*n*)

    4.  ![$$O(n \log n)$$](images/623387_1_En_9_Chapter/623387_1_En_9_Chapter_TeX_IEq34.png)

21.  How does the choice of hash function affect the performance of a hash table with separate chaining?
    1.  It has no impact on performance.

    2.  A poor hash function can cause many collisions, leading to *O*(*n*) time complexity.

    3.  It affects only the space complexity.

    4.  It guarantees *O*(1) performance if designed correctly.

**Programming Problems**

1.  Implement a function in the priority queue class called `removeByData` that deletes a specified element from the priority queue, adjusting the heap as necessary to maintain order. Analyze the time complexity of your implementation and provide test cases to validate the function.

2.  Implement the `getAll` function in the `Map` class. The function should return a `DynamicArray` containing all key-value pairs in the “Map.” Consider how to efficiently traverse the internal data structure (a `ChainedHashTable`) to collect all the pairs. Discuss the time complexity of your implementation and provide test cases to validate the function.

3.  Implement a skip list with a custom probability for level assignment and analyze its performance compared to the standard probability of 0.5.

4.  Design a hash table that uses quadratic probing for collision resolution and compare its performance with separate chaining.

5.  Modify the skip list implementation to support duplicate elements and ensure efficient search, insertion, and deletion operations.

6.  Implement a multilevel hash table where each level has a different hash function and analyze its collision handling efficiency.

7.  Develop a skip list with a maximum level determined dynamically based on the number of elements and analyze its impact on performance.

8.  Implement a hash table with a custom rehashing strategy that minimizes downtime during resizing operations.

9.  Implement a hash table with separate chaining that uses balanced binary trees instead of linked lists for collision handling and compare its performance.

10.  Modify the priority queue implementation to handle elements with the same priority by maintaining their insertion order. Implement a system that tracks the insertion order using timestamps or sequence numbers, ensuring that elements with the same priority are dequeued in the order they were added.

# 10. Applications and Real-World Examples

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figa_HTML.png)

**Objective**

In this chapter, we explore real-world case studies that demonstrate the effective use of data structures in solving practical, everyday problems. Through these examples, you will gain insights into how selecting the appropriate data structure can greatly enhance performance and efficiency, offering optimized solutions tailored to specific challenges. Here’s what you will learn:

1.  **Task Scheduling System:** Discover how to build a task scheduling system that efficiently manages tasks by assigning priorities and ensuring that the most critical tasks are processed first. This case study highlights the use of priority queues and heap structures to streamline task management.

2.  **Social Network Friend Recommendations:** Explore the development of a friend recommendation system, which identifies potential friends based on mutual connections. This example demonstrates the application of graphs, maps, and priority queues to efficiently suggest new connections and enhance user engagement.

3.  **Library Management System:** Discover how to design a library management system that manages book information, borrower details, and book loans efficiently.

## 10.1 Task Scheduling System

**Problem Description**

In this case study, we need to design a task scheduling system for a software development team. The system should manage tasks, assign priorities, and ensure that high-priority tasks are addressed first. The system should support adding new tasks, removing completed tasks, retrieving the highest priority task, and clearing all tasks (Figure [10.1](#623387_1_En_10_Chapter.xhtml#Fig1)).

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig1_HTML.jpg)

Figure 10.1

A cartoon representation of the task scheduling process, showcasing how tasks are prioritized and processed in the system for efficient management

**Challenges**

Designing such a system involves several challenges:

*   **Priority Management:** Ensuring that high-priority tasks are always addressed first

*   **Efficient Task Management:** Quickly adding, removing, and accessing tasks

*   **Scalability:** Handling a large number of tasks efficiently

### 10.1.1 Solution and Analysis

The solution involves designing a task scheduling system that efficiently manages operations such as adding new tasks, removing completed tasks, and fetching the highest-priority task. This requires using data structures that provide fast access, insertion, and deletion capabilities.

**Data Structures Used**

The task scheduling system is centered around the use of a **heap (priority queue)**. Implemented as a binary heap, the priority queue efficiently manages tasks according to their priority, allowing for fast insertion (![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq1.png)) and extraction of the highest priority task (![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq2.png)). Figure [10.2](#623387_1_En_10_Chapter.xhtml#Fig2) illustrates the Max-Heap structure, where each node contains a `Task` object, and the task with the highest priority is always placed at the root.

Using a priority queue is ideal for task management as it dynamically maintains task order, ensuring efficient retrieval of the next task to be processed. Compared to other structures

*   **Array:** An array requires *O*(*n*) time for insertion and *O*(*n*) time to find the highest-priority task, making it inefficient for frequent access and updates.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig2_HTML.jpg)

    Figure 10.2

    Priority queue representation using a Max-Heap structure. Each node contains a `Task` object with task details and priority, where tasks are arranged such that the highest priority task is at the root

*   **Linked List:** A linked list, whether sorted or unsorted, also suffers from high insertion (*O*(*n*)) and search times, similar to arrays, making it unsuitable for real-time priority handling.

*   **Map:** A map can store tasks with their priority as keys, but efficiently retrieving the highest-priority task in a sorted manner still requires additional overhead and does not provide the same level of performance as a priority queue.

The choice of a priority queue balances complexity and speed, optimizing both task addition and retrieval and making it the preferred data structure for managing tasks where priority handling is essential.

**Class Design**

The task scheduling system is built around two primary classes:

*   **Task:** Encapsulates the information of each task, such as task ID, description, and priority

*   **TaskManager:** Manages the tasks, including adding, removing, and fetching tasks based on priority using the Map and PriorityQueue

Additionally, we include the **TaskHandlerApp** class to provide an interactive interface for users to interact with the `TaskManager`. This class includes methods for displaying menus, handling user input, and performing task management operations.

### 10.1.2 Implementation

Let us discuss how the different components of the task scheduling system can be implemented.

**Task Class**

The `Task` class encapsulates the details of each task, including its ID, description, and priority level. The class also overloads the `==` and `<<` operators to facilitate task comparison and output.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaa_HTML.png)

**TaskManager Class**

The `TaskManager` class is responsible for managing tasks within the system. It handles operations such as adding, removing, and fetching tasks using a `PriorityQueue`.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaab_HTML.png)

### 10.1.3 Method Implementations

**Adding a Task**

The `addTask` function inserts the task into the `taskQueue`, ensuring prioritized processing.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaac_HTML.png)

**Removing a Task**

The `removeTask` function removes a task by its ID and then rebuilds the priority queue to ensure that the queue remains correctly ordered.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaad_HTML.png)

Rebuilding the priority queue is necessary because the heap property (which ensures that the highest priority task is always at the root) can be disrupted when tasks are removed by their IDs. Unlike simple deletion, which occurs at the root, removing a specific element in a heap requires adjusting the entire structure to maintain the heap properties.

The process of rebuilding the queue has a time complexity of ![$$O(n \log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq3.png), where *n* is the number of tasks in the queue. This is because each task must be reinserted into a new heap after identifying which task to exclude. This approach, while straightforward, is not optimal due to its reliance on sequential processing and reinsertion.

#### Fetching the Highest-Priority Task

The `getNextTask` function retrieves the highest-priority task without removing it from the queue.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaae_HTML.png)

**Other Utility Methods**

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaf_HTML.png)

**TaskHandlerApp Class**

The `TaskHandlerApp` class provides a simple menu-driven interface for users to interact with the task management system.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaag_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaah_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaai_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaj_HTML.png)

### 10.1.4 Example Scenario

**Scenario 1: Basic Task Management with** **TaskManager**

Consider a scenario where the system manages the following tasks:

*   Tasks: Task1 (ID: 1, Description: Complete homework, Priority: 5), Task2 (ID: 2, Description: Buy groceries, Priority: 10), Task3 (ID: 3, Description: Call plumber, Priority: 4)

In this scenario, Task2 is the highest-priority task, so it should be fetched and processed first.

▪ Example 10.1

**Scenario 1:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq4.png)

*   **Step 1:** Add tasks Task1, Task2, and Task3 to the system.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaak_HTML.png)

*   **Step 2:** Fetch the highest-priority task (Task2).

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaal_HTML.png)

*   **Step 3:** Complete the highest-priority task (Task2).

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaam_HTML.png)

*   **Step 4:** Fetch the next highest-priority task (Task1).

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaan_HTML.png)

    **Expected Console Output:**

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaao_HTML.png)

**Scenario 2: Running the** **TaskHandlerApp**

In this scenario, the `TaskHandlerApp` is used to interact with the task scheduling system through a menu-driven interface.

▪ Example 10.2

**Scenario 2:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq5.png)

*   **Step 1:** Run the `TaskHandlerApp` and select options from the menu.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaap_HTML.png)

*   **Step 2:** Use the menu to add, remove, view, complete, and clear tasks as described in the previous scenario.

### 10.1.5 Performance Analysis

The primary data structure used in the current task scheduling system is a priority queue implemented as a binary heap. This structure is complemented by additional simple data structures for managing tasks:

*   **Priority Queue (Heap-Based):** The `PriorityQueue` is implemented using a binary heap, which dynamically manages tasks based on their priority. This data structure is essential for ensuring that the highest-priority task is always accessible at the root of the heap.
    *   **Complexity:** Insertion and deletion operations (pop) are ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq6.png), where *n* is the number of tasks in the queue. Accessing the highest-priority task (peek) is *O*(1).

*   **Dynamic Array:** Used internally within the priority queue to store tasks as heap elements. This structure supports efficient resizing and access operations.
    *   **Complexity:** Insertion and access are *O*(1) on average, but resizing the array during capacity expansion is *O*(*n*).

**Analysis of Key Operations**

The performance of the main operations in the `TaskManager` class is closely tied to the efficiency of the priority queue and its underlying heap structure:

*   **Adding a Task:** Involves inserting a new task into the priority queue
    *   **Complexity:** ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq7.png), ensuring quick insertion while maintaining the heap property that keeps the highest-priority task at the root

*   **Removing a Task:** Involves removing a specific task by its ID, requiring the entire priority queue to be rebuilt to maintain heap properties
    *   **Complexity:** ![$$O(n \log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq8.png), as each task must be reinserted into a new heap after removing the specified task. This process is the most time-consuming operation in the system and can be **optimized**.

*   **Fetching the Highest-Priority Task:** Retrieves the task at the root of the priority queue without removing it
    *   **Complexity:** *O*(1), allowing instant access to the next task that needs attention

### 10.1.6 Optimization

Improving the performance of the task scheduling system involves revising the design and implementation of key functions within the `TaskManager` class. Below, we discuss several strategies for optimizing task handling, particularly focusing on improving task removal efficiency.

**Using a Map for Efficient Removal**

One major inefficiency in the current design is the complexity of removing tasks from the priority queue, which requires rebuilding the queue to maintain heap properties. This can be optimized using a `Map` (or hash map) to track the positions of tasks within the priority queue.

*   **Direct Access:** Introducing a map to track task IDs and their positions within the heap can allow direct access and removal without rebuilding the entire queue. This approach reduces the time complexity of removal from ![$$O(n \log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq9.png) to ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq10.png), as it eliminates the need to reinsert every task.

*   **Efficient Deletion:** Once the task’s position is found using the map, it can be swapped with the last element in the heap and removed, followed by re-heapifying to restore the priority order. This reduces the task removal complexity to ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq11.png), a significant improvement over the current ![$$O(n \log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq12.png).

*   **Complexity Impact:** This optimization balances the map’s constant time access *O*(1) with the heap’s logarithmic adjustments ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq13.png), providing a much faster solution for task deletions without fully rebuilding the queue.

**Optimizing Task Addition and Retrieval**

Further improvements can be made to enhance overall performance:

*   **Lazy Deletion:** Instead of immediately rebuilding the queue upon task removal, a lazy deletion strategy can mark tasks as removed without adjusting the heap immediately. Only when necessary (e.g., during retrieval), the queue is cleaned up, saving processing time during frequent deletions.

*   **Balanced Use of Data Structures:** Combining the strengths of different data structures – such as using a sorted map to track priority or a balanced tree structure – can improve both the insertion and retrieval times under different scenarios.

## 10.2 Social Network Friend Recommendations

**Problem Description**

A social network requires a system to recommend friends to users based on mutual connections (Figure [10.3](#623387_1_En_10_Chapter.xhtml#Fig3)). The objective is to identify mutual friends efficiently and suggest new connections to enhance user engagement.

**Challenges**

Designing such a system involves several challenges:

*   **Large Network Size:** The social network may consist of millions of users and connections, necessitating efficient data handling.

*   **Efficient Friend Recommendations:** Quickly finding and suggesting friends based on mutual connections.

*   **Scalability:** Handling a growing number of users and connections efficiently.

### 10.2.1 Solution and Analysis

To solve this problem, we need to design a friend recommendation system that efficiently handles various operations, such as finding mutual friends and suggesting new connections.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig3_HTML.jpg)

Figure 10.3

Social network friend recommendations: a visual representation of a social network where nodes represent users and edges represent friendships. The system aims to recommend friends based on the analysis of mutual connections

**Data Structures Used**

The system uses the following data structures to address the challenges, as illustrated in Figure [10.4](#623387_1_En_10_Chapter.xhtml#Fig4):

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig4_HTML.jpg)

Figure 10.4

An integrated view of the friend recommendation system showing the use of a Map for storing user details, a Graph (Adjacency List) to represent user connections, and a Priority Queue to rank friend recommendations based on mutual connections

*   **Graph (Adjacency List):** Represents the social network, where nodes are users and edges signify friendships

*   **Map:** Stores user details, enabling quick access to user information by user ID

*   **Dynamic Array:** Manages dynamic collections of user recommendations efficiently

*   **Priority Queue:** Ranks potential friend recommendations based on the number of mutual connections, ensuring that the most relevant suggestions are prioritized

**Class Design**

The friend recommendation system is built around two primary classes:

*   **User:** Encapsulates user information such as user ID and name

*   **FriendManager:** Manages users and their relationships, including adding users, establishing friendships, and recommending friends based on mutual connections using the Map and GraphAdjList

Additionally, the **FriendsHandlerApp** class provides an interactive interface, allowing users to interact with the `FriendManager`. This class includes methods for displaying menus, handling user input, and executing friend recommendation operations.

### 10.2.2 Implementation

Below is an overview of the implementation of the different components of the friend recommendation system.

**User Class**

The `User` class encapsulates the details of each user, including the user ID and name. It includes necessary constructors, getter methods, and overloaded operators for equality and output.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaq_HTML.png)

**FriendManager Class**

The `FriendManager` class manages users and their relationships within the system. It handles operations such as adding users, establishing friendships, and generating friend recommendations based on mutual connections.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaar_HTML.png)

### 10.2.3 Method Implementations

**Adding a User**

The `addUser` method adds a new user to the system and ensures that the user’s information is stored in the `userMap`.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaas_HTML.png)

**Adding a Friendship**

The `addFriendship` method establishes a bidirectional friendship between two users by adding edges in both directions within the graph.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaat_HTML.png)

**Recommending Friends**

The `recommendFriends` function suggests friends based on mutual connections using a priority queue to rank potential friends. The function works as follows:

1.  **Check User Existence:** The function begins by verifying whether the user exists in the system. If the user does not exist, it immediately returns an empty list of recommendations.

2.  **Retrieve Direct Friends:** It fetches the direct friends of the user using the `outEdges` function, which returns all vertices directly connected to the user.

3.  **Count Mutual Friends:** For each direct friend, the function retrieves their friends (i.e., friends of friends) and counts how often each friend appears, excluding the user and their direct friends from this count.

4.  **Priority Queue for Sorting:** The mutual friends are sorted using a priority queue, where the number of mutual connections determines the priority. Friends with higher mutual counts are considered stronger recommendations.

5.  **Return Recommendations:** The final list of recommended friends is extracted from the priority queue, ensuring that friends are ordered by the number of mutual connections.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaau_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaav_HTML.png)

**Get Recommendations**

The `getRecommendations` function retrieves and displays friend recommendations for a specific user.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaw_HTML.png)

**Other Utility Methods**

The utility methods in the `FriendManager` class facilitate additional operations like displaying user relationships, validating user existence, and managing user information.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaax_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaay_HTML.png)

**FriendsHandlerApp Class**

The `FriendsHandlerApp` class provides a menu-driven interface for users to interact with the system, facilitating user input and executing friend recommendation operations.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaz_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaa_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaab_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaac_HTML.png)

### 10.2.4 Example Scenario

Consider a scenario where the system manages the following users and friendships:

*   Users: User1 (ID: 1, Name: ”Alice”), User2 (ID: 2, Name: ”Bob”), User3 (ID: 3, Name: ”Charlie”), User4 (ID: 4, Name: ”Diana”)

*   Friendships: (1, 2), (1, 3), (2, 3), (3, 4)

**Scenario 1: Basic Friend Recommendation with** **FriendManager**

In this scenario, the system recommends friends based on mutual connections.

▪ Example 10.3

**Scenario 1:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq14.png)

*   **Step 1:** Add users to the system.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaad_HTML.png)

*   **Step 2:** Establish friendships.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaae_HTML.png)

*   **Step 3:** Recommend friends for a user (User 1).

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaf_HTML.png)

*   **Expected Console Output:**

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaag_HTML.png)

This example demonstrates how the system efficiently manages users and recommends friends using mutual connections. It ensures scalability and performance for large networks.

**Scenario 2: Running the** **FriendsHandlerApp**

In this scenario, the `FriendsHandlerApp` is used to interact with the friend recommendation system through a menu-driven interface.

▪ Example 10.4

**Scenario 2:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq15.png)

*   **Step 1:** Run the `FriendsHandlerApp` and select options from the menu.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaah_HTML.png)

*   **Step 2:** Use the menu to add users, add friendships, display users and relationships, and get friend recommendations as described in the previous scenario.

This scenario illustrates how `FriendsHandlerApp` provides an intuitive interface for managing a social network, allowing users to interact with the system without needing to understand the underlying code.

### 10.2.5 Performance Analysis

The main data structures used in the current implementation include a map, a graph with adjacency lists, dynamic arrays, and a priority queue. Each plays a vital role in the system’s overall performance:

*   **Map (Hash Map):** The `Map` efficiently manages user information by storing user data indexed by user IDs.
    *   **Complexity:** Average time for insertion, deletion, and access is *O*(1); however, it can degrade to *O*(*n*) in the worst case due to hash collisions.

*   **Graph (Adjacency List):** The `GraphAdjList` models the social network, with nodes representing users and edges representing friendships.
    *   **Complexity:** Adding a vertex: *O*(1); adding an edge: *O*(1); retrieving edges: *O*(*V* + *E*), where *V*  is the number of vertices and *E* is the number of edges.

*   **Dynamic Array:** Used for storing collections of users, recommendations, and friends, providing flexible and dynamic data handling.
    *   **Complexity:** Average insertion and access: *O*(1); resizing upon exceeding capacity: worst-case *O*(*n*).

*   **Priority Queue (Heap-Based):** Ranks friend recommendations by the number of mutual connections, utilizing a heap to efficiently manage priorities.
    *   **Complexity:** Insertion: ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq16.png); deletion (pop): ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq17.png); peek: *O*(1).

**Analysis of Key Operations**

The performance of the main operations in the `FriendManager` class is influenced by the underlying data structures:

*   **Adding a User:** Involves adding the user to the map and a vertex in the graph. Complexity: *O*(1) for both operations, making it highly efficient and scalable for large networks.

*   **Adding a Friendship:** Involves checking user existence and adding edges in both directions in the graph. Complexity: Checking existence is *O*(1), and adding edges is *O*(1), resulting in a highly efficient overall complexity.

*   **Recommending Friends:** Involves retrieving direct friends, counting mutual friends, and using a priority queue to rank recommendations. Complexity: Retrieving friends *O*(*V* + *E*); counting mutual friends *O*(*k* × *m*), where *k* is the number of direct friends and *m* is the average number of friends per direct friend; and ranking with priority queue ![$$O(n \log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq18.png), where *n* is the number of potential friends.

### 10.2.6 Optimization

Improving the friend recommendation system’s performance requires refining the design and implementation of key functions within the `FriendManager` class. Below, we outline strategies to optimize data access and friend ranking.

**Using Efficient Data Structures for Friend Management**

The current system utilizes maps, dynamic arrays, and a priority queue to manage user data and recommend friends. However, there are opportunities to further optimize these operations by integrating more advanced data structures:

*   **Balanced Trees for Faster Access:** Replacing the map with a balanced tree structure, such as AVL Tree, can enhance lookup, insertion, and deletion times. Balanced trees offer consistent ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq19.png) access time, improving worst-case performance compared to hash maps, which can degrade to *O*(*n*) under certain conditions.

*   **Skip Lists for Efficient Friend Recommendations:** Incorporating skip lists can improve the performance of mutual friend counting and sorting tasks. Skip lists offer ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq20.png) for search, insertion, and deletion, similar to balanced trees but simpler to maintain in dynamic environments. This structure enhances performance in managing growing and frequently updated datasets.

**Prioritizing Friend Recommendations with Optimized Priority Queues**

The `PriorityQueue` plays a critical role in ranking friend recommendations based on mutual connections. Optimizing this component can significantly boost the recommendation process.

*   **Optimized Heap Operations:** Using a d-ary heap (where each node has *d* children) reduces heap height, enhancing insertion and deletion from ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq21.png) to *O*(log[*d*]*n*) for *d* > 2. This structural change improves efficiency in handling large datasets compared to the binary heap currently used.

These optimization strategies ensure that the friend recommendation system remains robust and efficient, even as the size and complexity of the social network grow.

## 10.3 Library Management System

**Problem Description**

Design a library management system that manages book information, borrower details, and book loans (Figure [10.5](#623387_1_En_10_Chapter.xhtml#Fig5)). The system should efficiently handle book searches, issue/return transactions, and borrower queries, ensuring smooth and organized operations within the library.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig5_HTML.jpg)

Figure 10.5

A conceptual illustration of a library management system

**Challenges**

Designing such a system involves several challenges:

*   **Book Management:** Ensuring efficient storage, search, and retrieval of book information

*   **Borrower Management:** Quickly accessing borrower details and loan history

*   **Transaction Management:** Efficiently processing book issue and return transactions

### 10.3.1 Solution and Analysis

To solve these challenges, we need to design a library management system that effectively manages book and borrower data while processing transactions smoothly.

**Data Structures Used**

The system employs various data structures to handle different aspects of library management efficiently:

*   **Map:** Manages book and borrower details, providing quick access and updates based on unique identifiers like book IDs and borrower IDs.

*   **Queue:** Handles transaction requests, ensuring books are issued and returned in the correct order, particularly useful during peak times.

*   **Priority Queue:** Manages overdue books and borrowers by prioritizing transactions based on due dates, ensuring overdue items are handled promptly.

*   **Dynamic Array:** Manages borrower loan history, offering dynamic and flexible storage for all current and past loans. Dynamic arrays provide quick access to loan records and efficient resizing capabilities when more loans are added.

**Class Design**

The library management system is structured around three main classes:

*   **Book:** Encapsulates information about each book, including book ID, title, author, and availability status

*   **Borrower:** Manages borrower details such as borrower ID, name, and loan history using a dynamic array for efficient storage and access

*   **LibraryManager:** Oversees book inventory, borrower data, and handles transactions like issuing and returning books using a combination of maps, priority queues, and dynamic arrays.

Additionally, the **LibraryHandlerApp** class offers an interactive interface for library staff to manage the system. It includes methods for displaying menus, handling input, and executing book and borrower operations.

### 10.3.2 Implementation

Below is an overview of the implementation of the different components of the library management system.

**Book Class**

The `Book` class encapsulates the details of each book, including its ID, title, author, and availability status. It includes constructors, getter methods, and overloaded operators for equality and output.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaai_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaj_HTML.png)

**Borrower Class**

The `Borrower` class manages information about each borrower, including their ID, name, and loan history, which is stored using a `DynamicArray` to allow efficient management of the borrower’s loan records.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaak_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaal_HTML.png)

**LibraryManager Class**

The `LibraryManager` class oversees all book and borrower operations within the library, including managing inventory, handling loans, and updating borrower information.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaam_HTML.png)

### 10.3.3 Method Implementations

**Adding a Book**

The `addBook` method adds a new book to the library’s inventory and updates the system accordingly.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaan_HTML.png)

**Issuing a Book**

The `issueBook` function handles the process of issuing a book to a borrower, updating the availability status of the book and the borrower’s loan history.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaao_HTML.png)

**Returning a Book**

The `returnBook` function processes the return of a book, updating both the book’s status and the borrower’s loan history.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaap_HTML.png)

**Handling Overdue Books**

The `addOverdueBook` and `handleMostOverdueBook` functions manage overdue books by adding them to a priority queue and processing the most overdue book based on priority.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaq_HTML.png)

**Other Utility Methods**

The utility methods within the `LibraryManager` class provide additional operations, including displaying all books, borrowers, and handling overdue items.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaar_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaas_HTML.png)

**LibraryHandlerApp Class**

The `LibraryHandlerApp` class provides a user-friendly interface for library staff to manage the system, perform transactions, and handle book and borrower records.

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaat_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaau_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaav_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaw_HTML.png)

![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaax_HTML.png)

### 10.3.4 Example Scenario

Consider a scenario where the system manages the following books and borrowers:

*   Books: ”1984” (ID: 1), ”To Kill a Mockingbird” (ID: 2), ”The Great Gatsby” (ID: 3)

*   Borrowers: John (ID: 1), Mary (ID: 2), Alice (ID: 3)

**Scenario 1: Basic Library Management with** **LibraryManager**

In this scenario, the system handles book additions, borrower registration, and the process of issuing and returning books.

▪ Example 10.5

**Scenario 1:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq22.png)

*   **Step 1:** Add books to the system.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaay_HTML.png)

*   **Step 2:** Register borrowers.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaaz_HTML.png)

*   **Step 3:** Issue a book to a borrower.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaaba_HTML.png)

*   **Step 4:** Return a book.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaabb_HTML.png)

*   **Expected Console Output:**

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaabc_HTML.png)

This example demonstrates how the library management system effectively handles book management, borrower interactions, and transactions, ensuring an organized and efficient library operation.

**Scenario 2: Running the** **LibraryHandlerApp**

In this scenario, the `LibraryHandlerApp` is used to interact with the library management system through a menu-driven interface.

▪ Example 10.6

**Scenario 2:** ![$$\blacksquare $$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq23.png)

*   **Step 1:** Run the `LibraryHandlerApp` and select options from the menu.

    ![](images/623387_1_En_10_Chapter/623387_1_En_10_Figaabd_HTML.png)

*   **Step 2:** Use the menu to add books, register borrowers, issue/return books, and view inventory as described in the previous scenario.

This scenario illustrates how the `LibraryHandlerApp` provides an easy-to-use interface for managing a library, making the system accessible to users who may not be familiar with the underlying code.

### 10.3.5 Performance Analysis

The library management system leverages various data structures to efficiently manage books, borrowers, and transactions. Each data structure is critical to the system’s performance:

*   **Map:** The `Map` stores book and borrower details, providing fast access and updates based on unique identifiers such as book IDs and borrower IDs.
    *   **Complexity:** Average time for insertion, deletion, and access is *O*(1); however, it can degrade to *O*(*n*) in the worst case due to hash collisions.

*   **Dynamic Array:** Used for managing collections like borrower loan histories and book listings, providing flexible and efficient data handling.
    *   **Complexity:** Average insertion and access time is *O*(1), with resizing upon capacity being the worst-case *O*(*n*).

*   **Priority Queue (Heap-Based):** Manages overdue books, prioritizing based on due dates to ensure prompt handling of late returns.
    *   **Complexity:** Insertion: ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq24.png); deletion (pop): ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq25.png); peek: *O*(1).

**Analysis of Key Operations**

The performance of main operations in the `LibraryManager` class is influenced by the efficiency of the underlying data structures:

*   **Adding a Book or Borrower:** Involves adding entries to the map, providing a fast and efficient *O*(1) complexity on average, making the system scalable for large libraries.

*   **Issuing a Book:** This operation checks the availability of the book and updates both the book’s status and the borrower’s loan history. Checking and updating both entities are *O*(1) complexity, allowing quick processing of transactions.

*   **Returning a Book:** Similar to issuing, this operation updates the book’s status and removes it from the borrower’s loan history. Both operations are executed in *O*(1) time.

*   **Handling Overdue Books:** Involves adding books to a priority queue based on overdue status and retrieving the most overdue book. Insertion and retrieval both have a complexity of ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq26.png), which efficiently prioritizes transactions.

### 10.3.6 Optimization

To further enhance the performance of the library management system, it is essential to optimize data handling, minimize processing times, and ensure scalability. Below are strategies for refining the key functions in the `LibraryManager` class.

**Using Efficient Data Structures for Library Operations**

While the current system effectively uses maps, dynamic arrays, and a priority queue, there is potential for further optimization by incorporating more advanced data structures:

*   **Balanced Trees for Book and Borrower Management:** Replacing the map with balanced tree structures like AVL Trees can provide ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq27.png) access, insertion, and deletion times. This approach ensures consistent performance, particularly under high-load conditions that might degrade hash map performance.

*   **Enhanced Borrower Loan Tracking with Skip Lists:** Implementing skip lists for managing borrower loan histories can improve search, insertion, and deletion times, maintaining ![$$O(\log n)$$](images/623387_1_En_10_Chapter/623387_1_En_10_Chapter_TeX_IEq28.png) complexity while being more straightforward to handle dynamically compared to balanced trees.

## 10.4 Summary

In this chapter, we took a deep dive into the practical applications of various data structures through real-world case studies. Each case study highlighted the importance of selecting the appropriate data structure to solve specific computational problems efficiently. By examining these examples, you have seen firsthand how different data structures can be used to optimize performance and ensure effective data management.

## 10.5 Book Summary

This book has provided you with a thorough introduction to data structures and their applications in solving real-world computational problems. We started with fundamental data structures, such as arrays, linked lists, stacks, and queues, and progressively delved into more complex structures, such as trees, heaps, graphs, and hash tables. Each chapter was designed to build a solid understanding of the theoretical concepts followed by practical implementations in C++.

By the end of this book, you will have a comprehensive understanding of data structures, their implementation in C++, and their practical applications. This knowledge will enable you to design efficient algorithms and systems, making informed decisions about data structure selection and usage in your projects.

Your journey through this book has equipped you with the skills to tackle a wide range of computational problems. Whether you’re optimizing performance, managing large volumes of data, or ensuring real-time processing, you now have the tools and insights to succeed. Keep experimenting, keep learning, and continue to explore the fascinating world of data structures.

**Problems**

**Programming Problems**

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig7_HTML.jpg)

Figure 10.7

Scrambler ride reservation

![](images/623387_1_En_10_Chapter/623387_1_En_10_Fig6_HTML.jpg)

Figure 10.6

Scrambler ride reservation

1.  **Scrambler Ride Reservation System**

    You are tasked with designing a reservation system for a Scrambler ride at an amusement park (Figure [10.6](#623387_1_En_10_Chapter.xhtml#Fig6)). The Scrambler ride consists of *N* arms, each with *K* chairs, for a total of *N* × *K* chairs (see Figure [10.7](#623387_1_En_10_Chapter.xhtml#Fig7) ). Your system must ensure that reservations for chairs are balanced across all arms of the ride to maintain its operational stability. The system must handle reservations, cancelations, and check for ride availability efficiently.
    1.  **Data Structure Selection**
        1.  What data structure would you use to manage the *N* × *K* chairs and why?

        2.  How would you ensure that reservations are balanced across all arms?

    2.  **Implementation**
        1.  Write a class definition for the Scrambler ride reservation system. Include methods for reserving a chair, canceling a reservation, and checking availability.

        2.  Implement the method `reserveChair()` to add a reservation to a chair, ensuring even distribution across the arms.

    3.  **Class Design**
        1.  Design a class `ScramblerRide` that includes properties for the number of arms, number of chairs per arm, and methods for managing reservations.

        2.  Explain how your class design ensures operational stability of the ride.

    4.  **Testing**
        1.  Write test cases to validate the functionality of your reservation system.

        2.  How would you test for edge cases such as all chairs being reserved or attempting to cancel a nonexistent reservation?

2.  **Online Examination System**

    Create an online examination system that manages exam schedules, question banks, and student submissions. The system should handle exam creation, question randomization, and automated grading.
    1.  **Data Structure Selection**
        1.  What data structure would you use to manage the question bank and why?

        2.  How would you handle the randomization of questions for each exam?

    2.  **Implementation**
        1.  Write a class definition for the online examination system. Include methods for creating exams, randomizing questions, and grading submissions.

        2.  Implement the method `createExam()` that selects a random subset of questions from the question bank.

    3.  **Class Design**
        1.  Design a class `OnlineExamSystem` that includes properties for exam schedules, question bank, and student submissions.

        2.  Explain how your class design ensures efficient management of exams and submissions.

    4.  **Testing**
        1.  Write test cases to validate the functionality of your examination system.

        2.  How would you test the system’s ability to handle multiple exams and large numbers of submissions?

3.  **Airline Reservation System**

    Create an airline reservation system that manages flight schedules, bookings, and passenger information. The system should handle booking requests efficiently and provide quick updates on flight availability.
    1.  **Data Structure Selection**
        1.  What data structure would you use to manage flight schedules and bookings, and why?

        2.  How would you handle efficient search and updates of flight availability?

    2.  **Implementation**
        1.  Write a class definition for the airline reservation system. Include methods for booking a flight, canceling a booking, and checking flight availability.

        2.  Implement the method `bookFlight()` to add a booking for a flight, ensuring quick updates to availability.

    3.  **Class Design**
        1.  Design a class `AirlineReservationSystem` that includes properties for flight schedules, bookings, and passenger information.

        2.  Explain how your class design ensures efficient management of bookings and availability.

    4.  **Testing**
        1.  Write test cases to validate the functionality of your reservation system.

        2.  How would you test the system’s ability to handle multiple bookings and flight cancelations?

4.  **Real-World Case Study: Ecommerce Inventory Management**

    Create an inventory management system for an ecommerce platform. The system should track product availability, manage orders, and handle restocking efficiently.
    1.  **Data Structure Selection**
        1.  What data structure would you use to manage the inventory of millions of products and why?

        2.  How would you handle frequent updates and quick access for users?

    2.  **Implementation**
        1.  Write a class definition for the ecommerce inventory management system. Include methods for adding products, updating product information, and searching for products.

        2.  Implement the method `addProduct()` to add a new product to the inventory.

    3.  **Class Design**
        1.  Design a class `EcommerceInventory` that includes properties for product information, inventory levels, and search functionality.

        2.  Explain how your class design ensures efficient management of a large and dynamic inventory.

    4.  **Testing**
        1.  Write test cases to validate the functionality of your inventory management system.

        2.  How would you test the system’s ability to handle a large number of products and frequent updates?

Index A Abstraction................................................16 Accessing array......................................................44 double-linked list...............................................................89 linked list......................................................................78 space-efficient..........................................................284 Adaptability.............................................41, 130 Algorithm analysis....................8 efficiency space9 time9 time, running time9 evaluation............9 lower bounds9 optimality9 performance10 growth orders......................9, 10 average-case10 best-case10 worst-case10 Algorithms...........................................2, 6 programming *vs*. problems ........................................................6 types of problems.................................................................8 combinatorial logic8 geometrical computation8 graph theory8 numerical analysis8 searching8 sorting8 string manipulation8 Appending dynamic array....................................................................46 Array...........................................................34, 90, 313 advantages........................................40 dynamically allocated arrays .............................................................35 fixed capacity.................................................................40 heap-based..............................................................37 limitations......................................................40, 41, 132 resizable ................................................................41 stack-based....................................................37 stack *vs*. heap..............................................................36 static arrays......................................................34 Array-based queue.....................................................103 Array-based stack................................................100 Associative arrays272 B Best practices linked lists.............................................92 templates ............................................20 Binary search tree (BST) .................................................................179 deletion ...........................................................183 find max...............................................................185 find min....................................................................185 insertion...............................................................180 searching.......................................................181 Binary trees...................................................................166 arrays..................................................................168 complete...............................................................167 depth .............................................................171, 172 destruction.............................................................173 full.....................................................................166 height......................................................171, 173 linked lists....................................................................170 perfect.................................................................167 properties..............................................................166 representation..........................................................168 size ...............................................................171, 172 traversal.........................................................174 types166 C Choosing data structures array ..................................40, 121 graph .............................................................243, 244 linked-list ..................................................93, 121 Classes `AVLTree`...............................................................196 `BinaryHeap`.......................................................253, 264 `BinarySearchTree`.....................................................186 `BinaryTree`............................................................171 `BinaryTreeArray`......................................................169 `BTreeNode`.............................................................170 `ChainedHashTable`.....................................................147 `DequeArray`............................................................115 `DequeLL`...............................................................119 `DLList`..................................................................81 `DNode`...................................................................80 `DynamicArray`...........................................................42 `GraphAdjList`.....................................................227, 242 `GraphAdjMatrix`.......................................................218 `IGraph`.................................................................213 `LinearHashTable`......................................................150 `ListNode`..............................................................281 `Map`....................................................................275 `Node`....................................................................63 `Pair`...................................................................273 `PQNode`.................................................................268 `PriorityQueue`........................................................269 `QueueArray`............................................................105 `QueueLL`...............................................................113 `SEList`.................................................................282 `SinglyLL`...............................................................64 `SinglyLLTailed`........................................................71 `SkipList`..............................................................297 `SKNode`.................................................................296 `StackArray`............................................................101 `StackLL`...............................................................103 `Vertex`...........................................................227 Code reusability ................................................19 Cohesion and coupling................................16 Comparison algorithms *vs.* data structure.................................................................3 graph.............................................................243 hash table..............................................................146, 158 space-efficient............................................280 tree traversal methods.................................................179 Compile-time polymorphism...........................................................19 Consistency.............................................................16 Constant-time..........................................................40, 41 D Data access....................................................130 Data structures...........................................................2, 3, 5 composite.........................................5, 6 linear6 non-linear6 generic..................................................................19 interfaces................................................................21 primitive.................................................................5 Deque..................................................................114 advantages.....................................................120 circular increment......................................................115 circular representation..........................................................115 dequeue.......................................................121 dequeue front..........................................................114 dequeue rear....................................................................114 empty..................................................................115 enqueue.......................................................121 enqueue front..........................................................114 enqueue rear....................................................................114 front .............................................................114 front index ..................................................................115 full.....................................................................115 insert ...........................................................121 linked list-based ..............................................................119 performance ...........................................................121 rear...............................................................114 rear index ..................................................................115 remove .........................................................121 Design flexibility........................................................19 Design patterns.........................................................16 Design strategies.................................................................7 Dictionaries.....................................................272 Direct addressing......................................................132 Double hashing .......................................................146 Dummy node...........................................................80 Dynamic arrays...................................................................41 advantages..............................................................41 limitations...................................................41 resize rules47 E Efficient memory usage...............................................41 Encapsulation ...................................................16 Enums `HeapType`.......264 Example binary search tree insertion180 searching181 chaining........................................................141 double hashing .............................144 graphs adjacency matrix225 hash functions........................................134–136, 138, 139 hashing usage...............................................131 heaps deletion257 heapify260 insertion255 max-heap251 min-heap253 removing259 heap sort..........................................................262 key-value pairs.............................................................273 linear probing................................................................143 map ...................................................................278 probing......................................................141 quadratic probing...................................................144 singly-linked list...................................64 skip lists insertion301 lookup299 removal303 traversal in-order178 level-order179 post-order178 pre-order178 F First In, First Out (FIFO) ...........................103, 239 Functions `add`.............................................26, 149, 155, 256, 276, 302 `addEdge`...........................................................222, 232 `addVertex`........................................................220, 229 `balanceTree`...........................................................198 `BFS`....................................................................239 `buildHeap`.............................................................260 `clear`...........................................23, 26, 30, 79, 90, 173, 283 `compare`...............................................................265 `contains`.................................................26, 149, 155, 300 `deleteAVL`.............................................................200 `deleteNode`............................................................183 `deleteRoot`............................................................257 `deleteSubTree`........................................................173 `depth`..............................................................30, 172 `dequeue`...............................................................109 `dequeueFront`.....................................................117, 118 `dequeueRear`...........................................................118 `DFS`...............................................................237, 241 `DFSUtil`...............................................................237 `edgeCount`........................................................223, 233 `enqueue`...............................................................109 `enqueueFront`.....................................................117, 118 `enqueueRear`...........................................................118 `find`...............................................................30, 182 `findMax`...............................................................185 `findMin`...............................................................185 `get`.................................................23, 44, 78, 89, 277, 285 `getBalance`............................................................197 `getDegree`.............................................................217 `getInDegree`...........................................................235 `getOutDegree`.........................................................235 `getRoot`.................................................................30 `getSize`....................................................23, 26, 30, 172 `hasEdge`...........................................................223, 232 `heapify`...............................................................260 `heapifyDown`.................................................257, 263, 265 `heapifyUp`........................................................256, 265 `heapSort`..............................................................262 `height`.............................................................30, 173 `inEdges`...........................................................224, 234 `indexOf`............................................................23, 286 `inOrderTraversal`.....................................................176 `insert`........................................................30, 180, 199 `insertAVL`.............................................................199 `insertAt`.......................................23, 45, 49, 76, 86, 110, 287 `insertNode`............................................................180 `isConnected`...........................................................240 `isEmpty`.........................................................23, 26, 30 `jumpTo`..................................................................85 `leftRightRotate`......................................................195 `leftRotate`............................................................193 `levelOrderTraversal`.................................................177 `operator[]`.............................................23, 45, 78, 89, 285 `optimizedHeapifyDown`................................................263 `outEdges`.........................................................224, 234 `pathExists`............................................................241 `peek`...................................................................261 `pop`....................................................................271 `popBack`.............................................23, 47, 69, 75, 83, 292 `popFront`................................................23, 47, 69, 84, 292 `postOrderTraversal`..................................................176 `preOrderTraversal`...................................................176 `print`............................23, 26, 79, 89, 196, 223, 233, 278283, 305 `printSubLists`........................................................283 `pushBack`........................................23, 46, 47, 67, 73, 82, 291 `pushFront`..............................................23, 47, 66, 84, 291 `randomLevel`...........................................................298 `remove`.............................26, 30, 150, 156, 183, 200, 259, 276304 `removeAt`.......................................23, 46, 49, 77, 88, 111, 290 `removeEdge`.......................................................222, 232 `removeVertex`.....................................................221, 230 `resize`........................................................48, 108, 157 `rightLeftRotate`......................................................195 `rightRotate`...........................................................194 `searchNode`............................................................182 `set`.........................................................23, 45, 89, 285 `topBack`............................................................23, 292 `topFront`...........................................................23, 292 `traverse`...............................................................30 `updateHeight`............................................197 `vertexCount`217 G Generic programming.................................................19 Graphs......................................................208 adjacency list..........................................................227 adjacency matrix.................................................................217 applications............................................................211 bfs.....................................................................239 bipartiteness...........................................................209 connectedness..........................................................209 connectivity............................................................240 cycle...................................................................209 definition ..............................................................208 degree........................................................209, 217, 224 density.................................................................210 dfs.....................................................................236 edges....................................................209, 236 incidence matrix.................................................................236 interface ...............................................................213 path ..............................................................209, 241 performance ...........................................................243 planarity...............................................................209 representation....................................................212 space complexity.............................................................243 terminology.......................................................209 time complexity.........................243 traversal bfs238 depth-first236 *vs.* trees...................................................................212 types ..................................................................209 vertices.........................................................209 weight209 H Hash functions......................................................133 collisions...............................................139 compound data types ..................................................................138 criteria ...........................................................139 data types ..................................................................135 deterministic.............................................139 floating point numbers ......................................................137 minimal collisions...............................................................139 multiplicative..................................................133 random values..................................................................139 strings.........................................................135 uniform distribution............................................................139 usage ..................................................................133 Hashing..........................................................130 Hash table...................................................................130 applications............................................................131 chaining..................................................140, 273 add149 advantages145 analysis145 disadvantages145 lookup149 remove150 comparison.....................................................146 double hashing..........................................................144 linear probing.................150 add155 lookup154 remove156 resize157 load factor.............................................................146 open addressing .............................................................141 performance.......................................................144, 158 probing...........................145 linear142 quadratic144 variants142 resize ..................................................................158 Heapification...........................................................255 Heaps ...........................................................250 batch insertions.......................................................264 binary heaps..................................................................253 customization.....................................................264, 266 deletion................................................................257 heapify...........................................................260 heap sort....................................................................262 insertion...............................................................255 Max-Heap .............................................................251 Min-Heap.........................................................251, 252 optimization...........................................................263 peek...................................................................261 performance ...........................................................263 properties..............................................................251 remove................................................259 time complexity263 I Implementation array-based queue ......................105 array-based stack .............................................................101 AVL trees.....................................................196 binary search tree.............................................................186 binary trees......................................................169 traversal175 deque....................................................115 doubly-linked list.......................................................82 dynamic array42 graphs adjacency list227 adjacency matrix218 bfs239 dfs237 hash table..................147 chaining147 linear probing150 linked list-based deque.................................................119 linked list-based queue.................................................113 linked list-based stack ..........................................................103 priority queue.............................................................267 skip lists ..........................................................297 Insertion array....................................................................39 chaining .................................................149 doubly-linked list.............................................................85 dynamic array .............................................................45 linear probing .........................................................155 linked list......................................................................76 queue..................................................................110 Interface................................................................16 benefits..................16 definition `IList`22 `ISet`25 `ITree`29 dynamic array....................................................................42 graphs.................................................................213 implementation.............................................20 interface *vs*. implementation.............................................17 pure virtual functions................................................................18 standardization..................................................20 virtual functions................................................18 Interoperability16 K Key-value pairs......................................................272 L Last In, First Out (LIFO)...............................100, 236 Linear probing.........................................................146 Linked list .............................................................58, 90, 313 advantages........................................90 circular doubly-linked list..................................................................80, 93 disadvantages.............................................91 doubly-linked list .......................80, 93 anatomy80 dummy node80 traversing89 limitations................................................132 singly-linked list..........................63, 92 anatomy63 without tail64 with tail71 space-efficient....................................279, 282 performance293 tail......................................................................73 traversing...............................................................79 Lists...........................................................21 interface21 M Map .......................................................272, 313 add operation......................................................276 deletion operation ..............................................................276 display.................................................................277 implementation ........................................................273 keys....................................................................272 list-based.......................................................132 lookup operation ..............................................................277 performance ...........................................................279 structure...............................................................273 values................................................272 Memory dynamic allocation...............................................................41 heap.............................................................34, 35, 63 stack....................................................34, 35, 63 Memory management..................................................62 linked list79 N Node definition......................................................281 O Object-oriented programming ..................................16 Open addressing..................................................141 Operations array....................................................................44 deque...............................................117, 120 doubly-linked list......................................................................82 heaps..........................................................255 priority queues.................................................................269 queue.....................................................109 singly-linked list.................................................................66 skip lists......................................................297 Optimization copy......................................................48 doubly-linked lists........................................................85, 92 dynamic arrays ............................................................48 heaps263 P Performance analysis array..........................37 arrays *vs*. linked lists...........................................................90, 130 AVL trees.....................................................201 binary search tree....................................................................186 deque..................................................................121 graph.............................................................243 hash table...................................................................144 heaps ...........................................................263 linked lists.....................................................................91 map...........................................................279 priority queues.................................................................271 queue.............................................................121 skip lists...............................................305 space-efficient linked list.....................................................................293 stack...................................................................121 Pointer..............................................................34, 58 arrays...................................................................36 complexity.................................................280 heap-based arrays............................................................36 linked lists..............................................................63 linked objects..................................................................60 next.....................................................................92 objects..............................................................58, 60 previous ....................................................92 stack-based arrays...................................................................36 tail.............................................................91 Priority queues.................................................................267 add....................................................................270 peek...................................................................271 performance ...........................................................271 pop...............................................................271 time complexity ....................................................271 Probing141 Q Quadratic probing...................................................146 Queue .................................................................103 array-based................................................103 array-based deque..................................................................115 circular ................................................................104 dequeue......................................................103, 104, 121 double-ended...........................................................114 empty..................................................................104 enqueue......................................................103, 104, 121 front.....................................................103, 104, 107–109 full.....................................................................104 insert ...........................................................121 linked list-based ..............................................................113 performance ...........................................................121 rear .....................................................103, 104, 107, 108 remove...........................................................121 resize107 R Removal array........................................................39 chaining .................................................150 doubly-linked list.............................................................85 dynamic array .............................................................45 linear probing .........................................................156 linked list......................................................................76 queue......................................................110 Reusability16 S Sets..................................................................24 interface...................................................25 Singly-linked list.................................................................63 Skip lists....................................................................294 comparison ............................................................305 deletion...........................................................296, 303 display.................................................................305 insertion ..........................................................295, 300 introduction ...........................................................294 levels......................................................294, 295 lookup operation ..............................................................299 node..............................................................294, 296 performance...................................................305 random level ...................................................................298 rules...................................................................294 search..................................................................296 structure .....................................................294 Software design.................................................16 Space complexity graphs............................................................243 hash function ..........................................................133 hash table..............................................................145, 146 heaps..................................................................263 space-efficient.....................................................280, 293 Stack ..................................................................100 array-based......................................................100 linked list-based ..............................................................102 performance ...........................................................121 pop...............................................................100, 121 push..........................................................100, 121 top100 T Templates...................................................19 interface design..............................................................20 type abstraction..............................................................19 Testability.............................................17 Time complexity array...........................................................40, 91 AVL trees ..................................................201 balanced binary trees.....................................................187 binary search tree....................................................................186 deque..................................................................121 graphs ............................243 hash table chaining145 probing145 heaps ...........................................................263 linked list..............................................................91 priority queues.................................................................271 queueu.................................................................121 space-efficient..........................................................293 stack...................................121 Trade-offs space-efficient linked list...........................................................293 Traversal breadth-first .......................................174 level-order174, 177 depth-first.....174 in-order174, 176 post-order174, 176 pre-order174, 175 level-order .............................................................174 Trees ..............................................................26 AVL trees...................................................................190 balanced191 balance factor197 balancing198 deletion200 height197 implementation196 insertion199 introduction190 operations197 performance analysis201 properties190 rotations191 unbalanced191 balanced binary trees...................................187 skewed188 sparse188 balanced trees.............................................................27 binary166 binary search trees .........28, 179 operations180 properties180 binary trees....................................................................27 interface...................................................28 rotations left rotation191 left-right rotation194 right-left rotation195 right rotation193 self-balancing ..........................................................188 structure ......................................................27 depth27 edge27 height27 internal node27 leaf27 node27 root27 subtree27 terminology.............................................................27 types...........................................27 unbalanced binary trees187