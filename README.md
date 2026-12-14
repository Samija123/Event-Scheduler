# Event Scheduler

A command-line event scheduler written three times, in **Python**, **JavaScript (Node.js)** and **C#**, as a practice project in comparing the same program across languages. You add events with a start and end time, and the scheduler refuses any event that overlaps one already planned.

![Python version in the terminal](docs/demo-python.png)

## What it does

All three versions share the same menu:

1. **Display events**: upcoming and completed events
2. **Add event**: title, start, end, priority (low / medium / high) and a reminder time in minutes
3. **Edit event**
4. **Delete event**
5. **Mark event as completed**: moves it from upcoming to completed
6. **Search events**: by keyword in the title
7. **Exit**

When you add an event, the scheduler checks it against all upcoming events and rejects it if the times overlap. Events that end exactly when another starts are allowed.

## Run it

**Python** (3.8+, no packages needed)

```bash
python3 EventScheduler.py
```

**JavaScript** (Node.js 14+, no packages needed)

```bash
node EventScheduler.js
```

**C#** (.NET 6+). The repo has only the source file, so create a console project around it:

```bash
dotnet new console -o EventSchedulerCs
cp EventScheduler.cs EventSchedulerCs/Program.cs
cd EventSchedulerCs
dotnet run
```

Dates are entered as `YYYY-MM-DD HH:MM` (the C# version asks for the date once, then for start and end as `HH:mm`).

## Limitations

This is a small console exercise. What it does **not** do:

- **No saving.** Events live in memory and are lost when you exit.
- **Reminders are only stored.** The reminder time is saved and shown with the event, but nothing notifies you.
- **No calendar views.** Events are shown as a plain list.
- **Search is by title only.** There is no filtering by date or priority.

Differences between the versions:

| | Python | JavaScript | C# |
|---|---|---|---|
| Edit/delete completed events | yes | no (upcoming only) | yes |
| Conflict check when editing | yes | no | yes |
| Events spanning several days | yes | yes | no (one date per event) |
| Invalid input | message, except a non-numeric event number | message | can crash (e.g. a badly formatted time) |

Known quirks: in the Python and C# versions, editing an event and keeping its time is reported as a conflict with itself; in the JavaScript version, a new event that completely surrounds an existing one is not detected as a conflict.
