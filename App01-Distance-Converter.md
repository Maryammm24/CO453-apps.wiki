# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Output an error message for an invalid distance entered
4. Convert that distance into feet
5. Output the equivalent distance in feet
6. Input a distance in feet and convert it to miles     
7. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

8. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
9. Prompt the user to select which unit to convert to (Miles, feet or Metres)
10. Convert the from distance entered into the to distance using the selected units.
11. Output the distance in the to distance units.     

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram

![Activity Diagram](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/Activity%20diagram.png)
### Class Diagram

![Class Diagram](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/class%20diagram.PNG)

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data

![Screen Shot](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/Screenshot1.PNG)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![Screenshot](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/Screenshot2.PNG)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screenshot](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/Screenshot3.PNG)
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ✔️|
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ✔️|
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 |✔️ |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 |✔️ |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 |✔️ |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 |✔️ |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message |System.FormatException: 'Input string was not in a correct format.' |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message |Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message |Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |

## Evaluation

1. To allow multiple conversions.
2. To allow the user to save the conversions for future uses.
3. To allow a wider range of conversion units.
4. To allow the system to have a valid input which restarts the program after an error.
5. To have an exit button to go to the other conversions. 