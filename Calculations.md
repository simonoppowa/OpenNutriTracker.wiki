# Calculations
This wiki page describes important internal calculations within the OpenNutriTracker application. It is there to help you understand how things like the daily calorie target and macronutrient distribution are calculated. 

## Table of Contents

1. [Introduction](#introduction)
2. [Total Daily Energy Expenditure (TDEE)](#)
3. [Metabolic equivalent of task (MET)](#)
4. [Macronutrients Distribution]()
5. [Body Mass Index (BMI)]()


### Introduction
Internal calculations are based on recommendations from scientific institutions such as the World Health Organization (WHO) or the Institute of Medicine (IOM).

### Total Daily Energy Expenditure (TDEE)
The equation for energy intake is based on the concept of TDEE, which is the amount of energy an individual uses in a day. (The app adds all calories used by workouts seperately)
To calculate TDEE, the application uses the ["Institute of Medicine (IOM) equation"](https://en.wikipedia.org/wiki/Institute_of_Medicine_Equation). The IOM equation for estimating energy expenditure varies based on age, gender, weight, height, and physical activity level. Below is a generalized representation of the equations:

- **Men**: Cal/day = 662 - (9.53 × age in years) + PA × [(15.91 × weight in kg) + (539.6 × height in m)]
  
- **Women**: Cal/day = 354 - (6.91 × age in years) + PA × [(9.36 × weight in kg) + (726 × height in m)]

Where PA (Physical Activity coefficient) is:

- Sedentary: 1.0
- Low Active: 1.12
- Active: 1.27
- Very Active: 1.45

### Metabolic equivalent of task (MET)
- TODO

### Macronutrients Distribution
- TODO

### Body Mass Index (BMI)
- TODO
