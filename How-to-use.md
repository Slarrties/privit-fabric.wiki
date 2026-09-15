# Getting Started: How to Use the Region Table

> [!NOTE]
> This guide is based on mod version **v1.1.2**. Newer versions may have small differences.

This page explains step-by-step how to use the **Region Table** to create and manage your **Regions**.

## 1. Getting the Region Table

You can get the Region Table in two ways:
* **Crafting:** Use 4 planks (any type), 1 paper, and 1 book.
* **Creative Mode:** Find it in the "Functional Blocks" tab in your creative inventory.

![Region Table Crafting Recipe](https://raw.githubusercontent.com/wiki/Slarrties/privit-fabric/img/how%20to%20get.png)

## 2. Opening the GUI

Place the Region Table in the world and **Right-Click** it. The main menu will open:

![Region Table Main GUI](https://raw.githubusercontent.com/wiki/Slarrties/privit-fabric/img/gui%201.png)

The interface has many buttons and fields. Let's look at what each part does.

---

## 3. The "Properties" Tab (Setting up the Region)

By default, the **Properties** tab is open. This is where you set the size, name, and look of your Region.

### 🗂️ A. Global Tabs
The two large buttons at the top switch between main sections:
* **Properties:** Set borders, name, and visual grid (you are here).
* **Groups:** Set Rules and manage players (we will cover this later).

### 📐 B. Region Size (Coordinates)
The 6 blue number fields control the size of the Region relative to the Region Table:
* 🔴 **Red border:** X axis
* 🟢 **Green border:** Y axis
* 🔵 **Blue border:** Z axis

*The number shows how far the Region border will be from the table.*

> [!TIP]
> **The Center Icon:** Hover your mouse over the icon in the center of the fields to see useful info, like the total area and status.
> * ⚪ **White:** Everything is fine. You can create the Region.
> * 🟡 **Yellow:** Warning. Check notifications.
> * 🔴 **Red:** Error. Something is blocking the creation (e.g., overlap).

### 🏷️ C. Region Name
The text field at the bottom sets the Region's name. All players in your Region will see it. The name does not need to be unique; it is just for cosmetics.

### 🎨 D. Color Picker
The button next to the name lets you choose a color. This color will be used for the Region's grid and its name tag.

### 👁️ E. Visual Grid (The Eye Icon)
The eye button toggles the visual grid that shows the Region borders. 
* **Important:** This is a *local* setting. If you turn off the grid, other players will not see it until they turn it on for themselves.

**Grid Types:**
![Different Grid Types](https://raw.githubusercontent.com/wiki/Slarrties/privit-fabric/img/different%20grid%20types.png)
* **Solid lines:** Active borders. All Rules are working inside.
* **Dashed lines:** Draft mode. The Region is not saved yet. You must click "Create" to make the borders solid.
* **Dashed lines with a cross:** Conflict. You selected an area that already belongs to someone else's Region. You cannot create a Region on top of an existing one.

### ✅ F. Create / Delete Button
The most important button is in the top right corner. The Region is not created until you click this.
* If the button shows a **checkmark/plus**, it will create the Region.
* If the button shows a **red cross**, the Region already exists. Clicking it will **delete** the Region.

---

## 4. The "Groups" Tab (Managing Permissions)

Click the **Groups** tab at the top to open the permissions menu:

![Groups GUI](https://raw.githubusercontent.com/wiki/Slarrties/privit-fabric/img/gui%202.png)

### 👥 A. Group List (Left Side)
The left side shows the list of Groups. Click a group name to select and edit it. The selected group will have highlighted text.

Every Region has 2 default groups:
* **Owners:** The only group that can edit Region properties (change borders, add new groups, etc.). You can have multiple player-owners in one region, but at least one is required. 
  > [!WARNING]
  > **Tip:** Only add players to the "Owners" group if you fully trust them. They will have the exact same rights as you!
* **Visitors:** The Rules for this group apply to *all* players who are not added to any other group in this region. This means you don't need to set up rules for every single player on the server.

If you need more groups, click the **"Add"** button at the bottom of the list to create custom ones.

### 📜 B. Right Panel (Rules or Players)
The right side shows either the list of **Rules** or the list of **Players** for the selected group, depending on which button is active (see C and D). 
* You can hover over any Rule to read a short tooltip about how it works. 
* For a full list of Rules and how they work, read the [Rules](Rules) page.

### ⚙️ C. Rules Button
Click this to open the list of Rules (this is open by default). Here you can toggle Rules on or off for the selected group.

### 🧑 D. Players Button
Click this to switch to the player list. Here you can add or remove players from the selected group.

### ✏️ E. Edit Group Properties
This button lets you change the auto-generated name of the group or delete the group completely. 
* *Note: You cannot edit or delete the default "Owners" or "Visitors" groups.*

---
👉 **Next:** Learn about all available limitations on the [Rules](Rules) page.