Aplicatie android pentru controlul unui robot bazat pe Raspberry Pi4

Acest proiect reprezinta o lucrare de licenta ce vizeaza dezvoltarea unui sistem robotizat mobil, multifunctional, capabil sa efectueze monitorizarea calitatii aerului si supraveghere video inteligenta. Sistemul integreaza o arhitectura hibrida (Raspberry Pi 4B + Arduino Uno) si este controlat printr-o aplicatie Android, oferind interactiune multimodala: tactila, vocala si prin gesturi. 
Obiectivul principal a fost depasirea limitarilor platformelor educationale prin crearea unui robot, capabil de procesare de imagine in timp real si analiza a datelor.

Interfata robot : 

<img width="447" height="881" alt="image" src="https://github.com/user-attachments/assets/9e93a5ab-4d47-4229-bf7d-5a69d5ee19c5" />

Meniu principal :

<img width="448" height="862" alt="image" src="https://github.com/user-attachments/assets/6f6a6d63-c664-486d-84c0-7e7f2e98bea2" />

Interfata control robot:


1.Controlul miscarii robotului:
Aceasta sectiune include butoane dedicate controlului direct al propulsiei robotului prin Arduino Uno (via Raspberry Pi). Butoanele sunt aranjate in butoane directionale. Fiecare buton trimite o cerere HTTP catre serverul Flask, care o redirectioneaza catre Arduino prin comunicatie seriala UART.
ex: Buton "inainte" : Activeaza miscarea inainte a robotului prin cele 4 motoare DC. Endpoint asociat: /misca_inainte. 
Implementare: Trimite comanda "inainte" catre Arduino, care ajusteaza PWM pentru motoare.
Monitorizarea ambientala prin Senzor MQ-9 ( cel de gaz)
Indicator "Date gaz" :
Afiseaza valorile PPM in timp real (actualizat la 2 secunde). Endpoint: /gas_data. Implementare: Categorii "sigur" (<100 PPM), "avertizare" (100-300), "pericol" (>300), cu notificari push pentru alerte.

<img width="433" height="874" alt="image" src="https://github.com/user-attachments/assets/41c1ead4-6bb5-43dd-8039-03fd74e58e9d" />

