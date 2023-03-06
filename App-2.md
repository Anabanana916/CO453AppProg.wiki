# App02: Body Mass Index Calculator

## Description

Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range.

The main ones are:

1. Children.
2. Pregnant women.
3. Muscle Builders.
4. BAME: Black, Asian and other minority ethnic groups.

## Features

1. Output a heading and a introduction explaining the application</li>
2. Prompts the use to enter their weight and height.</li>
3. Calculates and displays their BMI value.
> BMI = (weight in kg) / (height in metres)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status (illustrated below):

WHO Weight Status | BMI kg/m2
-- | --
Underweight | < 18.50
Normal | 18.5 - 24.9
Overweight | 25.0 - 29.9
Obese Class I | 30.0 - 34.9
Obese Class II | 35.0 - 39.9
Obese Class III | >= 40.0

## Design

### UML Activity Diagram

![image](https://user-images.githubusercontent.com/114746439/222982095-246355d8-65ae-4bb6-a8e6-9d22e0d82dac.png)

### UML Class Diagram

![image](https://user-images.githubusercontent.com/114746439/222990385-659d7afd-6494-4a78-957e-32260b27d4ee.png)

## Testing

### Unit Testing
![image](https://user-images.githubusercontent.com/114746439/222980571-ac4b9a74-1bd8-44dc-8c3c-780eb920b5cb.png)


### Black Box
Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Low UnderWeight | weight = 60 KG, height = 1.9 metres | BMI = 16.62 | BMI = 16.62  | Results as expected
02 | High UnderWeight | weight = 65 KG, height = 1.9 metres | BMI = 18.01 | BMI = 18.01 | Results as expected
03 | Low Normal | weight = 70 KG, height = 1.9 metres | BMI = 19.39 | BMI = 19.39 | Results as expected
04 | High Normal | weight = 90 KG , height = 1.9 metres | BMI = 24.93 | BMI = 24.93 | Results as expected
05 | Low Overweight | weight = 95 KG , height = 1.9 metres | BMI = 26.32 | BMI = 26.32 | Results as expected
06 | High Overweight | weight = 105 KG, height = 1.9 metres | BMI = 29.09 | BMI = 29.09 | Results as expected
07 | Low Obese Class 1 | weight = 110 KG, height = 1.9 metres | BMI = 30.47 | BMI = 30.47 | Results as expected
08 | High Obese Class 1 | weight = 125 KG, height = 1.9 metres | BMI = 34.63 | BMI = 34.63 | Results as expected
09 | Low Obese Class 2 | weight = 135 KG, height = 1.9 metres | BMI = 36.01 | BMI = 36.01 | Results as expected
10 | High Obese Class 2 | weight = 140 KG, height = 1.9 metres | BMI = 38.78 | BMI = 38.78 | Results as expected
11 | Low Obese Class 3 | weight = 145 KG, height = 1.9 metres | BMI = 40.17 | BMI = 40.17 | Results as expected
12 | High Obese Class 2 | weight = 160 KG, height = 1.9 metres | BMI = 44.32 | BMI = 44.32 | Results as expected
13 | Low UnderWeight | weight = 8 stone, height = 6 feet | BMI = 15.19 | BMI = 15.19  | Results as expected
14 | High UnderWeight | weight = 9 stone, height = 6 feet | BMI = 17.09 | BMI = 17.09 | Results as expected
15 | Low Normal | weight = 10 stone, height = 6 feet | BMI = 18.99 | BMI = 18.99 | Results as expected
16 | High Normal | weight = 12 stone, height = 6 feet | BMI = 22.79 | BMI = 22.79 | Results as expected
17 | Low Overweight | weight = 14 stone, height = 6 feet | BMI = 26.58 | BMI = 26.58 | Results as expected
18 | High Overweight | weight = 15 stone, height = 6 feet | BMI = 28.48 | BMI = 28.48 | Results as expected
19 | Low Obese Class 1 | weight = 16 stone, height = 6 feet | BMI = 30.38 | BMI = 30.38 | Results as expected
20 | High Obese Class 1 | weight = 18 stone, height = 6 feet | BMI = 34.18 | BMI = 34.18 | Results as expected
21 | Low Obese Class 2 | weight = 19 stone, height = 6 feet | BMI = 36.08 | BMI = 36.08 | Results as expected
22 | High Obese Class 2 | weight = 21 stone, height = 6 feet | BMI = 39.87 | BMI = 39.87 | Results as expected
23 | Low Obese Class 3 | weight = 22 stone, height = 6 feet | BMI = 41.77 | BMI = 41.77 | Results as expected
24 | Low Obese Class 3 | weight = 24 stone, height = 6 feet | BMI = 45.57 | BMI = 45.57 | Results as expected

## Evaluation

1. UI

An addition I could make to the application is to impliment a UI system. Whilst text based systems are usually faster to run due to no demand for graphics, they're not as simple and user friendly as applications with a UI. Having a UI would allow for a user to easily enter details for the BMI calculator and the details regarding groups that fall outside of accurate statistics for the BMI calculator would not have to be reprinted over and over again when a calculation is being done. It could just be displayed seperate to the calculation. 

2. Interchangable Calculations

Whilst the brief called for metric and imperial, I feel my method of allowing the user to select the either of two seperate height and weight measurements makes for a more flexible experience for the user. My BMI calculator does not restrict a user to only having a calculation done in feet and stone or metres and KGs. It can be a mix and still get an accurate result.

3. Limited Accuracy

![image](https://user-images.githubusercontent.com/114746439/222986617-410f1346-541b-4997-90ae-e6770f1e6723.png)

Whilst I can enter metres with decimals to get an accurate calculation for height (as with KGs), I cannot do the same with stone and feet. Due to there being 14 pounds in a stone and 12 inches in height, having the user enter a decimal would not yeild accurate results. 14.5 stone is not the same as 14 stone and 5 pounds. I did attempt a calculation (see screen shot above) that would allow the user to enter both pounds and inches and have them converted so the BMI calculation could factor them in. However, I had issues and was missing something that would have made it work and kept having errors. If I were to redo this application, I would like to have found the correct solution to this issue. Possibly having both the stone and feet options having a second input where the user could enter the pound and inches which could then be added on. Or I could have just used pounds instead of stone or added them as seperate choices for the user.

4. Multiple Calculations and Close Application

Much like the previous application, I implemented code so the user can close the program and start a new calulation once their current option is finished as opposed to the application shutting itself down. Giving the user a little more control.

5. If Else and Switch

With the calculator, I wanted to try to use only Switch statements. However, I struggled to work out how to set up specific parameters with switch statements in the same fashion I was able to use the If Else statements. Large If Else statements can get messy and if they embed it can cause problems in the code which will be hard to find and resolve the issue. Switch staments keep things a little tidier and reduce margins for error.