                                                 **Crunch - To generate password combination**


Step 1: Open your linux terminal go to the root and type "sudo apt install crunch" and install it.

![Screenshot at 2024-07-27 10-35-48](https://github.com/user-attachments/assets/f68c02b3-218f-4e5b-bc76-6cb9fbf6712b)

Step 2: After installing it, type the command "crunch 7 10 1234567890 -t dine@@@ -o wordlist-output.txt" and run it.

![Screenshot at 2024-07-27 10-36-16](https://github.com/user-attachments/assets/5ede8232-72ef-42b6-8878-f744065f5bae)

Step 3: Now open the text file that you have created and see the 1000 combinations of password.
  
![Screenshot at 2024-07-27 10-36-38](https://github.com/user-attachments/assets/8fa6156c-991c-4a12-a04d-0f98d2d3eb10)


                                                     **John the Ripper**


Step 1: open your terminal and using touch command create a text file and make the text file into a zip file with password protected. 

Step 2: Next in your terminal run the command "zip2john mv.zip>zip_hash.txt", now you can see a hash file created in your system. 

Step 3: Finally run the command "john --format=zip zip_hash,txt", now you can see the password that you have assigned to the zip file.

![image](https://github.com/user-attachments/assets/8d58f459-661c-48f4-b976-1029ccb93603)

![image](https://github.com/user-attachments/assets/accd4b72-f0e1-4ff6-8a62-4ffbd4aca70c)



