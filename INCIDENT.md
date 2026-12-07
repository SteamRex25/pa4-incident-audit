Fault 1: Wrong Multiplication
Symptom: The return on line 43 was returning 10803 instead of 9183
Cause: The seed was being multiplied by 100 rather than 10 resulting in mgmt_port being 10803 rather than 9183
Fix: set the return to "9000 + SEED * 10 + index" rather than "9000 + SEED * 100 + index" 
Prevent: always verify your math and numbers in the future

Fault 2: Divide instead of Multiply
Symptom: the return on line 38 was returning 1 instead of 100
Cause: the up and total variables inside uptime_percent were being devided rather than multiplied
Fix: multiply the two variables to get the proper percentage
Prevent: check equations to make sure you have the right math
