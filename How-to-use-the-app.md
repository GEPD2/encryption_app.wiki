Welcome to the encryption_app wiki!
How to use the app:
1) After running (python3 <path_of_file>/encryption_app.py) the app will start running and a window will open
   it will have 5 choices (1 affine, 2 caesar, 3 vigener , 4 md5 and 5 sha512) all these options are buttons that will transfer you
   to the right window.
2) When you tap the caesar encoding button you will have 2 text inputs with white colour,the one on top is for the message and the other one 
   is for the key you want to provide (limititations for the key,it must be greater that 0 and it must be equal or less than 25.
   You can encode data (otherwise encrypt the message), decode a message (decrypt it) and to do frequency analysis on it.
   Also,every new window has a button called back which returns you to the main menu.
3) When you tap the affine encoding button you open a new window that has 3 text inputs (the biggest one on the left is for the message you 
   want to encrypt or decrypt,the on next to it it has a label under it and it's the first key and the next one is the second key)
   There are also 2 buttons, encode to encrypt the message and the decode to decrypt the message,the frequency analysis button and the back
   button as mentioned before.
4) Now that you got used to the windows i will call each new action as window from now on (eg when you tap the button called vigener 
   encoding i will mention it vigener window,the md5 window and sha512 window). SO in the vigener window you will see 2 text inputs (the 
   one on the left which is the biggest one is for the message and the second one is for the key word). The are also the same buttons that
   were mentioned before and they do the same things but the algorithm changes and so the results too.
5) On the md5 window you will see only one text input which is for some fast data (fast data are those you don't take too much time and 
   effort to type (if you can type a whole book without a problem in this text input the you are free to do so). There are 6 buttons, the
   the first one on the left is the back button which bring you back to the main window,the second button called hash data which hashes the 
   data you put in the text input field. The third button called compare hash with hashed file it checks if the data that you put (i hope
   you put the hashed data to the text input) and the buttons compares the 2 hashes if are the same and it tells you if the are or not.
   The fourth button called compare hash from unhashed file, it hashes the data from the file and it compares it with the hashed data
   you provide to the text input. The fifth button called hash from file and store in new it first needs the file that it's going to take
   the data and then the folder you want to save the new file (the name of the result will be md5_results.txt). The final button for this
   window is called compare files with hashes which it truly does what it says, you choose the files and then it compares the hashes.
6) On the final window which is the sha512, it has 6 buttons too,the first one is the back button (it's mentioned above), the second one 
   named hash data it does exactly whatever it says (it hashes the data with sha algorithm 512, the third one called compare hash with 
   with hashed file, it does exactly the same thing as the one mentioned on md5 window but with sha algorithm. The fourth button
   named hash from file and store in new, it does exactly whatever it says (it's also mentioned on md5) and guess what, it hashes data from
   a file and it stores it to another and the result file name will be sha512_results.txt. The last button called compare files with hashes
   it compares 2 files that you choose (if their hashes are the same) the files must have hashed data stored and not regular one.
7) For mobile everything is the same so no further explanation needed. If you find any bag feel free to tell me here with a pull request
   or even if you have an idea to upgrade the app and put more algorithms or choices.



