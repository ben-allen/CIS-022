# CIS022 Final Project, Part 1: A Turing Machine in C++

**Due:** Monday, December 14, 11:59 PM

## Overview

For the Turing machine homework, you wrote machines and ran them in our simulator: <https://ben-allen.github.io/CIS-022/tools/turing-machine.html>. Now you'll write the simulator yourself, in C++.

Your program reads a machine from a text file, in the same format you used to turn in the homework. It puts numbers on the tape, runs the machine, and prints the same message the web simulator prints when it halts. When something goes wrong, such as a missing rule, a typo in the file, or a machine that never stops, your program **throws an exception** and reports the problem clearly instead of crashing.

In the last part, you'll use your simulator to do something the web page can't: try **every** 3-state machine to find the one that leaves the most 1s on the tape. That's homework problem 7, solved by brute force.

This project and the containers project (which goes out Tuesday) take the place of a final exam.

**By the end you should be able to:**

- Use a `map` to store data whose keys you can't predict ahead of time
- Read and check a file whose format you've defined
- Use `throw` to report errors, and `try`/`catch` to handle them in one place
- Tell the difference between something that's *normal* (a machine halting) and something that's *wrong* (a machine with no rule for where it is)
- Use a program to search a space of possibilities too big to search by hand

## How the machine works

These are the same rules as the web simulator:

- The tape is a row of squares that goes on forever in both directions. Every square holds a 0 or a 1. A blank tape is all 0s.
- The machine has a **head** that sits on one square, and a **state** number. It starts in state 1. State 0 means **halt**.
- Each state has two rules: one for when the head is reading a 0, and one for when it's reading a 1.
- A rule like `1R2` means: **write** a 1, **move** one square right, then **go to** state 2. The order is always write, move, change state. Each rule followed counts as one **step**.
- A rule can be blank (written `-`) if that case should never happen. If the machine ever needs a blank rule, something has gone wrong.

**Numbers** are written the way we wrote them in class: that many 1s in a row, with the head on the leftmost 1. When the tape starts with more than one number, there's a single 0 between them. So `4 2` starts like this, with the head on square 0:

```text
[1] 1 1 1 0 1 1
```

## The machine file

A machine file has one line per state, in order, starting at state 1. Each line has the state number and a colon, then the rule for reading 0, then the rule for reading 1. This is the first machine from class:

```text
1: 1R2 1L2
2: 1L1 1L0
```

Blank lines are fine and should be skipped.

## Starter code

The `public:` section of the class is given to you. Don't change it: I'll test your code by calling exactly these functions. The `private:` section is yours to design, with one requirement: **the tape must be a `map<int, int>`** from square number to symbol. That way the head can walk as far as it likes in either direction, including to negative squares, and you only store the squares the machine has actually visited.

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <map>
#include <stdexcept>

using namespace std;

struct Rule {
    bool exists;  // false for a blank rule, written "-"
    int write;    // 0 or 1
    int move;     // -1 for left, +1 for right
    int next;     // the state to go to; 0 means halt
};

class TuringMachine {
public:
    void load(string filename);              // Part 1
    void addState(Rule readsZero, Rule readsOne);
    void writeNumbers(vector<int> numbers);  // Part 1

