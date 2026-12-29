# Promotion Application

**Language:** Java  
**GUI framework:** Java Swing  
**Type:** Desktop graphical application

## Overview

The Promotion Application provides a graphical interface for selecting a fruit product and one of two promotional choices. The user can request the selected item's price, add prices to a running total, clear the invoice area and exit the application.

## Features

- Fruit options: Banana, Orange, Papaya and Citrus.
- Two promotional choices: First and Second.
- Price button appends the selected fruit and option to the invoice.
- First choice uses the price R12.99; second choice uses R8.99.
- TotalPrice displays the accumulated total.
- Clear empties the invoice text area and clears radio-button selections.
- Exit closes the application.

## Technical concepts

- Java Swing components (`JFrame`, `JPanel`, `JLabel`, `JRadioButton`, `JButton`, `JTextArea`).
- Layout managers (`BorderLayout`, `FlowLayout`).
- `ButtonGroup` for mutually exclusive selections.
- Event-driven programming with `ActionListener` and `ActionEvent`.
- Conditional logic and running-total calculation.

## Main class

The supplied source uses the class name `promodtion` (spelling preserved from the source). The file should therefore be named `promodtion.java` unless you rename the class and file together.

## Run

Open the project in NetBeans or another Java IDE, ensure the source is in the `assignment2` package, then run the `promodtion` class.

The source declares:

```java
package assignment2;
```

If compiling from the directory above `assignment2`, use:

```bash
javac assignment2/promodtion.java
java assignment2.promodtion
```

## Screenshots

Add screenshots of:
1. The application when first opened.
2. A selected fruit and promotion choice.
3. The invoice after pressing Price and TotalPrice.

Save screenshots in a `screenshots/` folder and embed them here when available.

## Notes

The current implementation treats a missing fruit selection as the Citrus branch and a missing first-choice selection as the second choice. A useful future improvement is to validate that both selections have been made before adding a price. The Clear action currently clears the invoice and radio selections but does not reset the running total; consider resetting `total` there if that is the intended behaviour.
