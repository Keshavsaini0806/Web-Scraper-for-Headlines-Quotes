# Web-Scraper-for-Headlines-Quotes
"""
Personal Expense Tracker (CSV)
A beginner-friendly terminal program.

Concepts practiced: the csv module, file I/O, dictionaries, lists,
datetime validation, filtering, and summary statistics.
"""

import csv
import os
from datetime import date, datetime

CSV_FILE = "expenses.csv"
FIELDS = ["date", "category", "description", "amount"]
CATEGORIES = ["Food", "Transport", "Bills", "Shopping", "Health", "Fun", "Other"]


# ---------------------------------------------------------------
# CSV storage
# ---------------------------------------------------------------
def load_expenses():
    """Read every row from the CSV file into a list of dictionaries."""
    if not os.path.exists(CSV_FILE):
        return []  # first run: nothing saved yet

    expenses = []
    with open(CSV_FILE, "r", newline="", encoding="utf-8") as file:
        reader = csv.DictReader(file)
        for row in reader:
            try:
                row["amount"] = float(row["amount"])
                expenses.append(row)
            except (ValueError, KeyError, TypeError):
                print(f"  Skipping a damaged row: {row}")
    return expenses


def save_expenses(expenses):
    """Write the whole list back to the CSV file (with a header row)."""
    with open(CSV_FILE, "w", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=FIELDS)
        writer.writeheader()
        for expense in expenses:
            writer.writerow(expense)


def append_expense(expense):
    """Add one row to the end of the file (writes the header if new)."""
    is_new_file = not os.path.exists(CSV_FILE)
    with open(CSV_FILE, "a", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=FIELDS)
        if is_new_file:
            writer.writeheader()
        writer.writerow(expense)


# ---------------------------------------------------------------
# Input helpers (while-loop validation)
# ---------------------------------------------------------------
def get_choice(prompt, valid):
    while True:
        choice = input(prompt).strip().lower()
        if choice in valid:
            return choice
        print(f"  Please choose one of: {', '.join(valid)}")


def get_amount(prompt):
    """Keep asking until the user enters a positive number."""
    while True:
        text = input(prompt).strip().replace(",", "")
        try:
            amount = float(text)
        except ValueError:
            print("  Please enter a number (e.g. 12.50).")
            continue
        if amount <= 0:
            print("  Amount must be greater than zero.")
        else:
            return round(amount, 2)


def get_date(prompt, allow_blank=True):
    """Ask for YYYY-MM-DD. Blank means today (when allowed)."""
    while True:
        text = input(prompt).strip()
        if text == "" and allow_blank:
            return date.today().isoformat()
        try:
            return datetime.strptime(text, "%Y-%m-%d").date().isoformat()
        except ValueError:
            print("  Use the format YYYY-MM-DD (e.g. 2026-12-07).")


def get_category(prompt="Category number: "):
    for number, name in enumerate(CATEGORIES, start=1):
        print(f"  {number}) {name}")
    while True:
        text = input(prompt).strip()
        if text.isdigit() and 1 <= int(text) <= len(CATEGORIES):
            return CATEGORIES[int(text) - 1]
        print(f"  Enter a number from 1 to {len(CATEGORIES)}.")


# ---------------------------------------------------------------
# Display
# ---------------------------------------------------------------
def print_table(expenses):
    """Print expenses as an aligned table with a total."""
    if not expenses:
        print("  No expenses to show.")
        return

    print(f"\n{'#':>3}  {'Date':<10}  {'Category':<10}  {'Description':<22}  {'Amount':>10}")
    print("-" * 62)
    for number, e in enumerate(expenses, start=1):
        print(f"{number:>3}  {e['date']:<10}  {e['category']:<10}  "
              f"{e['description'][:22]:<22}  {e['amount']:>10.2f}")
    print("-" * 62)
    total = sum(e["amount"] for e in expenses)
    print(f"{'Total:':>50}  {total:>10.2f}")


# ---------------------------------------------------------------
# Features
# ---------------------------------------------------------------
def add_expense():
    print("\n--- Add Expense ---")
    when = get_date("Date YYYY-MM-DD (Enter for today): ")
    category = get_category()
    description = input("Description: ").strip() or "(none)"
    amount = get_amount("Amount: ")

    expense = {
        "date": when,
        "category": category,
        "description": description,
        "amount": amount,
    }
    append_expense(expense)
    print(f"Saved: {amount:.2f} on {category} ({when})")


