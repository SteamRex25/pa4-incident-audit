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

Fault 3: Missing Condition
Symptom: the second uptime rounding test was failing due to being unable to assert the uptime percentage less than 100%
Cause: there was a missing condition for uptime_percent that caused the function to return a 3 rather than 33.3.
Fix: added a condition that handled percentages lower than 100% by having up and total devide before multiplying the result by 100 to return the proper percentage
Prevent: have checks in place for all scenarios that don't cover 100% uptime or 0% uptime

Fault 4: Bad latancy devision
Symptom: the test for avg_latancy_ms was reporting an invalid assert when tested
Cause: the devision logic for the variable was incorrect resulting in a number that was smaller than expected
Fix: set the sum to devide by len(up) rather than length of records
Prevent: base devision on how many devices are up rather than the total amount of interfaces.

Fault 5: Missing Copy
Symptom: the docker file never actually copied the contents of server.py meaning functionality was lost
Cause: the copy line for server.py was missing
Fix: added it back in
Prevent: make sure the docker file copies everything you need before deploying

Fault 6: Incorrect Format
Symptom: the ports were never assigned to linkwatch resulting in the site not being available
Cause: the ports field in compose.yaml was formatted incorrectly
Fix: changed the ports field so - "8818:8818" is on the line below "ports:" instead of the same line
Prevent: check the syntax before starting anything

Fault 7: Wrong hosts specified
Symptom: the site never recieved the list of specified hosts that it needed to operate.
Cause: Site.yml had "hosts:" set to "webservers" instead of "web" as specified by invintory.ini.
Fix: changed the hosts field to contain web so it could actually grab the host list.
Prevent: check the names of every variable before testing.

Fault 8: Missing container
Symptom: there was a missing container that Ansible was expecting
Cause: compose.yaml was only configured to create one container with an incorrect name
Fix: added the second container and made sure both names were correct
Prevent: make sure all containers are created before doing anything related to testing