2.Procesare imagine si flux video
Interfata include un viewer pentru fluxul live de la Camera Module v3, cu butoane pentru selectarea modurilor de procesare (folosind OpenCV pe Raspberry Pi).
ex: Buton "Flux camera":
Deschide dialogul pentru vizualizarea fluxului video in timp real. Implementare: incarca URL-ul /flux_camera intr-un WebView, cu reimprospatare la 5 secunde pentru continuitate. Fluxul este optimizat la 30 FPS, cu bufferizare pentru latenta minima. Feedback: Afisare live a imaginii procesate.
Buton "Mod RGB" (implicit:
Afiseaza imaginea in culori naturale. Endpoint: /seteaza_mod?mode=rgb.
Buton "Mod Alb/Negru":
Converteste la grayscale folosind formula ITU-R BT.709. Endpoint: /seteaza_mod?mode=alb_negru. Implementare: cv2.cvtColor pentru tonuri de gri. ( Util pentru conditii de lumina slaba.)

<img width="284" height="498" alt="image" src="https://github.com/user-attachments/assets/de7c2d60-59e6-4dcc-9620-2013daea5891" />

3.Control prin gesturi
butonul switch care activeaza "Recunoastere gesturi":
Activeaza/dezactiveaza modul gesturi. Endpoint: /activeaza_mod_gest sau /dezactiveaza_mod_gest. Implementare: Foloseste MediaPipe pentru detectarea mâinilor. Gesturi recunoscute: Doua degete (inainte), pumn (inapoi), un deget (stânga/dreapta), palma (oprire).

<img width="426" height="867" alt="image" src="https://github.com/user-attachments/assets/f253f620-a829-4da2-9e7a-cf2c895c1952" />

4.Control prin comenzi vocale
Butonul "Control Vocal":
Deschide dialogul vocal. Implementare: Deschide un dialog cu buton microfon.
Buton "Microfon":
Porneste recunoasterea vocala. Implementare: SpeechRecognizer in româna ("ro-RO"), cu comenzi precum "inainte", "stânga", "opreste". Mapate la endpoint-uri similare controlului de la butonul 1.

<img width="424" height="863" alt="image" src="https://github.com/user-attachments/assets/7d8fc762-2217-49a2-a88b-2a66329d2c09" />

5.Functionalitati speciale (captura si transmitere)
Buton "captura fotografie":
Captureaza o imagine. Endpoint: /captureaza_fotografie. 
Implementare: Salveaza JPEG local pe telefon si pe Raspberry Pi; apoi ai optiunea de trimitere aceea fotografie prin email via SMTP/JavaMail. 
Feedback: Mesaj "Fotografie capturata si salvata".
Buton "inregistreaza Video" (Start/Stop):
Porneste/opreste inregistrarea. Endpoint: /porneste_inregistrare si /opreste_inregistrare. 
Implementare: Salveaza MP4 local; Feedback: Mesaj "inregistrare pornita/oprita".

<img width="423" height="864" alt="image" src="https://github.com/user-attachments/assets/2039254e-bd06-4757-8c05-829a1df78f6a" />


Arhitectura:
Unitate centrala de procesare – Raspberry Pi 4B (procesare imagine + server Flask) :
            Functioneaza ca "creierul" robotului.
            Ruleaza un server Flask pentru API REST si streaming video prin HTTP/WebSocket.
            Gestioneaza procesarea imaginilor folosind OpenCV si MediaPipe (Recunoastere gesturi).
            comunica cu aplicatia android prin wifi.

Control motoare si senzori – Arduino Uno + driver L298N
            Controleaza direct driverele de motor (L298N) si sistemul de propulsie 4WD.
            Citeste datele analogice de la senzorul de gaz MQ-9.
            Gestioneaza afisajul local OLED pentru feedback vizual (ex. ochi animati).
            Comunica cu Raspberry Pi prin protocol seriala.
            
<img width="810" height="693" alt="image" src="https://github.com/user-attachments/assets/0d52c10d-fdc1-4e76-902d-b286e298a222" />
<img width="1398" height="280" alt="image" src="https://github.com/user-attachments/assets/dd09aca6-057a-4178-b210-a68c495746f6" />

Monitorizare ambientala:
Senzor gaz – MQ-9 (conectat la Arduino, valori trimise catre Raspberry pi)
            Utilizeaza senzorul MQ-9 pentru detectarea monoxidului de carbon si a gazelor inflamabile.
            Conversie in timp real a valorilor ADC in PPM (parts per million).
            Alertare vizuala in aplicatie
<img width="920" height="252" alt="image" src="https://github.com/user-attachments/assets/e2ea47ea-8481-46bc-b304-dd50f512a05a" />
<img width="738" height="96" alt="image" src="https://github.com/user-attachments/assets/808d3ef6-d0a1-45b3-88c4-638f9dec1917" />
<img width="1225" height="497" alt="image" src="https://github.com/user-attachments/assets/da70432f-2765-4a8e-8d9c-d4ce29b23e50" />

Interfata locala – Ecran OLED 1.3" cu expresii animate
            Ecran OLED montat pe robot care simuleaza expresii faciale (clipeste, priveste stanga/dreapta) in functie de actiuni.
            
<img width="494" height="659" alt="image" src="https://github.com/user-attachments/assets/0fa1905d-1133-4834-abff-80bf6f874f96" />

Comunicare – Server Flask pe Raspberry Pi + aplicatie Android (HTTP/WebSocket)
Aplicatie android – dezvoltata in Android Studio (Java/Kotlin)

Decizii de proiectare
De ce Raspberry Pi 4 + Arduino in loc de ESP32-CAM?
Initial, proiectul a fost conceput pe baza unui ESP32-CAM. Totusi, in timpul dezvoltarii, au fost identificate limitari care au dus la o refacere a arhitecturii.

<img width="990" height="994" alt="image" src="https://github.com/user-attachments/assets/96b3c10b-e3d3-4f05-a553-f6b5f23b1cbc" />
<img width="1199" height="693" alt="image" src="https://github.com/user-attachments/assets/38b61cbd-18be-40be-8717-a9b391363af5" />
Calitatea camerei ESP32-CAM:
<img width="568" height="597" alt="image" src="https://github.com/user-attachments/assets/797a76b9-da93-4508-be51-d1dae2d9ce36" /> 

 Calitatea camerei Camera Module v3:
<img width="680" height="519" alt="image" src="https://github.com/user-attachments/assets/b9930b84-cdf5-43bc-9554-efab1e5b48f6" /> 


Aplicatia Android
Interfata utilizator a fost dezvoltata folosind Material Design din Androidstudio.
            streaming: webView optimizat pentru latenta (<300ms).
            comunicare: cereri HTTP catre serverul Flask.
            securitate: autentificare pentru accesul la comenzile robotului.


Instalare si configurare:
Pentru a pune sistemul in functiune, se vor urmarii acesti pasi in ordine
1.Pornirea Hardware 
            Asigura-te ca Raspberry Pi 4 este alimentat (la bateria externa).
            Asigura-te ca Arduino Uno este alimentat (la bateriile Li-Po).
            Asteapta 30-60 de secunde pentru ca sistemul de operare (Raspberry Pi OS) sa porneasca complet.
            
2.Pornirea serverului
acceseaza terminalul Raspberry Pi (direct sau prin SSH) si ruleaza scriptul principal al serverului. Acesta va initializa camera, comunicarea cu Arduino si va deschide portul pentru conexiune
Dupa rulare, scriptul va genera si afisa in terminal Adresa IP locala a robotului (ex: 192.168.1.X)

3.Conectarea clientului:
Acum ca serverul ruleaza si asteapta conexiuni:

Deschide proiectul in Android studio (sau instaleaza aplicatia pe telefon).
            Lanseaza aplicatia.
            Mergi la meniul de setari conexiune.
            Introdu Adresa IP generata anterior de Rpi Pi si Portul 5000.
            -Apasa conectare.
Daca totul este configurat corect, vei primi mesajul "Conectat cu succes" si vei vedea fluxul video de la camera.
