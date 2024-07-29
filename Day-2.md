                                **Xss cross site scripting(in testfire website) attack using "Burpsuite" tool.**

Step 1: copied the payload code from github.

Step 2: clone the copied payload in terminal and install it.

step 3: open burpsuite.
 
step 4: In burpsuite select proxy option and open the browser named chromium in the burpsuite.

step 5: search testfire website in the browser.

step 6: Go to the sign in page and fill the username and password in the field.

step 7: Start the intercept on and after give login.

step 8: Now you can see the intercept capture the login request, in the login request you can able to see the username and password.

step 9: Select them all and send to intruder and after sending to intruder add dollar($) symbol to the username and password.

Step 10: And then load payload that you have cloned from the github.

Step 11: Start Attack.

step 12: You can get the result.

![Screenshot_2024-07-15_02_17_03](https://github.com/user-attachments/assets/ccde8b7f-0967-4f54-9df9-b9006fbdcfa0)
