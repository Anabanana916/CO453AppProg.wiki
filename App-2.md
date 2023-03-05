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

### UML Class Diagram

## Testing

### Unit Testing
![image](https://user-images.githubusercontent.com/114746439/222980571-ac4b9a74-1bd8-44dc-8c3c-780eb920b5cb.png)


### Black Box
Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Metres and KG | weight = 80 KG, height = 1.9 metres | BMI = 22.16 | BMI = 22.16  | Results as expected
02 | Stone and Feet | weight = 16 stone, height = 6 feet | BMI = 30.38 | BMI = 30.38  | Results as expected
03 | Negative input | weight = -9 KG | Invalid input. Please enter a number greater than 0 | Invalid input. Please enter a number greater than 0  | Results as expected
04 | Underweight | weight = 8 stone, height = 1.8 metres | You are underweight | You are underweight | Results as expected
05 | Normal | weight = 80 KG stone, height = 6 feet | You are normal weight | You are normal weight | Results as expected
06 | Overweight | weight = 100 KG, height = 1.6 metres | You are overweight | You are overweight | Results as expected
07 | Obese Class 1 | weight = 100 KG, height = 1.8 metres | You are obese class one | You are obese class one | Results as expected
08 | Obese Class 2 | weight = 120 KG, height = 1.8 metres | You are obese class two | You are obese class two | Results as expected 
09 | Obese Class 3 | weight = 135 KG, height = 1.8 metres | You are obese class three | You are obese class three  | Results as expected 

<p><em></em></p><!--EndFragment-->
</body>
</html>



<p><em>The student should add five limitations or useful extensions that could be added to the application</em></p>
<ol>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
</ol><!--EndFragment-->
</body>
</html>