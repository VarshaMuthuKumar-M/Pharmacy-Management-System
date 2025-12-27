Line 1–3: Initialize Medicine Data

medicines = {}

//Creates an empty dictionary to store medicines.
Each medicine will have a name, quantity, and price.

Lines 5–14: Function to Add Medicine

def add_medicine():
    name = input("Enter medicine name: ")
    qty = int(input("Enter quantity: "))
    price = float(input("Enter price per unit: "))
    if name in medicines:
        medicines[name]["quantity"] += qty
        medicines[name]["price"] = price
    else:
        medicines[name] = {"quantity": qty, "price": price}
    print(f"{name} added/updated successfully!")

//add_medicine() is a function that allows the user to add new medicine or update an existing one.
Takes medicine name, quantity, and price per unit as input.
Checks if the medicine already exists.
If yes, updates quantity and price.
If no, adds it as a new entry
Uses dictionary of dictionaries to store medicine details.

Lines 16–22: Function to View Medicines

def view_medicines():
    if medicines:
        print("\nAvailable Medicines:")
        for name, info in medicines.items():
            print(f"{name} - Quantity: {info['quantity']}, Price: {info['price']}")
    else:
        print("No medicines available.")

//view_medicines() displays all medicines in the pharmacy.
Checks if the dictionary is not empty.
Loops through all medicines and prints name, quantity, and price.
If empty, prints "No medicines available."

Lines 24–34: Function to Sell Medicine

def sell_medicine():
    name = input("Enter medicine name to sell: ")
    if name in medicines:
        qty = int(input("Enter quantity to sell: "))
        if qty <= medicines[name]["quantity"]:
            medicines[name]["quantity"] -= qty
            total = qty * medicines[name]["price"]
            print(f"Medicine sold. Total price: {total}")
        else:
            print("Insufficient stock!")
    else:
        print("Medicine not found!")

//sell_medicine() allows the user to sell a medicine.
Checks if medicine exists in the dictionary.
Checks if enough quantity is available.
If yes, reduces stock and calculates total price.
If not, shows Insufficient stock.
If medicine doesn’t exist, prints Medicine not found.

Lines 36–50: Menu-Driven Interface

while True:
    print("\n--- Pharmacy Management Menu ---")
    print("1. Add Medicine")
    print("2. View Medicines")
    print("3. Sell Medicine")
    print("4. Exit")

    choice = int(input("Enter your choice: "))

    if choice == 1:
        add_medicine()
    elif choice == 2:
        view_medicines()
    elif choice == 3:
        sell_medicine()
    elif choice == 4:
        print("Thank you for using the Pharmacy Management System!")
        break
    else:
        print("Invalid choice, please try again.")

//Uses an infinite loop (while True) to keep showing the menu until user chooses Exit.
Displays menu options:
Add Medicine
View Medicines
Sell Medicine
Exit
Reads user choice and calls the corresponding function.
If the user chooses 4, prints a thank-you message and breaks the loop to exit.
Handles invalid input with an else statement.

