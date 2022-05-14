# Video Demo
https://youtu.be/6W3pCKUmYCo

In this video, you can see that After blinking 5 times, the game starts, and you can see the sequence play out. It blinks only one LED at a time and if the correct button is pressed then it plays back the whole sequence plus a new LED. After this, you can see that if I press the wrong button (the one for the blue LED) then it blinks 5 times to indicate I was wrong and plays the correct sequence again without any new LEDs lighting up. You can keep playing it or reset it using the RESET button on the Arduino. 

# Challenges

It was hard to implement a way to randomize the sequence and to store it correctly and display the next LED if the correct button is pressed. Visually indicating whether or not you hit the wrong button was hard as well. Furthermore, the idea was for it to be a kids toy therefore it didn't need to be something too difficult to understand and had to be intuitive.  I think this was because I was overthinking the problem and with a lot of moving parts and (at that point) no delay implemented it became harder to understand. Eventually I figured it out and adjusted the delay so that there was a clear demarcation of when there is an error and the game resets to get rid of wrong button problem.