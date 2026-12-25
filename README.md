# g01a — The Quiz

Build a terminal quiz game using `tci_printf` as the rendering engine — prize
ladder, three lifelines, fifteen questions, one million pounds.

---

## Follow my journey

Clone this repo and start your practice directory with its copy of `libtci`:

```bash
cd ~
git clone https://github.com/thecodingidiot-com/g01a-the-quiz.git
mkdir g01a-practice
cp -r g01a-the-quiz/solution/libtci g01a-practice/
```

Work through the chapter's implementation pages, building the game one layer
at a time. When you reach the final page, run the tester from your practice
directory:

```bash
cd ~/g01a-practice
cp libtci/libtci.a libtci/libtciutil.a .
bash ~/g01a-the-quiz/test.sh
```

---

## Follow your journey

The game loads questions from a plain text file, draws 15 at random, and runs
them as a prize-ladder quiz. The full project brief is in the chapter's
**Self** tab.

**Source files:**

| File        | Contents                                                       |
| ----------- | -------------------------------------------------------------- |
| `main.c`    | argument check, load, shuffle, game loop, free                 |
| `load.c`    | `load_questions()`, `free_questions()`                         |
| `display.c` | `display_ladder()`, `display_question()`, `display_audience()`, exit screens |
| `game.c`    | `game_loop()`, `read_input()`, `handle_lifeline()`             |

**Build:**

```bash
# Start from your c03 working directory (contains libtci.a and libtciutil.a)
cp -r ~/c03-practice ~/g01a-practice
cd ~/g01a-practice
# Add game.h, main.c, load.c, display.c, and game.c
make re
./game ../fixtures/questions.txt
```

The `solution/` directory contains the complete reference implementation
alongside a 30-question bank. The `fixtures/` directory contains the 15-question
file used by the tester.

---

## What the tester checks

The game tests run in this order:

1. **Full win** — correct answers to all 15 questions; expects the win screen.
2. **Early loss** — wrong answer on question 3 (before the first safe level);
   expects `£0`.
3. **50:50 lifeline** — uses the 50:50 lifeline on question 8, then answers
   correctly through to the win screen.
4. **Walk away** — walks at question 11 after passing the £32,000 safe level;
   expects `£32,000` as the banked amount.
5. **Safe levels** — a wrong answer at question 5 leaves `£0`, at question 7
   `£1,000`.
6. **Input** — a bare Enter is ignored, and the game stops when the input ends.
7. **Bad files** — a file that is not a question file, and lines with too few
   fields, are refused without a crash.

The tester uses `fixtures/test-questions.txt` — 15 questions where option A is
always correct, so results are deterministic regardless of shuffle order.

---

## License

[MIT License](LICENSE)
