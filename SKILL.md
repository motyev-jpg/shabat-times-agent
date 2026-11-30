---
name: shabbat-times
description: Builds a one-page Hebrew PDF of this week's Shabbat times and prayer times for Talmon (טלמון), using data from yeshiva.org.il. Use when the user asks for the Shabbat times sheet/PDF (דף זמני שבת, זמני שבת טלמון), or invokes /shabbat-times. Runs automatically every Friday at 08:00 via Windows Task Scheduler.
---

# זמני שבת – טלמון (PDF)

Creates `~/Documents/ShabbatTimes/shabbat-YYYY-MM-DD.pdf` (the date is the Friday).

## Run

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python313\python.exe" -I "$env:USERPROFILE\.claude\skills\shabbat-times\scripts\make_shabbat_pdf.py" --open
```

Options:
- `--date YYYY-MM-DD`: any day in the week you want. The sheet is for the Friday on or after that date (default: today).
- `--friday MM:DD`: a specific Friday, e.g. `--friday 10:30`. The year is the one that puts the date closest to today. It's an error if that day isn't a Friday. Can't be combined with `--date`.
- `--last-mincha HHMM`: time of the last Shabbat mincha, e.g. `--last-mincha 1645`. It overrides MINCHA-TIME.xlsx and "sunset − 30 minutes". All mincha times are shown on one line, with no explanatory note.
- `--out-dir DIR`: output folder.
- `--open`: open the PDF when it's done.

The script prints the data it used as JSON plus the PDF path. Tell the user the path and the main times (parasha, candle lighting, end of Shabbat).

## What goes on the sheet

| Item | Source / rule |
|---|---|
| Header line: "זמני שבת · דולב" | `TITLE_PLACE` (the times themselves are still Talmon's, `PLACE_ID`) |
| Title: פרשת השבוע (large) | `shabat.shabat_name` |
| כניסת / צאת השבת | `~/Documents/ShabbatTimes/zmanei_shabbat.xlsx` (columns: parasha, Hebrew date, Gregorian `d.m`, entry, exit), matched by the Gregorian date: Saturday's `d.m`, else Friday's. No row → yeshiva.org.il (Talmon, place id 207) and a "note:" line is printed |
| צאת השבת לר"ת | yeshiva.org.il (always) |
| שקיעה ערב שבת, זריחה + שקיעה שבת | daily times for Friday and Saturday |
| מנחה ערב שבת | candle lighting + 5 minutes |
| שחרית | 6:20, 8:00, 8:45 (בבית הספר) — fixed |
| מנחה שבת | 13:00, 13:15 (ספרדי), 14:00, and the last mincha: `--last-mincha`, else the row for the parasha in `~/Documents/ShabbatTimes/MINCHA-TIME.xlsx` (columns "זמן מנחה", "פרשה"; names matched ignoring "פרשת", hyphens, quotes), else Shabbat sunset − 30 minutes |
| ערבית | צאת השבת |
| "שבת שלום!" (large) | footer |

Fixed times and offsets are constants at the top of `scripts/make_shabbat_pdf.py` (`SHACHARIT`, `MINCHA_SHABBAT_FIXED`, `MINCHA_EREV_OFFSET`, `MINCHA_BEFORE_SUNSET`).

## How the data is fetched (for fixing it if the site changes)

- A page view of `https://www.yeshiva.org.il/calendar/timesday` first, to get a session cookie. Without it the API returns 403.
- `GET /calendar/calaj.aspx?cacheVer=39&v=1&op=dj&pl=207&yr=Y&mn=M&dy=D&sv=false&lng=heb&chagTimes=false&x=CODE`
  where `CODE = "r" + last(op) + last(mn) + "h" + last(yr) + "d" + last(pl) + last(dy) + "k" + last(lng)` (`last` = the last character). This is the same call the site's own Angular app makes.
- Response: `shabat.times` (כניסת שבת / צאת שבת / צאת שבת ר"ת), `shabat.shabat_name`, and `times` (הנץ החמה, שקיעה, …).
- Place list (to look up another town's id): `/calendar/calaj.aspx?cacheVer=39&lng=heb&v=1&op=pl`.
- The PDF is printed with headless Microsoft Edge, which renders Hebrew right-to-left correctly.

## Schedule

Windows scheduled task **"Shabbat Times PDF"**: every Friday at 08:00, and it runs late if the computer was off at 08:00. The task runs `scripts/run_scheduled.ps1`, which skips from Friday 15:00 through the end of Saturday, so nothing runs on Shabbat (Yom Tov is not checked). Each run's output goes to `~/Documents/ShabbatTimes/last-run.log`.

- Run now: `Start-ScheduledTask -TaskName "Shabbat Times PDF"`
- Remove: `Unregister-ScheduledTask -TaskName "Shabbat Times PDF" -Confirm:$false`
