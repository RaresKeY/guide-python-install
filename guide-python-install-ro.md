# Python, VS Code si consola: ghid rapid de predare

## 1. Instaleaza si verifica Python

Scop: Python trebuie sa functioneze din terminal/consola, nu doar dintr-o pictograma de aplicatie.

1. Deschide un terminal:
   - Windows: deschide **PowerShell** sau **Command Prompt**.
   - macOS: deschide **Terminal**.
   - Linux: deschide **Terminal**.

2. Verifica daca Python este deja instalat:

   **Windows**
   ```powershell
   py --version
   python --version
   ```

   **macOS/Linux**
   ```bash
   python3 --version
   ```

3. Rezultat bun: vezi ceva de forma `Python 3.x.x`.

4. Daca Python nu este gasit:
   - Windows/macOS: instaleaza-l de la https://www.python.org/downloads/
   - Windows: in timpul instalarii, bifeaza **Add python.exe to PATH** daca apare.
   - Linux: instaleaza Python 3 folosind managerul de software/pachete al distributiei tale.

5. Redeschide terminalul si verifica din nou versiunea.

## 2. Instaleaza VS Code si extensia Python

1. Instaleaza VS Code de la https://code.visualstudio.com/download
2. Deschide VS Code.
3. Mergi la **Extensions**.
4. Cauta **Python**.
5. Instaleaza extensia **Python** de la **Microsoft**.
6. Important: deschide un **folder/proiect**, nu doar un singur fisier `.py`.
   - Foloseste **File > Open Folder...**
   - Un folder de proiect este locul unde stau impreuna fisierele scriptului.

## 3. Baze pentru consola/terminal

Terminalul este o caseta text in care scrii comenzi. Scripturile Python ruleaza relativ la folderul in care terminalul se afla in acel moment.

1. Deschide terminalul in VS Code:
   - **View > Terminal**
   - Scurtatura: apasa `Ctrl` + tasta backtick pe Windows/Linux sau `Control` + tasta backtick pe macOS

2. Afiseaza folderul curent:

   **Windows/macOS/Linux**
   ```bash
   pwd
   ```

3. Listeaza fisierele din folderul curent:

   **Windows**
   ```powershell
   dir
   ```

   **macOS/Linux**
   ```bash
   ls
   ```

4. Intra intr-un folder:

   ```bash
   cd folder-name
   ```

5. Urca un folder:

   ```bash
   cd ..
   ```

6. Regula importanta: daca terminalul este in folderul gresit, Python poate sa nu gaseasca scriptul.

## 4. Sarcina de baza pentru proiect

Scop: creeaza si ruleaza un script Python real.

1. Creeaza un folder numit:

   ```text
   python-console-demo
   ```

2. Deschide acel folder in VS Code:
   - **File > Open Folder...**
   - Selecteaza `python-console-demo`

3. In VS Code, creeaza un fisier nou numit:

   ```text
   hello.py
   ```

4. Pune acest cod in `hello.py`:

   ```python
   import sys
   from pathlib import Path

   print("Hello from Python")
   print("Python executable:", sys.executable)
   print("Script location:", Path(__file__).resolve())
   print("Current folder:", Path.cwd())
   ```

5. Salveaza fisierul.

## 5. Ruleaza scriptul in VS Code

1. Asigura-te ca folderul `python-console-demo` este deschis in VS Code.
2. Deschide `hello.py`.
3. Apasa butonul **Run Python File** din dreapta sus a editorului.
4. Rezultat asteptat: output-ul apare in terminal si include:

   ```text
   Hello from Python
   ```

5. Verifica si ca output-ul arata:
   - ce executabil Python este folosit
   - unde se afla `hello.py`
   - care este folderul curent

## 6. Ruleaza scriptul din consola

Inainte de rulare, confirma ca terminalul este in folderul corect.

**Windows**
```powershell
cd path\to\python-console-demo
dir
py hello.py
```

**macOS/Linux**
```bash
cd path/to/python-console-demo
ls
python3 hello.py
```

Checklist inainte de rulare:
- `dir` sau `ls` trebuie sa arate `hello.py`.
- Daca `hello.py` nu apare, esti in folderul gresit.
- Foloseste `pwd` ca sa vezi unde se afla terminalul acum.

Rezultat asteptat:

```text
Hello from Python
```

## 7. Greseli frecvente

- Python a fost instalat pe Windows, dar nu a fost adaugat in `PATH`.
- Rulezi `py hello.py` sau `python3 hello.py` din folderul gresit.
- Deschizi doar `hello.py` in VS Code in loc sa deschizi tot folderul `python-console-demo`.
- Numele fisierului este accidental `hello.py.txt`.
- Folosesti `python` cand sistemul asteapta `python3`.
- Ai instalat VS Code, dar nu ai instalat extensia Python de la Microsoft.

## 8. Checklist de predare inapoi

- [ ] Python este instalat si versiunea a fost verificata.
- [ ] VS Code este instalat.
- [ ] Extensia Python este instalata in VS Code.
- [ ] Folderul `python-console-demo` a fost creat.
- [ ] Folderul este deschis in VS Code.
- [ ] `hello.py` a fost creat.
- [ ] Scriptul ruleaza din VS Code.
- [ ] Terminalul este deschis in VS Code.
- [ ] Membrul poate arata folderul curent.
- [ ] Membrul poate lista fisierele si gasi `hello.py`.
- [ ] Scriptul ruleaza din consola.
- [ ] Membrul poate explica unde se afla fisierul scriptului.

## Linkuri de referinta folosite

Tutoriale Corey Schafer:
- Canalul YouTube Corey Schafer: https://www.youtube.com/@coreyms
- Playlist Corey Schafer pentru incepatori Python: https://www.youtube.com/playlist?list=PL-osiE80TeTt2d9bfVyTiXJA-UTHn6WwU
- Python Tutorial for Beginners 1: Install and Setup for Mac and Windows: https://www.youtube.com/watch?v=YYXdXT2l-Gg
- Visual Studio Code pe Windows pentru Python: https://www.youtube.com/watch?v=-nh9rCzPJ20
- Visual Studio Code pe macOS pentru Python: https://www.youtube.com/watch?v=06I63_p-2A4

Documentatie oficiala:
- Python downloads: https://www.python.org/downloads/
- Python pe Windows: https://docs.python.org/3/using/windows.html
- Python pe macOS: https://docs.python.org/3/using/mac.html
- Python pe Unix/Linux: https://docs.python.org/3/using/unix.html
- VS Code download: https://code.visualstudio.com/download
- Python in VS Code: https://code.visualstudio.com/docs/languages/python
- VS Code Python quick start: https://code.visualstudio.com/docs/python/python-quick-start
- VS Code integrated terminal: https://code.visualstudio.com/docs/terminal/getting-started
- Extensia Microsoft Python pentru VS Code: https://marketplace.visualstudio.com/items?itemName=ms-python.python

Alte tutoriale YouTube utile:
- Setting up VS Code for Python Beginners: https://youtu.be/7FltByLPnrg
- Getting Started with Python in Visual Studio Code: https://www.youtube.com/watch?v=E9U-EBG8jVk
- Python Tutorial for Beginners with mini-projects: https://www.youtube.com/watch?v=qwAFL1597eM
