
**Abstract**

The goal of this project was to make automation script that will test all the APIs are tested for the calculator JAR.

**Background**

There are 5 APIs which need to be tested 
1. Add
2. Minus
3. Multiply
4. Divide 
5. Square Root

**Test Cases:**

All the mentioned test cases are picked considering the basic cases for all the APIs

Following are the test cases that are implemented in the automation script:

1. **Add** 
* Addition Of Two Positive Integers
* Addition Of Two Negative Integers
* Addition Of Positive And Negative Integer
* Addition Of Positive Number And Zero

2. **Minus**
* Subtraction Of Two Positive Integers
* Subtraction Of Two Negative Integers
* Subtraction Of Positve And Negative Integer
* test_SubtractionOfPositiveNumberAndZero

3. **Multiply**
* Multiplication Of Two Positive Integers
* Multiplication Of Two Negative Integers
* Multiplication Of Positive And Negative Integer
* Multiplication Of Positive Number And Zero

4. **Divide**
* Division Of Two Positive Integers
* Division Of Two Negative Integers
* Division Of Positive And Negative Integer
* Division Of Positive Number And Zero
* Division Of Zero And Positive Number

5. **Square Root**
* Square Root Of Zero
* Square Root Of Random Whole Integer
* Square Root Of Positive Float Number
* Square Root Of Positive Whole Number
* Square Root Of Negative Integer Number

**Environment**
Language- Python
Framework - Pytest
Model - API automation
Report - pytest-html

**Pre requisites:** Test System should have python 2.7+ on it

**Steps to run automation script -**
1. Go to Automation Project https://github.com/Praney/Runtastic
2. Clone it
3. cd projectname/
4. pip install -r requirements.txt
3. Install all the tools mentioned in requirements.txt
4. Run file start.sh (sh start.sh)
5. HTML Report is generated in the same project after running start.sh.

**HTML Report**

HTML report contains all the test cases which are passed and failed . All the test cases contains the key value pair where the above test cases are not running . You can check the sample report in the same repo. 