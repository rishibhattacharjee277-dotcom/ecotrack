EcoTrack v2 — Smart Urban Waste Management System
A polished, user-friendly full-stack web application built on a genuine C11 DSA Backend designed for Second-Year ECE college submission and viva defense.
Highlights
Real C11 DSA Backend (backend/src/dsa.c):
Singly Linked List (ReportList) — dynamic waste report storage
Hash Table with Separate Chaining (ReportHashMap) — $O(1)$ average exact Report ID lookup
FIFO Queue (CollectionQueue) — fair First-In, First-Out pickup dispatch (reconstructed on restart)
LIFO Stacks (ActivityStack & UndoStack) — live Activity Feed & Admin 1-Click Undo
Linear Search — multi-field partial substring search & filtering
Linked-List Merge Sort — $O(n \log n)$ sorting by Date, Quantity, or Priority
Insertion Sort — chronological monthly trend bucketing
Atomic File Handling — crash-safe persistence (reports.dat, schedules.dat, users.dat)
One-Command User-Friendly Startup: The C server serves both the REST API and the responsive Frontend UI directly at http://localhost:8080 (with a 1-click build_and_run_windows.bat script!).
Premium UI (frontend/): Clean header with Sign In / Create Account / Continue with Google modal, Smart Waste Classifier ("Which Bin?"), CO₂/Trees Impact strip, Chart.js 4.6.3 charts, clickable pickup time-slot cards, CSV export, and role-protected Admin Console.
Fastest Way to Run on Windows (VS Code + MinGW-w64)
Option A: 1-Click Windows Script
Double-click build_and_run_windows.bat (or run .\build_and_run_windows.bat in VS Code Terminal). It compiles the C server, runs all 10 C DSA unit tests, prompts to create your admin account on first run, starts the server, and opens http://localhost:8080 automatically!
Option B: Manual Commands (PowerShell)
cd backend
gcc -std=c11 -Wall -Wextra -Werror -O2 -Isrc src\models.c src\dsa.c src\json.c src\store.c src\auth.c src\server.c src\main.c -o ecotrack_server.exe -lws2_32 -lbcrypt
.\ecotrack_server.exe --init-admin admin@ecotrack.local EcoAdmin2026!
.\ecotrack_server.exe --port 8080 --data-dir data --web-dir ..\frontend
Open http://localhost:8080 in your browser.
Running Automated Tests
cd backend
gcc -std=c11 -Wall -Wextra -Werror -O2 -Isrc src\models.c src\dsa.c src\json.c src\store.c src\auth.c tests\test_dsa.c -o test_dsa.exe -lws2_32 -lbcrypt
.\test_dsa.exe
python tests\test_api.py
See docs/DSA.md, docs/API.md, docs/DEPLOYMENT.md, and docs/VIVA.md for complete documentation.
