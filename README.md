# PHP Lessons

A collection of **standalone PHP lesson files** from learning PHP fundamentals — each file demonstrates one concept and can be run on its own in the browser or CLI.

## Topics covered

- **Basics** — data types, constants, comments, superglobals, operators (arithmetic, logical, increment, error control), and output.
- **Control structures** — `if`, `switch`, `for`, `foreach`, `while`, and `do-while` loops.
- **Strings** — length/word count, replace, split, substring, compare, search, trim, `explode`/`implode`, and `parse_str`.
- **Arrays** — creation, sorting, merging, filling, adding/removing, reversing, unique values, sum, and random picks.
- **Functions** — user-defined and advanced function examples, plus built-in helpers like `uniqid` and `sleep`.
- **Files & filesystem** — `fopen`, file scanning, copy/rename, remove, and `pathinfo`.
- **Web basics** — `include`, cookies, sessions, login/logout pages, request handling, filters, and date functions.

## Getting started

### Requirements

- PHP (any recent version)
- Optionally a web server (Apache/XAMPP) for the cookie/session/login examples

### Running a lesson

```bash
git clone https://github.com/mohamedelfert/PHP_Lessons.git
cd PHP_Lessons

# Run a single file from the CLI:
php arrays.php

# Or serve the folder and open lessons in the browser:
php -S localhost:8000
```

Then visit `http://localhost:8000/<lesson>.php`, for example `http://localhost:8000/for_loop.php`.