    void step();                             // Part 2
    int run(int stepLimit);
    bool halted() const;
    int countOnes() const;
    string tapeString() const;
    string haltMessage() const;

private:
    // Your design goes here. The tape must be a map<int, int>.
};
```

`addState()` adds one more state to the end of the machine's rule table. `load()` will call it once per line of the file, and in Part 4 you'll call it yourself to build machines without any file at all.

## Part 1: Reading a machine

Write `load()`, `addState()` and `writeNumbers()`.

**`load(filename)`** opens the file and reads it one line at a time with `getline()`. For each line that isn't blank:

1. Split it into three pieces: the label (`1:`), the rule for reading 0, and the rule for reading 1. An `istringstream` makes this easy:

   ```cpp
   istringstream in(line);
   string label, readsZero, readsOne;
   in >> label >> readsZero >> readsOne;
   ```

2. Turn each rule's text into a `Rule`. You'll want a helper function for this, such as `Rule parseRule(string text)`. The text `1R2` becomes `{true, 1, +1, 2}`. The text `-` becomes a rule whose `exists` is `false`.
3. Call `addState()` with the two rules.

**`writeNumbers(numbers)`** writes the numbers onto the tape starting at square 0, with one 0 between them, and leaves the head on square 0. A blank tape is just an empty `vector`.

For this part, you can assume every file is written correctly. Part 3 handles the ones that aren't.

## Part 2: Running it

Write the rest of the public functions.

| Function | What it does |
| --- | --- |
| `step()` | Follows one rule: read the head's square, write, move, change state. Adds 1 to the step count. |
| `run(stepLimit)` | Calls `step()` until the machine halts. Returns the number of steps. (The limit is for Part 3; you can ignore it for now.) |
| `halted()` | `true` once the machine is in state 0. |
| `countOnes()` | How many 1s are on the tape. |
| `tapeString()` | The tape as text, with the head's square in brackets. See below. |
| `haltMessage()` | The same message the web simulator shows when a machine halts. See below. |

**Reading the head's square:** `tape[head]` is exactly the right tool here. If the machine has never visited that square, `[]` creates it with the value 0, which is just what a blank square should be. (This is the "`[]` adds missing keys" behavior from class, and here you want it.)

**`tapeString()`** shows every square from the leftmost 1 to the rightmost 1, separated by spaces. If the head is outside that stretch, extend it to include the head. Put the head's square in brackets. If the tape is all 0s, it's just the head's square: `[0]`.

**`haltMessage()`** starts with `Halted after N steps.` (or `1 step.`), then says one of these:

| The tape... | Message ends with |
| --- | --- |
| is all 0s | `The tape is blank.` |
| has one block of 1s, and the head is on the first 1 | `The tape holds N, a well-formed number.` |
| has one block of 1s, but the head is somewhere else | `The tape has N ones on it, but it isn't a well-formed number (the head isn't on the first 1).` |
| has 1s in more than one block | `The tape has N ones on it, but it isn't a well-formed number (the 1s aren't all in one block).` |

If N is 1, write `1 one`, not `1 ones`.

**Your `main()`** asks for the file name and the numbers, then runs the machine. Use `getline()` for both, so a blank answer to the second question means a blank tape:

```cpp
int main() {
    string filename, line;
    cout << "Machine file: ";
    getline(cin, filename);
    cout << "Numbers on the tape: ";
    getline(cin, line);

    // Turn line into a vector<int>, load the machine, write the numbers,
    // print "Start: " and the tape, run it, print "End:   " and the tape,
    // then print the halt message.
}
```

**Check your work.** Save the first machine from class as `first.txt`, and the doubler from homework problem 4 as `doubler.txt`:

```text
1: 0R0 0R2
2: 0R3 1R2
3: 1R4 1R3
4: 1L5 -
5: 0L6 1L5
6: 0R1 1L6
```

Then make `stay.txt`, a machine that takes one step left and halts:

```text
1: 1L0 1L0
```

Your program should match these exactly. What you type is shown after each question.

```text
$ ./turing
Machine file: first.txt
Numbers on the tape:
Start: [0]
End:   [1] 1 1 1
Halted after 6 steps. The tape holds 4, a well-formed number.

$ ./turing
Machine file: doubler.txt
Numbers on the tape: 3
Start: [1] 1 1
End:   [1] 1 1 1 1 1
Halted after 40 steps. The tape holds 6, a well-formed number.

$ ./turing
Machine file: doubler.txt
Numbers on the tape: 0
Start: [0]
End:   [0]
Halted after 1 step. The tape is blank.

$ ./turing
Machine file: stay.txt
Numbers on the tape: 2
Start: [1] 1
End:   [0] 1 1
Halted after 1 step. The tape has 2 ones on it, but it isn't a well-formed number (the head isn't on the first 1).

$ ./turing
Machine file: stay.txt
Numbers on the tape: 4 2
Start: [1] 1 1 1 0 1 1
End:   [0] 1 1 1 1 0 1 1
Halted after 1 step. The tape has 6 ones on it, but it isn't a well-formed number (the 1s aren't all in one block).
```

Then try your own machines from the homework. Your program and the web simulator should always agree.

## Part 3: When things go wrong

So far, your program trusts that everything is fine. Now make it check, and **throw an exception** for each of these problems. Use the exception types from class:

- `invalid_argument` for **bad input**: something in the file, or something the user typed, doesn't make sense.
- `runtime_error` for **problems while running**: the input looked fine, but something went wrong anyway.

| Problem | Where to check | Throw | Message |
| --- | --- | --- | --- |
| The file won't open | `load()` | `runtime_error` | `Could not open nosuch.txt.` |
| A line isn't a label and two rules | `load()` | `invalid_argument` | `The line for state 2 should look like "2: 1R2 1L0".` |
| A rule isn't `-` or a symbol, `L`/`R` and a number | your `parseRule()` | `invalid_argument` | `The rule for state 1 reading 1 is "1X2". Rules look like 1R2: a symbol, L or R, and a state.` |
| A rule goes to a state that doesn't exist | `load()`, after reading every line | `invalid_argument` | `The rule for state 2 reading 1 goes to state 3, but the table only has 2 states.` |
| A number on the tape isn't a number | `main()` | `invalid_argument` | `"two" is not a number.` |
| A number on the tape is negative | `writeNumbers()` | `invalid_argument` | `Numbers can't be negative.` |
| The machine needs a blank rule | `step()` | `runtime_error` | `There is no rule for state 2 reading 1.` |
| The machine runs past the step limit | `run()` | `runtime_error` | `Still running after 10000 steps.` |

A few notes:

- **Why check for missing states after reading every line?** Because a rule in state 1 is allowed to go to state 5 before you've read state 5's line.
- **For the "not a number" check,** `stoi()` already throws an `invalid_argument` when it can't read a number, but its message is just `stoi`. Catch it, and throw a new `invalid_argument` with a better message.
- **Halting is not an error.** Going to state 0 is how a machine finishes normally. Don't throw for it.
- **The step limit:** in `main()`, call `run(10000)`. Some machines never halt, and without a limit, your program would never stop either.

