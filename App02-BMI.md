# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
(https://github.com/kianroz122/C0453/blob/master/ConsoleAppProject/Images/App02Diagram.jpg)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/kianroz122/C0453/blob/master/ConsoleAppProject/Images/App02Screenshot.jpg)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metric - Underweight | 45kg 157cm | 18 | 18 | ok |
| 02 | Metric - Underweight | 68kg 193cm | 18 | 18 | ok |
| 03 | Metric - Healthy | 45kg 152cm | 19 | 19 | ok |
| 04 | Metric - Healthy | 90kg 193cm | 24 | 24 | ok |
| 05 | Metric - Overweight | 59kg 152cm | 25 | 25 | ok |
| 06 | Metric - Overweight | 97kg 193cm | 29 | 26 | ok |
| 07 | Metric - Obese | 70kg 152cm | 30 | 30 | ok |
| 08 | Metric - Obese | 97kg 180cm | 34 | 30 | ok |
| 09 | Metric - Obese level 2 | 93kg 152cm | 35 | 40 | ok |
| 10 | Metric - Obese level 2 | 97kg 154cm | 39 | 40 | ok |
| 11 | Metric - Obese level 3 | 93kg 152cm | 40 | 40 | ok |
| 12 | Metric - Obese level 3 | 97kg 154cm | 42 | 40 | ok |
| 13 | Imperial - Underweight | 100lbs 62inch | 18 | 18 | ok |
| 14 | Imperial - Underweight | 150lbs 76inch | 18 | 18 | ok |
| 15 | Imperial - Healthy | 100lbs 60inch | 19 | 19 | ok |
| 16 | Imperial - Healthy | 200lbs 76inch | 24 | 24 | ok |
| 17 | Imperial - Overweight | 130lbs 60inch | 25 | 25 | ok |
| 18 | Imperial - Overweight | 215lbs 72inch | 29 | 26 | ok |
| 19 | Imperial - Obese | 215lbs 71inch | 30 | 30 | ok |
| 20 | Imperial - Obese | 175lbs 60inch | 34 | 30 | ok |
| 21 | Imperial - Obese level 2 | 215lbs 65inch | 35 | 40 | ok |
| 22 | Imperial - Obese level 2 | 200lbs 60inch | 39 | 40 | ok |
| 23 | Imperial - Obese level 3 | 215lbs 61inch | 40 | 40 | ok |
| 24 | Imperial - Obese level 3 | 215lbs 60inch | 42 | 40 | ok |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. So the user can input stones metres and feet rather than inches centimetres and lbs
2. A loop so the user can rerun the program by choice
3. An opportunity for the user to close the program or rerun by choice
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation