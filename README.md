# Grocery-List-Manager
This is a command-line Python program that simulates a grocery list management system. It allows users to log in, add grocery items, optionally add more, view their current list, and replace any items interactively.


## ✨ Features

- ✅ User login with basic validation
- 📝 Add items to a grocery list
- ➕ Option to add more items after initial input
- 🔁 Replace any item in the list
- 📃 View the final saved grocery list
- 🔄 Full control over modifying the list during runtime

## 🚀 How It Works

### 1. **Login**
- The user is prompted to enter a username.
- If the username is 11 characters or fewer, they can proceed to enter a password.
- Otherwise, the login repeats.

### 2. **Item Entry**
- The user is asked how many items they want to add.
- Inputs are saved into a grocery list.

### 3. **Add More Items (Optional)**
- After the first batch, the user can:
  - Add more items (stored in a second list)
  - Just view the current list

### 4. **Editing the List**
- Users can replace existing items from either the first or second list.
- The updated final list is displayed at the end.

---

## 🧠 Example Flow

```text
Username: rajasp
Password: ****
How many items you want to enter: 3
> Milk
> Eggs
> Bread

Want to add more items?
1 for Yes
2 for Viewing saved items

# If user selects 1:
> Cheese
> Butter

Do you want to edit any item?
1 for Yes
2 for View final list

# If yes:
Item to replace: Milk
New item: Almond Milk

Final List: ['Almond Milk', 'Eggs', 'Bread', 'Cheese', 'Butter']

