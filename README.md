# shabat-times-agent

Claude Code skill שמפיק דף PDF בעברית (עמוד אחד) עם זמני השבת וזמני התפילות. הזמנים הם עבור טלמון, מאתר [ישיבה](https://www.yeshiva.org.il).

## דרישות

- Windows עם Microsoft Edge (משמש להפקת ה-PDF)
- Python 3.13 עם `openpyxl`

```powershell
pip install openpyxl
```

## התקנה

```powershell
git clone https://github.com/motyev-jpg/shabat-times-agent.git "$env:USERPROFILE\.claude\skills\shabbat-times"
```

## הרצה

ב-Claude Code: `/shabbat-times`

או ישירות:

```powershell
python -I "$env:USERPROFILE\.claude\skills\shabbat-times\scripts\make_shabbat_pdf.py" --open
```

כל האפשרויות מתועדות ב-[SKILL.md](SKILL.md).

## קבצי Excel (אופציונלי)

הקבצים לא כלולים ב-repository. מקומם ב-`~/Documents/ShabbatTimes/`:

| קובץ | תוכן | אם חסר |
|---|---|---|
| `zmanei_shabbat.xlsx` | פרשה, תאריך עברי, תאריך לועזי `d.m`, כניסה, יציאה | זמנים מאתר ישיבה |
| `MINCHA-TIME.xlsx` | העמודות "זמן מנחה", "פרשה" | 30 דקות לפני השקיעה |

## הרצה שבועית

`scripts/run_scheduled.ps1` מיועד ל-Windows Task Scheduler (יום שישי 08:00). הוא מדלג על ההרצה משישי ב-15:00 ועד סוף יום שבת. **חגים לא נבדקים.** הסקריפט מניח ש-Python מותקן ב-`%LOCALAPPDATA%\Programs\Python\Python313`.

## התאמה ליישוב אחר

הקבועים בראש `scripts/make_shabbat_pdf.py`: `PLACE_ID`, `PLACE_NAME`, `TITLE_PLACE`, וזמני התפילות.
