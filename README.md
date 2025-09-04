# led-pisca C++ code

int led1=9;
int led2=12;
  
  void setup(){

  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
}

void loop(){
  for (int i = 0; i < 10; i++){
    
    digitalWrite(led1,HIGH);
    digitalWrite(led2,LOW);
    delay(500);
    
    digitalWrite(led1,LOW);
    digitalWrite(led2,HIGH);
    delay(500);
}
delay(1000);
}
