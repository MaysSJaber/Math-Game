An interactive command-line Math Quiz application that challenges users with dynamic arithmetic questions. The game features multiple difficulty levels, various operations, and real-time feedback.

🌟 Features
Customizable Experience: Choose the number of questions, difficulty level, and operation type.

Dynamic Difficulty: Three pre-set levels (Easy, Med, Hard) plus a Mix mode for a varied challenge.

Operation Modes: Support for Addition, Subtraction, Multiplication, Division, and a Mix mode.

Interactive UI: * Visual feedback using screen colors (Green for correct, Red for wrong).

Audio alerts for incorrect answers.

Structured final report showing your performance.

Smart Quiz Engine: Randomly generates questions based on the selected criteria using seeded randomization.

🛠️ Concepts Applied
Advanced Data Structures: Extensively used structs (stQuestion, stQuizz) to manage complex game states.

Enums for Readability: Managed game states and types using enum for cleaner, more maintainable code.

Modular Architecture: The game is broken down into small, reusable functions (Input handling, Logic, UI, Randomization).

Randomization Logic: Implemented dynamic question generation with srand() and rand().

System Integration: Utilized system() calls for screen management (cls) and visual enhancements (color).

📊 How to Play
Enter the number of questions you want to tackle.

Select your difficulty level (1-4).

Select the operation type (1-5).

Solve the math problems and get instant feedback!

View your final scorecard to see if you passed.
