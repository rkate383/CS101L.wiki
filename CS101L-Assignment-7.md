Write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.

![Image 1](https://github.com/rkate383/CS101L/blob/main/Assignment7/screenshots/Screen%20Shot%202021-10-23%20at%2011.55.06%20PM.png)
![Image 2](https://github.com/rkate383/CS101L/blob/main/Assignment7/screenshots/Screen%20Shot%202021-10-23%20at%2011.55.21%20PM.png)
![Image 3](https://github.com/rkate383/CS101L/blob/main/Assignment7/screenshots/Screen%20Shot%202021-10-24%20at%2012.01.32%20AM.png)
![Image 4](https://github.com/rkate383/CS101L/blob/main/Assignment7/screenshots/Screen%20Shot%202021-10-24%20at%2012.01.50%20AM.png)

The program uses functions, while loops, and try blocks to complete. The try blocks help filter out errors like ValueError and IO Errors. The program asks the user for a file and reads it. It then compares each fuel economy score and outputs the cars that fit the conditions using a new text file created by the user. 