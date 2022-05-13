# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![Activity Diagram](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/app02.png)
### UML Class Diagram (10 Marks)
![class diagram](https://github.com/Maryammm24/CO453-apps/blob/master/ConsoleAppProject/class%20diagram%202.PNG)

## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 152.4, weight = 45.5 | BMI = 19 |  |  |
| 02 | Underweight max | height = 154.9, weight = 47.1 | BMI = 19 |  |  |
| 03 | Underweight max | height = 157.4, weight = 50 | BMI = 20 |  |  |
| 04 | Underweight max | height = 160, weight = 52.3 | BMI = 20 |  |  |
| 05 | Underweight max | height = 162.5, weight = 54.5 | BMI = 20 |  |  |
| 06 | Underweight max | height = 165.1, weight = 56.8 | BMI = 20 |  |  |
| 07 | Underweight max | height = 167.6, weight = 59.1 | BMI = 21 |  |  |
| 08 | Underweight max | height = 170.1, weight = 61.4 | BMI = 21 |  |  |
| 09 | Underweight max | height = 172.7, weight = 63.6 | BMI = 21 |  |  |
| 10 | Underweight max | height = 175.2, weight = 65.9 | BMI = 21 |  |  |
| 11 | Underweight max | height = 177.8, weight = 68.2 | BMI = 18 |  |  |
| 12 | Underweight max | height = 180.3, weight = 70.5 | BMI = 21 |  |  |
| 13 | Underweight max | height = 5'5, weight = 160 | BMI = 26 |  |  |
| 14 | Underweight max | height = 5'6, weight = 165 | BMI = 26 |  |  |
| 15 | Underweight max | height = 5'7, weight = 170 | BMI = 26 |  |  |
| 16 | Underweight max | height = 5'8, weight = 175 | BMI = 26 |  |  |
| 17 | Underweight max | height = 5'9, weight = 180 | BMI = 26 |  |  |
| 18 | Underweight max | height = 5'10, weight = 185 | BMI = 26 |  |  |
| 19 | Underweight max | height = 5'11, weight = 190 | BMI = 26 |  |  |
| 20 | Underweight max | height = 6'0, weight = 195 | BMI = 26|  |  |
| 21 | Underweight max | height = 6'1, weight = 200 | BMI = 26 |  |  |
| 22 | Underweight max | height = 6'2, weight = 205 | BMI = 26 |  |  |
| 23 | Underweight max | height = 6'3, weight = 210 | BMI = 26 |  |  |
| 24 | Underweight max | height = 6'4, weight = 215 | BMI = 26 |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation

1. To allow the user to add more information about themselves for a more accurate result, such as race and gender.
2. To add a link or tips to lose or gain weight depending on the result of the calculation.
3. To allow the user to put two decimal points to prevent long numbers.
4. To send an error if the user has added an invalid value in the BMI.
5. To give more information to the user after they receive their result as it could be beneficial.