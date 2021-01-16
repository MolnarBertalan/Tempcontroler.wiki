A teljes kód a _"[TempControlerServer.ino](https://github.com/MolnarBertalan/Tempcontroler/blob/main/TempControlerServer.ino)"_ fájlban található.

# Kód leírása
A mikrokontroller programjának feladata, hogy létrehozza a WiFi-s kapcsolatot, valamint folyamatosan figyelje az ezen keresztül érkező parancsokat, és ennek megfelelően megváltoztassa a paramétereket. Emellett adott időközönként méri a hőmérsékletet és elvégzi a szükséges beavatkozást az adagolási sebesség változtatásával. Továbbá a mért, és a beavatkozó jelet továbbítsa a felügyelő szoftvernek. 

a szabályzás megvalósítására PID_v1 könyvtárat használtam: [arduino PID_v1](https://playground.arduino.cc/Code/PIDLibrary/)

## Globális változók
TCP/IP kapcsolat kezeléséhez szükséges változók:
    WiFiServer server(80);
    WiFiClient client;

    int status = WL_IDLE_STATUS;
    bool IsConnected;
    MSG message;

PID szabályzó algoritmus változói

    int Mode = 0;
    double Setpoint = 0.0000, Input=0.0000, Output=0.0000, PWM=0.0000;
    double Kp=0.0000, Ki=0.0000, Kd=0.0000;
    PID TPID(&Input, &Output, &Setpoint, Kp, Ki, Kd, DIRECT);

    unsigned long t_measured = 0;
    float measureinterval = 1;

## Setup
A kód indulásakor a beépített led 3 szor felvillan, jelezve ezzel az indulást, majd az első 20 másodpercben lehetőségünk van a serial porton keresztül egy 0/1 karakterrel megválasztani, hogy a kód Station, vagy Acces Point módban fusson. A 20 másodperc lejártakor a beépített led elalszik.

* Station módban a mikrokontroller a meghatározott WiFi hálózatra próbál csatlakozni.
* Acces Point módban saját maga hoz létre egy WiFi hálózatot amire más eszközök csatlakozhatnak.

A 20 másodperc lejárta után a mikrokontroller Acces Point módban indul.

  Serial.begin(115200);
  ESP.wdtDisable();
  pinMode(BUILTIN_LED, OUTPUT);
  pinMode(D2,OUTPUT);
  pinMode(A0,INPUT);

  analogWriteFreq(1000);
  
  for (int i = 0; i <3; i++) {
    delay(500);
    digitalWrite(BUILTIN_LED, 1);
    delay(500);
    digitalWrite(BUILTIN_LED,0);
  }

  int Ans = -1;
    Serial.println("Wifi mode? 0:AP 1:STA");
  
    do{
      delay(100);
      if (Serial.available() >0){
        Ans = Serial.read()-48;
        Serial.println(Ans);}
      if (millis() > 20000){
        Ans = 0;}
    }while(Ans != 0 && Ans != 1);

    digitalWrite(BUILTIN_LED, 1);
  
    StartServer(Ans);

A StartServer függvény a választásunknak megfelelően meeghívja a konfigurálást elvégző függvényeket(Con 28.sor vagy Broadcast 45.sor), majd elindítja a TCP/IP szervert.

## Loop
A ciklus az üzenetek küldését/fogadását és a szabályozási algoritmusokat hajtja végre.
### Mérés

    if (millis()/1000-t_measured > measureinterval){
      t_measured = millis()/1000;
      if (Mode != 0) {
        ReadInput();
        WriteOutput();
        if (client.connected()){
          UpdateClient();}}
      ESP.wdtFeed();}

A vezérlő a megadott időintervallumonként elvégzi a hőmérséklet mérését és a beállított Módtól (kikapcsolt/kézi/automatikus) függően a beavatkozó jel generálását.:

    void WriteOutput(){
      switch (Mode){
        case 0:
          break;
        case 1:
          break;
        case 2:
          TPID.Compute();
          break;}
      if (Output !=0){
        PWM = map(Output, 0, 1023, 266, 1023);}
    
      analogWrite(D2, PWM);}

    void ReadInput(){
      Serial.println("reading");
      digitalWrite(D2,LOW);
      delay(5);
      Input = analogRead(A0);
      Input = analogRead(A0);
      Serial.println(Input);}

Mérés előtt közvetlenül 5 ezredmásodpercre lekapcsoljuk a motort, hogy még kevésbé zavarja a mérési pontosságot.
Ezeket az adatokat egy időbélyegzővel együtt az UpdateClient (226.sor) függvény továbbítja a Kliensnek.
A Hálózat életben tartása érdekében ugyanilyen időközönként visszaállítjuk a watchdogtimert.

A ciklus második része a Klienstől érkező kérések feldolgozásáért felelős. 0,1s es szünetekkel folyamatosan fut.

    delay(100);
    HandleClient();
      if (client.available()){
        GetMessage();
        Serial.print("Message is: ");
        Serial.print(message.Operator);
        Serial.print(':');
        Serial.println(message.Value);
        HandleMessage();}

A HandleClient függvény (187.sor) a Kliens csatlakozási kísérleteit kezeli és e szerint állítja az IsConnected globális változót, amit a további függyvények felhasználnak. Csatlakozáskor a kliens a megszokott "Hello Client!" üzenetet kapja.

A Getmessage metódus (84. sor) az érkező üzeneteket olvassa be karakterenként. Az üzenetek végét '\n' karakter jelzi.
Az üzenet felépítése a következő: **O:V....** ahol O az üzenetben kért műveletet jelöli, V pedig a beállítandó érték.
Például "P:1.025" üzenet jelentése: állítsd a P paramétert 1,025-re
A beolvasott üzenetet szétválasztás után a Message struktórába menti.

    void GetMessage(){
      String res = "";
      bool Exit = false;
      
      do {
        char s = client.read();
        if (s != '\n'){
          Serial.println(s);
          res += s;}
        else{
          Exit = true;}
      } while (!Exit);
      
      Serial.println("Over");
      Serial.println(res);
      message.Operator = res[0];
      for (int i=2; i<=res.length();i++){
      message.Value[i-2] = res[i];}
      Serial.println(message.Operator);
      Serial.println(message.Value);}

Ezt követően a HandleMessage (105. sor) függvény kerül meghívásra ami elvégzi az operátorral jelölt műveletet egy switch...case tábla alapján.

Futás során több helyről is meghívásra kerülhet a SendMessage metódus (77.sor). Ez a kapott Operator és Value változókat összeölletszti az üzenet struktúrájának megfelelően és elküldi azt a kliens számára.