def view_expenses():
    print("\n--- All Expenses (newest first) ---")
    expenses = load_expenses()
    print_table(sorted(expenses, key=lambda e: e["date"], reverse=True))


def filter_expenses():
    print("\n--- Filter Expenses ---")
    print("1) By category")
    print("2) By date range")
    print("3) By month")
    print("4) Amount at least...")
    choice = get_choice("Choose (1-4): ", ["1", "2", "3", "4"])
    expenses = load_expenses()

    if choice == "1":
        category = get_category()
        results = [e for e in expenses if e["category"] == category]
    elif choice == "2":
        start = get_date("Start date YYYY-MM-DD: ", allow_blank=False)
        end = get_date("End date YYYY-MM-DD: ", allow_blank=False)
        if start > end:  # ISO dates compare correctly as strings
            start, end = end, start
        results = [e for e in expenses if start <= e["date"] <= end]
    elif choice == "3":
        while True:
            month = input("Month YYYY-MM (e.g. 2026-12): ").strip()
            try:
                datetime.strptime(month, "%Y-%m")
                break
            except ValueError:
                print("  Use the format YYYY-MM.")
        results = [e for e in expenses if e["date"].startswith(month)]
    else:
        minimum = get_amount("Minimum amount: ")
        results = [e for e in expenses if e["amount"] >= minimum]

    print_table(sorted(results, key=lambda e: e["date"]))


def show_summary():
    print("\n--- Summary Statistics ---")
    expenses = load_expenses()
    if not expenses:
        print("  No expenses recorded yet.")
        return

    total = sum(e["amount"] for e in expenses)
    biggest = max(expenses, key=lambda e: e["amount"])
    days = {e["date"] for e in expenses}  # a set of unique dates

    print(f"Number of expenses: {len(expenses)}")
    print(f"Total spent:        {total:.2f}")
    print(f"Average expense:    {total / len(expenses):.2f}")
    print(f"Average per day:    {total / len(days):.2f}  (over {len(days)} day(s) with spending)")
    print(f"Largest expense:    {biggest['amount']:.2f} "
          f"({biggest['description']}, {biggest['date']})")

    # Group by category: {"Food": [12.5, 8.0], "Bills": [90.0]}
    by_category = {}
    for e in expenses:
        by_category.setdefault(e["category"], []).append(e["amount"])

    print(f"\n{'Category':<12} {'Count':>5} {'Total':>10} {'Average':>10} {'Share':>7}")
    print("-" * 49)
    ranked = sorted(by_category.items(), key=lambda item: sum(item[1]), reverse=True)
    for category, amounts in ranked:
        cat_total = sum(amounts)
        print(f"{category:<12} {len(amounts):>5} {cat_total:>10.2f} "
              f"{cat_total / len(amounts):>10.2f} {cat_total / total * 100:>6.1f}%")


def delete_expense():
    print("\n--- Delete Expense ---")
    expenses = load_expenses()
    if not expenses:
        print("  Nothing to delete.")
        return

    print_table(expenses)
    while True:
        text = input("Number to delete (or 'q' to cancel): ").strip().lower()
        if text == "q":
            return
        if text.isdigit() and 1 <= int(text) <= len(expenses):
            removed = expenses.pop(int(text) - 1)
            save_expenses(expenses)
            print(f"Deleted: {removed['description']} ({removed['amount']:.2f})")
            return
        print(f"  Enter a number from 1 to {len(expenses)}, or 'q'.")


# ---------------------------------------------------------------
# Main menu
# ---------------------------------------------------------------
def main():
    print("=== Personal Expense Tracker ===")
    print(f"Data file: {os.path.abspath(CSV_FILE)}")

    while True:
        print("\nMain Menu")
        print("1) Add expense")
        print("2) View all expenses")
        print("3) Filter expenses")
        print("4) Summary statistics")
        print("5) Delete an expense")
        print("6) Quit")
        choice = get_choice("Choose (1-6): ", ["1", "2", "3", "4", "5", "6"])

        if choice == "1":
            add_expense()
        elif choice == "2":
            view_expenses()
        elif choice == "3":
            filter_expenses()
        elif choice == "4":
            show_summary()
        elif choice == "5":
            delete_expense()
        else:
            print("Goodbye!")
            break


if __name__ == "__main__":
    main()
