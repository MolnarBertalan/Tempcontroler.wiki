A teljes kód a [TempControlerClient.py](https://github.com/MolnarBertalan/Tempcontroler/blob/main/TempControlerClient.py) fájlban látható.

# Kliens algoritmus leírása

A szoftver fő feladata a mikrovezérlővel való kommunikáció, illetve az kapott adatok, paraméterek vizuális megjelenítése. A program képes az adott Wifi hálózaton lévő eszközre IP cím, port alapján kapcsolódni. És jelen esetben a NodeMCU kódja által elvárt formában kommunikálni.

Az adatok rögzítése érdekében a program egy Excel táblát nyit indításkor és az adatokat soronként tárolja. A program bezárása után a tábla automatikusan mentésre kerül a monitorozó programmal azonos mappába, és aznapi dátummal, óra-perccel időbélyegzett fájlnevet kap, így a gyártások könnyen visszakereshetőek. Mivel a legtöbb iparban használt számítógépen elérhető a Microsoft Office, így Excel használata megkönnyíti az adatok kezelését és megőrzését.

A fájl mentése után a megadott email címre csatolmányban elküldésre kerül az Excel tábla. Ehhez egy gmail fiók megadása szükséges küldőként. A gmail fiókban engedélyezni kell a külső programok hozzáférését.

## Globális változók

    global s      #socket

    IsConnected = False
    Exit = False

    Modequeue = myQueue("Mode", 1)
    Dataqueue = myQueue('Data',0)
    Setpointqueue = myQueue("Setpoint", 1)
    Pqueue = myQueue("P", 1)
    Iqueue = myQueue("I", 1)
    Dqueue = myQueue("D", 1)
    MSGqueue = myQueue("MSG",0)           

s változóban fogom majd tárolni a TCP/IP socket-et megvalósító objektumot. IsConnected boolean tárolja, hogy jelenleg csatlakozva vagyunk-e a serverhez. Exit boolean pedig a felhasználó kilépési szándékát jelzi.

A kliens program párhuzamosan több szálon fut. A kommunikációt megvalósító, és a GUI szálak közötti adatcserét a myQueue objektumokon keresztül valósítom meg. Egy üzenet beérkezésekor annak tartalma rögtön a megfelelő queue-be kerül.

## Osztályok 
### Paraméter osztály (26.sor)

    class param:
        def __init__(self,Setname,Getname,Value):
                self.Setname = Setname
                self.Getname = Getname
                self.Value = Value
                self.Set(-1)

        def Set(self,value):
                self.Value.set(value)

        def SetAndSend(self,NewValue):
                if IsConnected:
                    self.Set(NewValue)
                    MSGqueue.Push(str(self.Setname)+ ':' +str(self.Value.get()))
                else:
                    print('Warning: Disconnected!')

Ez az osztály a szabályzó paraméteret tárolja. A Setname és a Getname a szervernek küldendő, paraméterhez kapcsolódó setter és Getter előtagkaraktereket tárolják. A Value értelemszerűen a paraméter értékét fejezi ki.
Set paranccsal belsőleg állíthatjuk a paraméter értékét, SetAndSend parancs pedig ezt a szándékot (kommunikációs szálon keresztül) a szerverhez is eljuttatja.

### Adatpont (44.sor)

    class Datapoint:
        def __init__(self,n):
                self.Input = param('T','t',tk.StringVar())
                self.Output = param('O','o',tk.StringVar())
                self.Time = param ('N','n',tk.StringVar())
                self.Input.Set(n)
                self.Output.Set(n)
                self.Time.Set(n)

        def Check(self):
                if (float(self.Input.Value.get()) >-1 and float(self.Output.Value.get()) >-1 and float(self.Time.Value.get()) >-1):
                    print("data ready: " + self.Input.Value.get()+' '+self.Output.Value.get()+' '+self.Time.Value.get())
                    return True
                else:
                    return False

Az adatpont osztály reprezentálja a mérési adatokat. 3 paramétert tartalmaz: Idő, kimenet, bemenet. Példányosításkor ezeknek egy kezdeti értéket állít be, pl.: -1 (hiányos adat).
A Check metódus ellenőrzi, hogy az adatpont teljes-e, azaz egyik paraméter sem negatív. (ilyen adatot ugyanis nem kaphatunk a szervertől)

### myQueue osztály (61. sor)

    class myQueue:
        def __init__(self,name,n):
            self.name = name
            self.queue = Queue(maxsize = n)

        def Pull(self,buf):
            success = False
            if not self.queue.empty():
                buf = self.queue.get()
                self.queue.task_done()
                success = True
            return buf,success
    
        def Clear(self):
            print ("clearing queue: " + self.name)           
            while not self.queue.empty():
                try:
                    self.queue.get(False)
                    self.queue.task_done()
                except Empty:
                    continue

        def Push(self,value):
            if self.queue.full():
                self.queue.get()
                self.queue.task_done()
            self.queue.put(value)

Ez az osztály egy standard queue-t foglal magában aminek adhatunk nevet, és "írását", "olvasását", "ürítését" egyedi metódusok végzik.

### Excel munkafüzet kezelő (90.sor)

    class myXlsx:
            def __init__(self):
                date = datetime.now()
                date = date.strftime("%Y%m%d _%H%M")
                self.filename = 'NodeMCU ' + str(date) + '.xlsx'

                self.workbook = xlsxwriter.Workbook(self.filename)
                self.worksheet = self.workbook.add_worksheet()
                self.row = 1
                self.col =0

                self.worksheet.write(0, self.col,     "NodeMCU")
                self.worksheet.write(0, self.col+1,     date)
                self.Write('Mode','Setpoint','P','I','D','Runtime [s]','Input [u]','Output [u]')

            def Write(self,M,S,P,I,D,t,i,o):
                self.worksheet.write(self.row, self.col,     M)
                self.worksheet.write(self.row, self.col+1,     S)
                self.worksheet.write(self.row, self.col+2,     P)
                self.worksheet.write(self.row, self.col+3,     I)
                self.worksheet.write(self.row, self.col+4,     D)
                self.worksheet.write(self.row, self.col+5,     t)
                self.worksheet.write(self.row, self.col + 6,    i)
                self.worksheet.write(self.row, self.col + 7,    o)
                self.row +=1

            def close(self):
                self.workbook.close()

Példányosításkor ez az osztály egy Excel munkafüzetet nyit a jelenlegi dátummal és időponttal jelzet néven. Majd elkészíti a fejlécet, és lehetővé teszi, hogy a Write paranccsal rögzítsük az adatokat.
A close parancs pedig menti, és bezárja a munkafüzetet.

### Email osztály (120. sor)
    class myMail:
            def __init__(self,sendermail,password):
                date = datetime.now()
                date = date.strftime("%Y-%m-%d")

                subject = "Data from controling session: " + str(date)
                body = "Data from your controler is ready. Please in see attachment"
                self.sender_email = sendermail
                self.password = password

                # Create a multipart message and set headers
                self.message = MIMEMultipart()
                self.message["From"] = self.sender_email
                self.message["Subject"] = subject

                # Add body to email
                self.message.attach(MIMEText(body, "plain"))

            def AddAttachment(self,filename):
                with open(filename, "rb") as attachment:
                    part = MIMEBase("application", "octet-stream")
                    part.set_payload(attachment.read())
   
                encoders.encode_base64(part)
                part.add_header(
                    "Content-Disposition",
                    f"attachment; filename= {filename}",)

                self.message.attach(part)

            def Send(self,recmail):
                self.message["To"] = recmail
                text = self.message.as_string()
                # Log in to server using secure context and send email
                context = ssl.create_default_context()
                with smtplib.SMTP_SSL("smtp.gmail.com", 465, context=context) as server:
                    server.login(self.sender_email, self.password)
                    server.sendmail(self.sender_email, recmail, text)

Ez az osztály Egy Email üzenetet készít elő. példányosításkor megadjuk a küldő email címét és jelszavát. Később csatolmányt kapcsolhatunk a levélhez, például a mentett excel táblát, és végl a Send paranccsal az argumentumra megadott címre küldhetjük. A küldő egy Gmail fiókkal kell rendelkezzen, ahol a külső programok hozzáférése engedélyezett. [Bővebb leírás itt található.](https://realpython.com/python-send-email/)

### Grafikon vezérlő (160.sor)

A grafikon a Matplotlib könyvtár használatával áll elő.

    class mygraph:
        def __init__ (self,n,master):
            self.InputList = [0 for x in range(n)]
            self.OutputList = [0 for x in range(n)]
            self.TimeList = [0 for x in range(n)]

            self.graph = Figure(figsize=(5, 3.5), dpi=100)
            grid = pyplot.GridSpec(5, 1)
            self.InputPlot= self.graph.add_subplot(grid[:3, 0])
            self.OutputPlot= self.graph.add_subplot(grid[3:, 0])
            self.graph.set_tight_layout(True)
            
            self.InputPlot.axes.set_ylim(0,1000)
            self.InputPlot.axes.set_yticks([0,100,200,300,400,500,600,700,800,900,1000])
            self.OutputPlot.axes.set_ylim(0,100)
            self.OutputPlot.axes.set_yticks([0,10,20,30,40,50,60,70,80,90,100])

            self.canvas = FigureCanvasTkAgg(self.graph, master)

        def Animate(self,Dp,Dataready):
            if Dataready:
                self.InputList.append(float(Dp.Input.Value.get()))
                self.InputList.pop(0)
                            
                self.TimeList.append(float(Dp.Time.Value.get()))
                self.TimeList.pop(0)
                            
                self.OutputList.append(float(Dp.Output.Value.get()))
                self.OutputList.pop(0)
            
            self.InputPlot.clear()
            self.OutputPlot.clear()

            self.InputPlot.plot(self.TimeList,self.InputList,'b-')
            self.OutputPlot.plot(self.TimeList,self.OutputList,'r-')

        def Clear(self):
            self.InputPlot.clear()
            self.OutputPlot.clear()

Az osztály elkészíti az adatok ábrázolásához a grafikont. Az adatokat 3 n tagú listában tárolja, amik Az Animate funkció meghívásakor, hiánytalan adatpont esetén frissülnek. A Clear parancs törli az ábrázolt értékeket.

![grafikon](https://user-images.githubusercontent.com/77465523/104767001-bf727a80-576b-11eb-870d-ba4c17dab0fc.JPG)

### Messenger osztály (582. sor)

Az osztály a szerverrel való kommunikációért felel. A folyamatos működés érdekében külön szálon fogjuk példányosítani. A fő szállal (GUI) való kommunikációt a queue objektumokon keresztül végzi.

    class Messenger:
        def __init__(self):
            self.Dp = Datapoint(-1)
            self.switcher = {
                'M'         : lambda : Modequeue.Push(self.value),
                'P'          : lambda : Pqueue.Push(self.value),
                'I'           : lambda : Iqueue.Push(self.value),
                'D'          : lambda : Dqueue.Push(self.value),
                'S'          : lambda : Setpointqueue.Push(self.value),
                
                'T'           : lambda : self.Dp.Input.Set(self.value),
                'N'          : lambda : self.Dp.Time.Set(self.value),
                'O'          : lambda : self.Dp.Output.Set(self.value)}
 
Inicializációkor létrehozunk eg adatpont objektumot, illetve egy "dictionary"-ben eltároljuk a szervertől várható operátor karaktereket, és a hozzájuk tartozó metódusokat. például "M" operátor érkezésekor az üzenet értékét a Modequeue-re helyezzük.
               
        def SendMessage(self,message):
            time.sleep(0.05)
            message += '\n'
            global s
            s.sendall(message.encode('utf-8'))

SendMessage metódus az üzenetek szervernek történő elküldését intézi. Az üzenetek között 0,05 másodperc szünetet hagyva (háttér feladatok végrehajtásához)

        def GetMessage(self):
            char = b''
            buf = b''
            global s
            while 1:
                try:
                    char = s.recv(1)
                    
                    if '\r' == char.decode('utf-8'):
                        char = s.recv(1)
                        self.SplitMessage(str(buf.decode('utf-8')))
                        return
                    else:
                        buf += char
                except:
                    print("socket read error")
                    return

GetMessage függvény az érkező karaktereket egyesével beolvassa, és összefűzi, amíg '\r' karaktert nem kapunk. Ez jelzi az üzenet tartalmának végét. Azonban ekkor az üzenet technikailag még nem ért véget, ezért beolvasunk még egy ('\n') karaktert. Az üzenetet ezután a SplitMessage függvény választja szét az operátorra, és az értékre. 

        def SplitMessage(self,message):
            self.operator = message[0]
            self.value = message[2:]
            self.HandleMessage()

        def HandleMessage(self):
            func = self.switcher.get(self.operator,    lambda: print("Unknown Operator"))
            func()

A szétválasztott üzentet HandleMessage függvény dolgozza fel. Ez megkeresi a korábbi "Dictionary"-ben az operátort, és a hozzá tartozó metódust híjva meg.Ha nem található, akkor "Unknown Operator" üzenetet ír ki a terminálra.

        def Run(self):
            global s
            global Exit
            self.operand = ''
            self.value = ''
            
            while not Exit:
                time.sleep(0.05)
                if IsConnected:

                    buf = ''
                    success = False

                    buf, success = MSGqueue.Pull(buf)
                    while success:
                        self.SendMessage(buf)
                        buf, success = MSGqueue.Pull(buf)
                        
                    ready = select.select([s],[],[],2)
                    if ready[0]:
                        self.GetMessage()

                    if self.Dp.Check():
                        Dataqueue.Push(self.Dp)
                        self.Dp = Datapoint(-1)

A Run metódus a Messenger fő függvénye. A korábban ismertetetteket hívja meg, és a program bezárásáig fut (külön szálon).
A kapott adatpontot folyamatosan ellenőrzi, és amint az teljes, tovább küldi a fő szálnak.

### Application osztály (201. sor)

A grafikus felületet Tkinter könyvtár segítségével hoztam létre. Ezzel a könyvtárral viszonylag egyszerű kinézető interfész alkotható.
Az osztály a GUI létrehozásáért és kezelésért felel. A teljes kód feltüntetésétől, annak mérete miatt (306 sor) eltekintek, és csak a lényegesebb funkciókat ismertetem.
A program futtatásakor az osztály a következő kezelőfelületet hozza létre: 

![GUI](https://user-images.githubusercontent.com/77465523/104769104-0ca41b80-576f-11eb-9f59-7ddfd459e9d1.JPG)

A felület felső két mezőjében megadhatjuk a szerver IPcímét és a csatlakozási Portot, majd a Connect gombbal elindíthatjuk a csatlakozást. Ekkor a korábbi adatokat töröljük a grafikonról. Ezután létrejön a TCP/IP socket és megpróbálunk csatlakozni a szerverhez.

Csatlakozást követően az IsConnected változó értékét Igazra állítjuk, majd lekérdezzük az összes paramétert. 
Ezt későbbiekben a GetAll gombbal tehetjük meg. Legvégül a gomb feliratát Disconnectre állítjuk, és újboli megnyomáskor a lecsatlakozási metódus fog lefutni.

        def CD(self):
                self.graph.Clear()
                if IsConnected:
                    self.Disconnect()
                else:
                    self.Connect()
                
        def Connect(self):
                global s
                s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
                s.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
                s.settimeout(10.0)
                
                TCPIP = self.IPEntry.get()
                TCPPort = int(self.PortEntry.get())
                print("Connecting to:" + self.IPEntry.get() +"/" + self.PortEntry.get())
                try:
                    s.connect((TCPIP,TCPPort))
                except:
                    print ("Cannot connect to server")
                else:
                    self.CDButton.configure(text="Disconnect")
                    global IsConnected
                    IsConnected = True
                    self.GetAll()
                
        def Disconnect(self):
                global IsConnected
                IsConnected = False
                global s
                try:
                    s.close()
                except:
                    print ("Cannot disconnect")
                    IsConnected = True
                else:
                    self.CDButton.configure(text="Connect")

Kicsit lejjebb található Rádiógombokkal a szabályzó üzemmódját állíthatjuk be, ez alatt pedik külön mezőkben adhatjuk meg az egyes paraméterek kívánt értékét. Az értékeket a Set gombokkal állíthatjuk egyesével, vagy a SetAll gombbal egyszerre. Ezek a gombok a param osztály SetAndSend metódusát hívják meg.

A bal alsó sarokban egy manuális üzenetküldést lehetővé tevő mezőt találunk. Az ide írt szöveget továbbíthatjuk közvetlenül a szervernek. Fontos, hogy küldés előtt ellenőrizzük, hogy a 3. karaktertől kezdődő részstring floattá konvertálható-e. Így elkerülhetjük, hogy azt az üzenetet küldjük a szervernek, hogy állítsa az Output értékét "Károly"-ra.

A paramétereket 0,5 másodpercenként megpróbáljuk beolvasni a megfelelő queue objektumokból. Siker esetén frissítjük az adott mezőt. Új adatpont esetén ekkor frissül a grafikon is.

        def Close(self):
                if IsConnected:
                    self.Disconnect()
                self.workbook.close()

                global Exit
                Exit = True
                
                Modequeue.Clear()
                Dataqueue.Clear()
                Setpointqueue.Clear()
                Pqueue.Clear()
                Iqueue.Clear()
                Dqueue.Clear()
                MSGqueue.Clear()

                EmailThread = threading.Thread(target = RunEmailer, args = [self.workbook.filename])
                EmailThread.start()

                self.master.destroy()

Az Exit gombra kattintva bezárhatjuk az ablakot. Ekkor a fenti metódus fut le. Először lecsatlakozunk a szerverről, majd jelezzük a többi szál számára a kilépési szándékot. Ezt észlelve a kommunikációs száll leáll. Közben ürítjük a queue objektumokat, végül külön szálon elindítjuk az email küldő metódust.
Ez alküdli a mérési adatainkat ( az excel táblázatot) a megadott címre. Legvégül bezárul az ablak.

## Main 

    def Runmessenger():
        print ("Starting messenger")
        myMessenger = Messenger()
        myMessenger.Run()
        print ("Exiting messenger")

    def RunEmailer(filename):
        print ("Starting Emailer")
        Mail = myMail("*************","*************")
        Mail.AddAttachment(filename)
        Mail.Send("**************")
        print("Email Sent")        

    root = tk.Tk()
    root.geometry("750x420")

    app = Application(root)

    MessengerThread = threading.Thread(target = Runmessenger)
    MessengerThread.start()

    ani = animation.FuncAnimation(app.graph, app.Update, interval=500)

    app.mainloop()
    time.sleep(5)
    print ("Shutting down")

A fő programszál létrehozza a GUI ablakot, elindítja a Kommunikációs szálat, illetve az ütemezett adatfrissítést. Az ablak bezárása után 5 másodpercet vár az Email elküldéséig, majd leáll.

A szálakat indító függvények is itt lettek definiálva.