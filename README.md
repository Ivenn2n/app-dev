# app-dev
My First Repository

#!/usr/bin/env python3
"""
favorite_media.py
Simple CLI to store/view/export favorite anime or movie info (customized for Bleach).
"""

import json
from datetime import datetime
from pathlib import Path

DATA_FILE = Path("favorite_media.json")

# Default entry customized for BLEACH
default_entry = {
    "title": "Bleach",
    "type": "Anime",
    "genre": ["Action", "Adventure", "Supernatural", "Shonen"],
    "creator": "Tite Kubo",
    "year": 2004,
    "notes": (
        "Bleach follows Ichigo Kurosaki, a high school student who gains the powers of a Soul Reaper. "
        "He defends humans from evil spirits and guides departed souls to the afterlife. "
        "The series is filled with epic battles, emotional arcs, and deep character development."
    ),
    "added_at": datetime.utcnow().isoformat()
}

def load_entry():
    if DATA_FILE.exists():
        return json.loads(DATA_FILE.read_text())
    DATA_FILE.write_text(json.dumps(default_entry, indent=2))
    return default_entry

def save_entry(entry):
    entry["added_at"] = datetime.utcnow().isoformat()
    DATA_FILE.write_text(json.dumps(entry, indent=2))
    print(f"Saved to {DATA_FILE.resolve()}")

def to_markdown(entry):
    lines = [
        f"# {entry.get('title','Untitled')}",
        "",
        f"**Type:** {entry.get('type','Unknown')}",
        f"**Genre:** {', '.join(entry.get('genre',[]))}",
        f"**Creator:** {entry.get('creator','-')}",
        f"**Year:** {entry.get('year','-')}",
        "",
        "## 🧠 About",
        entry.get('notes',''),
        "",
        f"_Saved on: {entry.get('added_at')}_"
    ]
    return "\n".join(lines)

def export_markdown(entry, filename=None):
    if filename is None:
        safe_title = entry.get("title","favorite").replace(" ", "_")
        filename = f"{safe_title}.md"
    Path(filename).write_text(to_markdown(entry), encoding="utf-8")
    print(f"✅ Exported Markdown file: {Path(filename).resolve()}")

def prompt_edit(entry):
    print("Press Enter to keep current value shown in [brackets].\n")
    title = input(f"Title [{entry['title']}]: ") or entry['title']
    mtype = input(f"Type (Anime/Movie/Series) [{entry['type']}]: ") or entry['type']
    genre = input(f"Genre (comma-separated) [{', '.join(entry['genre'])}]: ") or ", ".join(entry['genre'])
    creator = input(f"Creator/Director [{entry['creator']}]: ") or entry['creator']
    year = input(f"Year [{entry['year']}]: ") or str(entry['year'])
    notes = input(f"Notes [{entry['notes']}]: ") or entry['notes']

    entry.update({
        "title": title,
        "type": mtype,
        "genre": [g.strip() for g in genre.split(",") if g.strip()],
        "creator": creator,
        "year": int(year) if year.isdigit() else year,
        "notes": notes
    })
    return entry

def show_entry(entry):
    print("\n--- Favorite Entry ---")
    print(to_markdown(entry))
    print("----------------------\n")

def main():
    entry = load_entry()
    print("🔥 Favorite Anime/Movie Manager 🔥\n")
    show_entry(entry)

    print("Options:")
    print("  1) Edit entry")
    print("  2) Export as Markdown")
    print("  3) Show entry")
    print("  4) Quit")
    choice = input("Choose (1-4): ").strip()

    if choice == "1":
        entry = prompt_edit(entry)
        save_entry(entry)
    elif choice == "2":
        export_markdown(entry)
    elif choice == "3":
        show_entry(entry)
    else:
        print("Goodbye, Soul Reaper!")

if __name__ == "__main__":
    main()

