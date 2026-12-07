Fault 1: Wrong Math
Symptom: The return on line 43 was returning a number that was one thousand greater than the test assertion
Cause: The seed was being multiplied by 100 rather than 10 resulting in mgmt_port being 10803 rather than 9183
Fix: set the return to "9000 + SEED * 10 + index" rather than "9000 + SEED * 100 + index" 
Prevent: always verify your math and numbers in the future
