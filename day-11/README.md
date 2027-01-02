# Day 11: Plan and threat model

What I built: I created a Python script (day-11/threat_model.py) to identify the entry points of a Flask web application and document possible security threats. The script checks application routes, identifies HTTP methods (GET and POST), and maps potential risks such as SQL Injection, XSS, and Broken Access Control.

What it printed:  / | GET | missing headers, debug mode |
| /admin | GET | anyone can open it (no login check) |
| /comments | GET,POST | stored XSS in comments |
| /login | GET,POST | SQL injection, guessing passwords |
| /search | GET | XSS in the search text |

Entry points: 5 | saved project/THREATS.md

What I learned: I learned how to perform basic threat modelling for web applications. I understood how to identify application entry points, recognise possible security threats, and document risks. I also learned the importance of security controls such as authentication, authorization, input validation, and access control.

![output](output_day11.png)

> How: open Day 11 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day11.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- What do we protect, and from whom?
- List every entry point (page, form, upload)
- Pick the checks you will run

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-11` (it is fine if it is already there).
3. Make the file `day-11/threat_model.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-11/threat_model.py`. Colab: start a new cell with the line `%%writefile day-11/threat_model.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-11/threat_model.py`. Colab: `!python day-11/threat_model.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day11.png`.
6. When you run it, it writes project/THREATS.md.
7. Add one more risk per page in your own words.
8. Finish `day-11/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day11.png` and add the line `![output](output_day11.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 11: Plan and threat model"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-11 and check your files are there. Copy that address, paste it in the Day 11 box below and press Send. Day 12 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
List every entry point of the practice app with its methods and main risk in project/THREATS.md.

## Run
```
python day-11/threat_model.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
