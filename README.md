<<<<<<< HEAD
# Week 9: Register and log in

**This week your project gains:** `auth.py`. Users register and log in from the terminal. Passwords are hashed with bcrypt and stored in `DATA/users.txt`.

```
CST1510_CW2/
  fetch_data.py       (Week 8)
  auth.py             (new)
  DATA/raw.csv
  DATA/users.txt      (created by registering; not uploaded to GitHub)
```

Students keep working in the same `CST1510_CW2` repository and commit at the end of the lab.
=======
# Week 8: Get your own data from an API

**This week your project gains:** `fetch_data.py`, a few small functions that ask an API for data and save it as `DATA/raw.csv`.

```
CST1510_CW2/        (your GitHub repository)
  fetch_data.py
  DATA/raw.csv
```

This is where the project starts: students create the `CST1510_CW2` repository. Every later week adds to it and commits.
>>>>>>> 63d61312c49c232f237b04952a0ac5c73c886601

---

## Workshop

| Do |
|---|
<<<<<<< HEAD
| **Demo:** run `python auth.py` in `DEMO/project/`, register, log in, then open `DATA/users.txt` |
| Topic: `01 - Why Hash, Not Encrypt/` (hashing versus encrypting) |
| Topic: `02 - bcrypt in Python/` (`hashpw`, `checkpw`, salt, cost) |
| Topic: `03 - Register and Login/` (register and log in with a text file) |
| Topic: `04 - Keeping Secrets Out of Code/` (environment variables, `.gitignore`; needed again in Week 12) |

## Lab

Everything is in `LAB/W09_Lab.ipynb`: hash a password, check a password, write `generate_hash` and `is_valid_hash`, store users in a text file, then build `auth.py`.
=======
| **Demo:** run `DEMO/project/fetch_data.py`: live earthquakes become `raw.csv` in one step |
| Topic: `01 - Calling a Web API/` (GET requests, status codes, `.json()`, handling errors) |
| Topic: `02 - Reading Files from the Web/` (nested JSON and tidying a table with pandas) |
| Optional extra: `03 - Light Regex/` (patterns for messy text) |
| Optional extra: `04 - From Functions to a Class/` (the same code as a class; the lab itself uses plain functions) |

## Lab

Everything is in `LAB/W08_Lab.ipynb`: choose an API, make the request, find the records, make a table, tidy it, then build `fetch_data.py`.
>>>>>>> 63d61312c49c232f237b04952a0ac5c73c886601

## Folder

| | |
|---|---|
<<<<<<< HEAD
| `DEMO/project/` | the instructor's working example after this week |
=======
| `DEMO/project/` | the instructor's working example (earthquakes) after this week |
>>>>>>> 63d61312c49c232f237b04952a0ac5c73c886601
| `LAB/` | the step-by-step notebook |
| `0x - topic folders` | walkthrough + examples |
