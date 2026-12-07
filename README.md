# Resort-with-GUI-version
This is Resort with GUI version java codes

## How to Run

```bash
javac Accommodation.java Customer.java TravelPackage.java ResortGUI.java
java ResortGUI
```

## How to Use

The window has three tabs.

### 1. Accommodations

| Button | Action |
|---|---|
| List Accommodations | Show all accommodations |
| List Available Accommodations | Show available accommodations |
| Remove Accommodation/s | Remove the selected accommodations |

Ten accommodations (Hotel, Lodge and Apartment) are registered at startup.

### 2. Customers

1. Enter a name and email address
2. Select a skill level (Beginner / Intermediate / Expert)
3. Click **Add Customer** to register

| Button | Action |
|---|---|
| Add Customer | Add a customer |
| List Customers | Show the list of customers |
| Remove Customer/s | Remove the selected customers |

### 3. TravelPackages

1. Enter a date (yyyy-mm-dd) and duration
2. Choose a lift pass and lesson fee from the drop-down lists
3. Click **Add TravelPackage** to create a package

| Button | Action |
|---|---|
| Display Customers | Show the list of customers |
| Display Accommodations | Show the list of accommodations |
| Add TravelPackage | Create a package |
| List TravelPackages | Show the list of packages |
| Remove TravelPackage/s | Remove the selected packages |
| Save | Save packages to a file |
| Read | Load packages from a saved file |

## Prices

| Item | Price |
|---|---|
| Lift pass (1 day) | $26 |
| Lift pass (5 days) | $200 |
| Lesson (Expert) | $15 |
| Lesson (Intermediate) | $20 |
| Lesson (Beginner) | $25 |

## Saving Data

- Clicking **Save** opens a dialog to choose where to save the file.
- Packages are saved to a file using **serialization** (e.g. `travelpackages.dat`).
- Clicking **Read** loads a saved file and restores the previous data.

## Notes

- This program is **for learning purposes**.
