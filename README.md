# Problem-solving Lecture Quizzes · C++

C++ quiz material organized by lecture, covering introductory output and problem-solving practice.

## Browse the quizzes

- [First quiz · Lecture 2](Quizes/FirstQuizLecture2.cpp)
- [Second quiz · Lecture 3](Quizes/SceondQuizLecture3.cpp)
- [Third quiz · Lecture 4](Quizes/ThirdQuizLecture4.cpp)
- [Fifth quiz · Lecture 6](Quizes/FifthQuizLecture6.cpp)

The folder is intentionally spelled `Quizes` in the repository.

## Use the material

```bash
git clone https://github.com/omarsaidkamel/Problem-Solving-Code.git
cd Problem-Solving-Code
```

Use a C++ compiler such as GCC/Clang and an editor. Some files contain multiple independent questions and multiple `main()` functions; they are lecture notes, not ready-to-build application translation units. For example, the first quiz includes more than one `main()` and missing statement terminators.

Copy one selected exercise into a separate `solution.cpp`, complete/correct it, then compile your own solution:

```bash
g++ -std=c++17 -Wall -Wextra solution.cpp -o solution
./solution
```

For the output exercises, compare your result with the pattern or sentence in the question comment. No single command builds the complete archive.
