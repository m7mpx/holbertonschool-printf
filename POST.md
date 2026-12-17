# Evaluating an AI Code Reviewer on a printf Implementation in C

*Holberton School, AI-Assisted Code Reviewer (printf) project. My focus area was format string parsing.*

## Introduction

`printf` is one of the most used functions in C. It takes a format string and a variable number of arguments, writes the formatted result to standard output and returns the number of bytes written, or a negative value if an error occurs. In the Holberton School printf project, my teammate and I implemented a smaller version of it called `_printf`, which uses the `write` system call for output and the `va_arg` macro from `stdarg.h` to read its arguments.

The code is split into three files. `main.h` contains the prototypes, `_printf.c` contains `_printf` and its helper functions `handle_format`, `print_string` and `print_unknown`, and `print_number.c` contains `print_number`. The implementation supports the `c`, `s`, `%`, `d` and `i` conversions only. I reviewed the code exactly as we submitted it, without changing anything.

`_printf` reads the format string one character at a time and passes each position to `handle_format`. Ordinary characters are printed directly. When `handle_format` finds a `%`, it checks the next character, reads the matching argument, prints it, advances the index and returns the number of characters printed.

For this project I gave the code to Claude and asked for a review. I did not accept its comments as they were. Whenever it made a claim that could be tested, I compiled the code with GCC on Linux and checked it myself.

## Focus area

I picked **format string parsing and specifier resolution**, which in our code basically means `handle_format`: how it reads the format string and what happens when it finds a specifier it knows, or one it doesn't.

The format string decides everything else. It tells `_printf` how many arguments to read and what type each one is, so if the parsing goes wrong once, every argument after that point can be wrong too. A real printf specifier is also more than one letter. It can have flags, a width, a precision and a length modifier before the letter, like `%08ld` or `%.3s`. Our version doesn't support any of that, and I honestly didn't know what it would do with them, which is why I wanted to look.

## AI prompt

I used one prompt, with the three files pasted under it. Here it is exactly as I sent it, minus the code:

> You are acting as a code reviewer for a systems programming course. Below is a complete C implementation of the printf function (three files: main.h, _printf.c and print_number.c) and the compile command from its README: gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c. Please review it and give feedback on five things: code structure and readability, logical correctness, memory safety and low-level concerns, edge cases and undefined behavior, and efficiency and architectural decisions. Treat every claim as something a skeptical reader will check, and say clearly when you are not sure. Do not rewrite the code, do not optimize it and do not fix anything automatically. Give review comments only.

I put in the line about saying when it's not sure on purpose. A reviewer who sounds just as confident about everything doesn't help me decide what to check first.

## Summary of AI feedback

For my focus area, most of the feedback was about `handle_format`. Claude said it does the parsing and the printing in the same place, in one long `else if` chain. It also said that a `%` at the very end of the format string makes `_printf` return -1 after it has already printed the text before it. On unknown specifiers it called our fallback "sensible", and it mentioned that something like `%5d` gets printed as plain text.

It commented on things outside my area too. The biggest one was that our code probably only works because `va_list` is an array type on x86-64 (more on that later). It said the compiler can't check our arguments against the format string, and that we never check what `write` returns. Then a few smaller things: one `write` call per character is slow, the `-Wno-format` flag in our compile command hides warnings, and there are no memory leaks because we never use `malloc`.

## Critical evaluation

### What I found when I tested it

I wrote 17 format strings and ran each one through `_printf` and through the real `printf`, comparing the output and the return value. Everything that only used `c`, `s`, `%`, `d` and `i` matched. I also compiled with `-fsanitize=address,undefined` and tried the three cases I was most worried about, an empty string, a single `%` and `%%`. Neither sanitizer complained.

Anything else came out as text. `%5d` printed as `%5d`, and so did `%05d`, `%+d`, `%.3s` and `%10s`, and the same with `%ld`, `%hd`, `%x`, `%u` and `%o`. That's 12 of my 17 tests not matching printf. I don't really count it as a bug, because the README says which specifiers we support and those aren't on the list.

The actual bug is what happens when an unsupported specifier comes before a supported one. `_printf` prints the unknown specifier as text but never calls `va_arg` for it, so its argument is still sitting in the list and the next specifier takes it. This was the first test that showed it:

```c
_printf("%x %d %d\n", 255, 7, 9); /* mine:   %x 255 7 */
printf("%x %d %d\n", 255, 7, 9);  /* printf: ff 7 9    */
```

The 255 meant for `%x` ended up in the first `%d`, and the 9 never got printed. The second test was worse:

```c
_printf("%s=%ld %s\n", "a", 5L, "b");
```