Catch everything **in one place, in `main()`**, with two `catch` blocks:

- For an `invalid_argument`, print `Bad input: ` and then the message.
- For any other exception, print `Error: ` and then the message. You can catch every other kind with `catch (const exception& e)`. (We'll see on Tuesday why that works.)

Either way, `main()` should then `return 1;`.

**Check your work.** Make one small file for each problem. For example, `blank.txt` uses a blank rule:

```text
1: 1R2 1L2
2: 1L1 -
```

```text
$ ./turing
Machine file: blank.txt
Numbers on the tape: 1
Start: [1]
Error: There is no rule for state 2 reading 1.

$ ./turing
Machine file: first.txt
Numbers on the tape: two
Bad input: "two" is not a number.

$ ./turing
Machine file: nosuch.txt
Numbers on the tape:
Error: Could not open nosuch.txt.
```

Write your own test files for the other five problems in the table. Copy each one's exact message as you test it. For the step limit, this machine never halts:

```text
1: 1R1 1R1
```

## Part 4: The search

For homework problem 7, you looked for the 3-state machine that leaves the most 1s on a blank tape and then halts. You couldn't prove your answer was the best, because there are too many machines to try by hand. Your program can try all of them.

Every rule is one of 16 choices: write 0 or 1, move L or R, and go to state 0, 1, 2 or 3. A 3-state machine has 6 rules, so there are 16<sup>6</sup> = 16,777,216 machines. That's a lot for a person, but not for a computer.

Write a function, separate from your class:

```cpp
void search(int states);
```

For 3 states, it should:

1. Make a `vector<Rule>` of the 16 choices.
2. Loop over every combination of 6 choices. (One way: count `n` from 0 to 16<sup>6</sup> − 1, and treat `n` as a 6-digit number in base 16. Each digit picks one rule. `n % 16` is the last digit, and `n / 16` removes it.)
3. For each combination, build a fresh `TuringMachine` with `addState()`, and run it on a blank tape with a step limit of **25**. Wrap the run in a `try`/`catch`: a machine that hits the limit throws, and you just move on to the next one.
4. Keep track of how many machines halted, and which one left the most 1s.
5. Print the totals and the winning machine, in the same format as the machine files.

**Why is 25 steps enough?** In the 1960s, Tibor Radó and Shen Lin proved that every 3-state machine that halts does so within 21 steps. So a 3-state machine that's still running after 25 steps will never halt.

**Check your work.** First make your search work for **2** states, where you already know the answer. With 2 states, each rule has 2 × 2 × 3 = 12 choices (it can go to state 0, 1 or 2), so there are 12<sup>4</sup> = 20,736 machines. Your output should start like this:

```text
Tried 20736 machines. 9784 halted.
Most 1s: 4
```

Four machines tie for the most 1s, and which one your program prints depends on the order it tries them in. One of the four is the first machine from class.

For 3 states, the first line should be:

```text
Tried 16777216 machines. 7571840 halted.
```

The rest is up to your program. How does its answer compare to the one you found for homework problem 7?

The search takes a little while: about 20 seconds with `g++ -O2`, and maybe a few minutes without `-O2`. If it's taking much longer than that, check that each machine stops at the step limit.

Your `search()` should work for any number of states, but don't try 4: there are 25 billion 4-state machines. (Allen Brady settled 4 states in 1983. The 5-state answer wasn't proved until 2024.)

## Part 5: Explain your design

Answer each question in a few sentences, in a comment at the top of your file. Write the answers yourself, in your own words. Per the syllabus, if you used LLM-generated code anywhere, mark it with a comment and explain in your own words how it works.

1. Why is a `map<int, int>` a better tape than a `vector<int>`? What would you have to do differently with a vector when the head moves left of square 0?
2. Which of your functions throw exceptions, and where are they caught? Why is it better to catch them all in `main()` than in the functions where the problems are found?
3. Why does a machine that goes to state 0 *not* throw an exception, while a machine that reaches a blank rule does?
4. In Part 4, the step limit isn't an error at all: it's how you skip machines that never halt. Is it still right to use an exception for it there? Argue for one side.

## Submitting

Submit one file, `turing.cpp`, that contains:

- [ ] Your `TuringMachine` class with every member function implemented
- [ ] Your `parseRule()` helper and your `search()` function
- [ ] A `main()` that runs a machine from a file, as in Parts 2 and 3. Leave a commented-out call to `search(3)` at the top of `main()` so I can run it.
- [ ] Your Part 5 answers, in a comment at the top

Make sure it compiles with no warnings before you submit.

## Grading

| Part | Points |
| --- | --- |
| Part 1: Reading a machine and writing numbers | 4 |
| Part 2: Running it, `tapeString()` and `haltMessage()` | 6 |
| Part 3: All eight errors thrown and caught, with the right messages | 6 |
| Part 4: The search | 4 |
| Part 5: Explain your design | 3 |
| Style: names, indentation, comments, `private` used well | 2 |
| **Total** | **25** |

A program that doesn't compile can earn at most half credit.
