Skills needed to complete this Lab
●Understand create, append, remove items from lists.
Weighted Grades We’s going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the user's score.  The tests are 60% of a students grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments. The mean is the average.  To calculate the mean you would sum all the values and divide by the number of values.  If the values we want a mean for are 5, 8, 4, 9 then the mean is𝑚𝑒𝑎𝑛=(5+8+4+ 9) / 4In this case our mean is 6.5The standard deviation is calculated by taking each value and subtracting the mean and squaring the value.  Divide the sum of those values by the number of values, and take the square root of that result.  Using the example above𝑠𝑡𝑑=√(5−6.5)2+(8−6.5)2+(4−6.5)2+(9−6.5)24Std is 2.06155281...Work on one thing at a time, and build it up slowly as you get each portion working. Some Additional items to think about.●When entering scores,it must be a valid number (afloat)and cannot be less than zero.  ( we’ll allow scores greater than 100 however )●If you try to remove a score and it is not in the list of scores, then warn the user that it could not be removed.●If there are no scores for one of thecategories, then you can’t calculate the avg, std, etc.  instead display n/a for those values.

![code1](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/code1.PNG)

![code 2](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/code2.PNG)

![code 3](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/code3.PNG)

![Code running 1](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/run1.PNG)

![code running 2](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/Caprun2ture.PNG)

![code running 3](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/run3.PNG)

![code running 4](https://github.com/johniscool1/COMPSCI101L/blob/main/week9/screenshots/run4.PNG)