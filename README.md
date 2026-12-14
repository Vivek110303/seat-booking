Windows (PowerShell)

powershell
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py

If PowerShell blocks activation, run Set-ExecutionPolicy -Scope Process Bypass first.

Then open http://127.0.0.1:5000. The database is created on first start; delete seatnova.db to reset it.

Run the tests:

bash
python tests/test_booking.py
Sign-in: any name and email works. Use an incognito window as a second user.
Admin: use admin@seatnova.local.
Payment: it is simulated, and a card ending 0002 is declined.
Internet: the page needs an internet connection for Bootstrap and Three.js.
