# Codsoft_PY_04
# Contact Book Management System

contacts = []

# Function to add a contact
def add_contact():
    print("\n--- Add New Contact ---")
    name = input("Enter Name: ")
    phone = input("Enter Phone Number: ")
    email = input("Enter Email: ")
    address = input("Enter Address: ")

    contact = {
        "Name": name,
        "Phone": phone,
        "Email": email,
        "Address": address
    }

    contacts.append(contact)
    print("\nContact added successfully!")

# Function to view all contacts
def view_contacts():
    print("\n--- Contact List ---")

    if len(contacts) == 0:
        print("No contacts available.")
        return

    print("{:<5} {:<20} {:<15}".format("No.", "Name", "Phone"))
    print("-" * 45)

    for i, contact in enumerate(contacts, start=1):
        print("{:<5} {:<20} {:<15}".format(
            i,
            contact["Name"],
            contact["Phone"]
        ))

# Function to search a contact
def search_contact():
    print("\n--- Search Contact ---")
    search = input("Enter Name or Phone Number: ").lower()

    found = False

    for contact in contacts:
        if (search == contact["Name"].lower() or
                search == contact["Phone"]):

            print("\nContact Found")
            print("Name :", contact["Name"])
            print("Phone :", contact["Phone"])
            print("Email :", contact["Email"])
            print("Address :", contact["Address"])
            found = True

    if not found:
        print("Contact not found.")

# Function to update a contact
def update_contact():
    print("\n--- Update Contact ---")
    phone = input("Enter Phone Number of Contact to Update: ")

    for contact in contacts:
        if contact["Phone"] == phone:

            print("\nLeave blank to keep existing value.")

            new_name = input(f"Name ({contact['Name']}): ")
            new_phone = input(f"Phone ({contact['Phone']}): ")
            new_email = input(f"Email ({contact['Email']}): ")
            new_address = input(f"Address ({contact['Address']}): ")

            if new_name:
                contact["Name"] = new_name
            if new_phone:
                contact["Phone"] = new_phone
            if new_email:
                contact["Email"] = new_email
            if new_address:
                contact["Address"] = new_address

            print("Contact updated successfully!")
            return

    print("Contact not found.")

# Function to delete a contact
def delete_contact():
    print("\n--- Delete Contact ---")
    phone = input("Enter Phone Number of Contact to Delete: ")

    for contact in contacts:
        if contact["Phone"] == phone:
            contacts.remove(contact)
            print("Contact deleted successfully!")
            return

    print("Contact not found.")

# Main Menu
while True:
    print("\n========== CONTACT BOOK ==========")
    print("1. Add Contact")
    print("2. View Contact List")
    print("3. Search Contact")
    print("4. Update Contact")
    print("5. Delete Contact")
    print("6. Exit")

    choice = input("Enter your choice (1-6): ")

    if choice == "1":
        add_contact()

    elif choice == "2":
        view_contacts()

    elif choice == "3":
        search_contact()

    elif choice == "4":
        update_contact()

    elif choice == "5":
        delete_contact()

    elif choice == "6":
        print("\nThank you for using Contact Book!")
        break

    else:
        print("Invalid choice! Please enter a number between 1 and 6.")
