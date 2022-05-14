# Program development
```
void flash(short freq){
  setPinDirection(OUTPUT); /// We're activating the LEDS now
  for(int i = 0; i < 5; i++){
    writeAllPins(HIGH);
    beep(50);
    delay(freq);
    writeAllPins(LOW);
    delay(freq);
  }
}
```
This code is used to blink all the LEDs 5 times to indicate the beginning of the game. The speed at which the LEDs blink is inversely proportional to the value set in freq. There is also a beep that plays at a frequency of 50 if the speaker is connected. This part of the code plays after we set all the pins for the LEDs and the speaker.

```
void Reset(){
  flash(500);
  curLen = 0;
  inputCount = 0;
  lastInput = 0;
  expRd = 0;
  btnDwn = false;
  wait = false;
  resetFlag = false;
}

void Lose(){
  flash(50);  
}
```

The methods play respectively when the player chooses to reset or when they lose. Reset is called when a user loses multiple times, and the program just restarts while the lose method only flashes all the LEDs very fast (keep in mind the smaller the number in the flash method the faster they flash).

```
void playSequence(){
  for(int i = 0; i < curLen; i++){
      Serial.print("Seq: ");
      Serial.print(i);
      Serial.print("Pin: ");
      Serial.println(sequence[i]);
      digitalWrite(sequence[i], HIGH);
      delay(500);
      digitalWrite(sequence[i], LOW);
      delay(250);
    } 
}
```

This is the method that plays the sequence. The sequence contains which LED needs to be lit up. After each LED lights up, there is a delay of half a second and then it is switched off for a quarter of a second. The curLen is determined by how many times consecutively the user gets the button right. For each sequence they get correct, the curLen increases by one. 

```
void DoLoseProcess(){
  Lose();             // Flash all the LEDS quickly (see Lose function)
  delay(1000);
  playSequence();     // Shows the user the last sequence - So you can count remember your best score - Mine's 22 by the way :)
  delay(1000);
  Reset();            // Reset everything for a new game
}
```

This method occurs after the user loses too many times and is used to call the reset method.

```
if(!wait){                                  
    setPinDirection(OUTPUT);                      
    
    randomSeed(analogRead(A0));                   
    sequence[curLen] = pins[random(0,noPins)];    
    curLen++;                                    
    
    playSequence();                               
    beep(50);                                     
    
    wait = true;                                  
    inputTime = millis();                        
  }
```

This part plays when it is the Arduino's turn. We use the deterministically random seed method which uses a seed to determine random numbers. The analogRead from the A0 port is used as the seed. This is used to generate a sequence of "random" numbers which is used to determine which pins light up. The length of the sequence goes up and the Arduino plays out the sequence to replicate.

```
if(millis() - inputTime > PLAYER_WAIT_TIME){  
      DoLoseProcess();                            
      return;
    }      
        
    if(!btnDwn){                                 
      expRd = sequence[inputCount];              
      Serial.print("Expected: ");                
      Serial.println(expRd);                     
      
      for(int i = 0; i < noPins; i++){           
        if(pins[i]==expRd)                        
          continue;                              
        if(digitalRead(pins[i]) == HIGH){         
          lastInput = pins[i];
          resetFlag = true;                       
          btnDwn = true;                          
          Serial.print("Read: ");                 
          Serial.println(lastInput);              
        }
      }      
    }
```
If the user does not press any buttons for a certain amount of defined time (PLAYER_WAIT_TIME) then we declare that the user has lost. In case a button is pressed, we calculate what the correct button to be pressed is in expRd. If the LED button matches, then we go to the next iteration to check the next button. Otherwise, we set the resetFlag to true and have the Arduino do the sequence again without checking the other button presses (this also saves on power consumption since we go out of the loop as soon as the wrong button is pressed. The PLAYER_WAIT_TIME is also another power saving measure. 

```
if(digitalRead(expRd) == 1 && !btnDwn)        
    {
      inputTime = millis();                     
      lastInput = expRd;
      inputCount++;                               
      btnDwn = true;                             
      Serial.print("Read: ");                    
      Serial.println(lastInput);                  
    }else{
      if(btnDwn && digitalRead(lastInput) == LOW){  
        btnDwn = false;
        delay(20);
        if(resetFlag){                             
          DoLoseProcess();                          
        }
        else{
          if(inputCount == curLen){                
            wait = false;                           
            inputCount = 0;                        
            delay(1500);
          }
        }
      }
    }
```

The if statement executes provided the correct button is pressed. Since the sequence is random, it will prevent the program from doing the same thing over and over again. We also increment the count of the number of correct inputs which helps us also increase the amount of the sequence that needs to be played out. 

If the correct button is not pressed (the second mistake) and the button is released, then we go through the reset process. The else statement within the else is used to check if has the player finished repeating the sequence. If so, this will make the next turn the program's turn and we Reset the number of times that the player has pressed a button so that the next time it is the players turn we can check all the way from the beginning if the correct numbers are being entered. 