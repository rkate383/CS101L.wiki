The Caesar Cipher is an encryption/decryption method that shifts the alphabet. For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A. To decrypt that cipher you simply shift by -1. It is a very simple cipher that is easily broken. We need you to write a utility that Encodes and Decodes a Cipher.  
The Rules:
  •The main program loop should ask the user if they want to:
     1. Encode a string
     2. Decode a stringo
     Q. Quit
  •If the user chooses anything other than 1, 2, or Q, they get an error and it tries again.
  •If they want to encrypt a word or sentence, ask for the phrase and then ask for the # to shift by, once you encrypt the string, output the 
   result to the user.
  •If they want to decrypt a word or sentence, ask for the string and the # of to shift by. Then display the decrypted string to the user.
  •Go back to the main menu until they select quit.

![Image 1](https://github.com/rkate383/CS101L/blob/main/Assignment%206/screenshots/Screen%20Shot%202021-10-14%20at%209.43.27%20AM.png)
![Image 2](https://github.com/rkate383/CS101L/blob/main/Assignment%206/screenshots/Screen%20Shot%202021-10-14%20at%209.43.49%20AM.png)

First the program gets whether the user wants to encode, decode, or quit. Then if the user chooses 1 the program encodes the text using the encrypt function. If user chooses 2 the program decodes the text using the decrypt function. If user chooses Q the program quits and outputs a goodbye message. If the user enters any other input the program outputs an error message and lets the user choose again. Next, the program outputs the encrypted or decrypted message and asks the user to choose again. 

![Image 3](https://github.com/rkate383/CS101L/blob/main/Assignment%206/screenshots/Screen%20Shot%202021-10-14%20at%209.42.57%20AM.png)

This output shows that the program successfully encrypts and decrypts messages and shows the error handling of the choice menu.