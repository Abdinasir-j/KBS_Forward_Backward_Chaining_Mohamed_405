# Course KBS
**Author:** Abdinasir
**ID:** 405

## Problem Description
This Knowledge-Based System (KBS) determines student eligibility for university courses based on prerequisites and GPA requirements. It utilizes both Forward and Backward chaining inference engines.

## Knowledge Base
### Facts
- **Student Profile:** Name, GPA, and a set of completed courses.
- **Representation:** Facts are stored in Python `sets` for efficient lookup.

### Rules
1. IF (Programming I AND Mathematics I) THEN Data Structures
2. IF (Data Structures AND Computer Organization) THEN Algorithms
3. IF (Programming I AND Statistics) THEN Machine Learning Basics
4. IF (GPA < 2.5) THEN Restricted (Not eligible for advanced courses)
5. IF (Algorithms AND GPA >= 3.0) THEN Advanced AI

## Implementation Detail
- **Forward Chaining:** Iterates through the rule base and updates the student's eligibility facts until no new conclusions can be drawn.
- **Backward Chaining:** Uses a recursive approach to verify if a specific goal can be derived from the available initial facts and rules.

## How to Run
1. Ensure Python 3.x is installed.
2. Run the script: `python main.py`