This one crashed with a segmentation fault. `%ld` is unsupported, so the second `%s` got the 5 and tried to read a string at address 5. Valgrind showed the invalid read inside `print_string`.

The AI did get the structure right. `handle_format` has five `else if` branches, and every branch gets its own argument, prints it and moves the index on its own. If someone adds a sixth specifier and forgets to move the index in that branch, that's a new bug, and nothing in the design would catch it.

### Classifying the AI's feedback

| Category | AI comment | My verdict |
|---|---|---|
| **Correct and useful** | `va_list` passed to helpers that call `va_arg` | Correct. The C standard says the caller's `va_list` is indeterminate after that. It works on my x86-64 laptop, but that's the only machine I tried, so I can't say it is safe elsewhere. |
| **Correct and useful** | The compiler can't check arguments against the format string | Correct. I passed a `long` to `%d` and GCC said nothing until I added `__attribute__((format(printf, 1, 2)))` to the prototype. |
| **Correct and useful** | The return value of `write` is never checked | Correct. With output sent to `/dev/full` every `write` failed and `_printf` still returned a normal count. |
| **Correct and useful** | `handle_format` mixes parsing and printing in one long chain | Correct, and it's in my focus area. Each branch advances the index on its own, which is fragile. |
| **Correct but minor** | A trailing `%` returns -1 after printing the text before it | Correct. On glibc 2.39, `printf("abc%")` returned -1 and wrote nothing, even when I piped the output and let the program exit normally. Ours wrote `abc` first. Small, and the C standard calls an invalid conversion specification undefined behavior anyway. |
| **Superficial or generic** | No memory leaks because there is no `malloc` | True, but it's obvious and tells me nothing about the real risks. |
| **Superficial or generic** | One `write` per character is slow | True (53 `write` calls for one line, where printf used 1), but it's a known trade-off of the project rules, not a finding. |
| **Incorrect or misleading** | `-Wno-format` hides warnings | Only half right. It hides nothing about `_printf` itself, because GCC only checks the standard printf family and functions declared with the `format` attribute. But `*.c` also compiles the test `main.c`, which calls the real `printf` with things like `%r` on purpose. Without the flag, `-Wall -Werror` turns that into a build error. I tested this. So the flag hides warnings on the real `printf` calls, not on ours, and the AI didn't make that distinction. |
| **Incorrect or misleading** | Our unknown-specifier fallback is "sensible" | Misleading. The fallback looks fine one specifier at a time, but it's the cause of the argument shift and the crash. |
| **Missed entirely** | One unsupported specifier breaks every specifier after it | Never mentioned, even though this is the case that crashed. |

### What it got right and what it got wrong

Summing up the table: the AI's general C knowledge was right. The `va_list` point, the type-checking point and the `write` point all held up when I tested them. But it missed the biggest problem in my own area. It never said that one unsupported specifier breaks every specifier after it, even though that's the case that crashed. And on `-Wno-format` it gave a confident answer that was right about one file and wrong about the other.

I was going to say the trailing `%` point was wrong too, because I thought printf does the same thing. When I actually tested it, glibc's printf did return -1 for `"abc%"`, but it didn't print `abc`, and ours did. So the AI had a point, just a very small one.

## Reflection on AI as a reviewer

It was fast. In a few seconds it found the right function and said the two things about it that turned out to be true: `handle_format` does too much, and unknown specifiers are handled badly.

The problem is that it can't run the code. The crash only happens at run time, when `va_arg` reads an argument that belongs to a different specifier, and the AI never got that far just by reading. It also stated the `-Wno-format` point as if it were certain, even though my prompt asked it to say when it wasn't sure, and it didn't notice that the compile command builds more than one kind of file.

The word that bothers me the most is "sensible". It sounds like approval, and it's the kind of comment a student could paste straight into their own review. Our fallback survives every test that uses one specifier at a time. It only breaks when you mix them, which is the one test the AI never suggested.

That is the real risk in low-level C. A wrong comment that sounds confident is worse than no comment, because it tells you where *not* to look. In C, the bugs that matter (argument mismatches, undefined behavior, platform-specific behavior) often look fine on the page and only show up at run time or on a different machine.

## Conclusion

So should AI be trusted to review systems code? For me it was useful for deciding where to look, and not much more than that. Every claim it made took a few minutes to check with a test program or a man page, and the most important finding, the argument shift, wasn't in its review at all.

What I'm taking from this project is simple. I don't accept a review point until I've tested it or found it in a source I trust, and when I test a printf I mix specifiers in the same format string, because one at a time they all looked fine.
