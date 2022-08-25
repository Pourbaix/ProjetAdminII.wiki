# CONFIGURATION 
Les étapes de configuration sont décrites [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Analyse-service-voIP)

# ORGANISATION DES FICHIERS
L'ensemble des fichiers de configuration se trouve dans le répertoire suivant [here](https://github.com/Pourbaix/ProjetAdminII/tree/main/voip/fichiers).

 
Les plus importants sont : 

1. **sip.conf** : il s'agit du fichier de config global
```
[general]
language=fr
allow = ulaw
udpbindaddr=0.0.0.0     ; Ecoute UDP sur toutes les interfaces sur le port
tcpenable=yes           ; Activer connexions TCP
tcpbindaddr=0.0.0.0     ; Ecoute TCP sur toutes les interfaces sur le port
context=incoming
allowguest=yes          ; autorise les appels depuis un autre demaine
srvlookup=yes           ; Activer la recherche DNS pour les appels sortants
externip= 135.125.106.81  ; Adresse IP du VPS
localnet= 192.168.0.1
localnet=  135.125.106.81
bindport=5060
videosupport = yes
transport = udp , tcp
nat = yes

```

2. **users.conf** : Dans ce fichier on crée tous nos futurs utilisateurs

```
[WoodyToys](!)                      ; Nom du template
type = friend                       ; Type d'objet SIP (friend = utilisateur)
host = dynamic                      ; Vous pouvez vous connecter a ce compte SIP a partir de n’importe quelle adresse IP
dtmfmode = rfc2833                  ; Mode du DTMF
disallow = all                      ; Interdit tous les codecs
allow=ulaw                          ; Autorise les différents codec
allow=alaw
allow=speex
allow=gsm
allow=h261
allow=h263
allow=h263p
allow=h264                       
callwaiting = yes                   ; L’utilisateur peut mettre des appels en attente
callwaitingcallerid = yes
cancallforward = yes
callreturn = yes
transfer = yes                      ; L’utilisateur peut transférer des appels
canpark = yes                       ; L’utilisateur peut mettre des appels dans le parking
hasvoicemail = yes                  ; L’utilisateur possède une boîte vocale 
qualify = yes   
threewaycalling = yes  
callgroup = 1
pickupgroup = 1

[100](WoodyToys)                    ; Numéro SIP et Template utilisé
fullname = Directeur	     ; Nom complet de l'utilisateur
username = directeur                ; Nom d'utilisateur
secret = password                   ; Mot de passe
mailbox = 100                       ; N° de boîte vocale
context = Direction                 ; Contexte de l’utilisateur

[101](WoodyToys)
fullname = Secretaire
username = secretaire
secret = password
mailbox = 101
context = Direction

[200](WoodyToys)
fullname = Compta Secondaire 
username = comptaSecondaire
secret = password
mailbox = 120
context = Compta

[201](WoodyToys)
fullname = Comptable1
username = comptable1
secret = password
mailbox = 120
context = Compta

[202](WoodyToys)
fullname = Comptable2
username = comptable2
secret = password
mailbox = 120
context = Compta

[300](WoodyToys)
fullname = Service Commercial 
username = servicecom
secret = password
mailbox = 130
context = Commercial

[301](WoodyToys)
fullname = Commercial1
username = commercial1
secret = password
mailbox = 131
context = Commercial

[302](WoodyToys)
fullname = Commercial2
username = commercial2
secret = password
mailbox = 132
context = Commercial

[400](WoodyToys)
fullname = Atelier 
username = atelier
secret = password
mailbox = 110
context = Atelier

```
 
3. **voicemail.conf** ce fichier permet de mettre en place un boite vocale pour chaque utilisateur
```
[general]
format=wav49|gsm|wav
serveremail=asterisk                 
attach=yes                          
te?
skipms=3000
maxmsg=100                            ; Nombre max de message sur la Voicemail. Si elle est pleine, il n'est pas possible de rajouter des messages
minsecs=2                             ; Durée minimum d'un message
maxsecs=0                             ; Durée max d'un message. "0" = pas de limite
maxsilence=10                         
silencethreshold=128                  ; Seuil de silence
maxlogins=3                           ; Nombre max d'erreur de login
emaildateformat=%A, %B %d, %Y at %r   ; format par défaut
pagerdateformat=%A, %B %d, %Y at %r
review=no                             ; Désactive la réécoute de son message avant l'envoi.
saycid=yes                            

sendvoicemail=yes                    

[voicemail]                           ; Boites voicemail par utilisateurs
100=>1234, Direction
101=>1234, Secretariat
110=>1234, Atelier
130=>1234, Commercial
131=>1234, Commercial1
132=>1234, Commercial2
120=>1234, Comptabilite
121=>1234, comptabilite1
122=>1234, comptabilite2


[compta_vm]                           ; Boites voicemail partagées
120=>1234, Comptabilite
121=>1234, comptabilite1
122=>1234, comptabilite2
```

4. **extensions.conf**: C'est dans ce fichiers qu'on décrit le comportement du serveur. Il contient notre dialplan
```
[general]         ;contexte par defaut
static=yes
writeprotect=no
clearglobalvars=no


[Direction]       ;[nom_du_contexte_spécifié_dans_users.conf]
;tous les utilisateurs peuvent faire sonner leur poste, proposer de laisser un message et racrocher 
;exten => extension_de_l’utilisateur_appelé, priorité, action(parametres_action)
exten => 100,1,Dial(SIP/${EXTEN},40)
exten=>100,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 100,3,Hangup()

exten => 105,1,Dial(SIP/${EXTEN},40, tT)                ; le paramètre tT permet de transferer un appel vers une autre extension
exten=>105,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 105,3,Hangup()

exten=>123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)  ;extension a appeler pour acceder a ses voicemail
exten=>123,2,Hangup()


exten => _2XX,1,Goto(Compta,${EXTEN},1)                 ;si un utilisateur de ce contexte appelle un numero de 3 chiffre commencant par 2 il pourra se connecter aux utilisateurs du contexte compta
exten => _3XX,1,Goto(Commercial,${EXTEN},1)
exten => _4XX,1,Goto(Atelier,${EXTEN},


; Appel à l'exterieur
exten => _.,1,Dial(SIP/${EXTEN},20,t)


[Atelier]
exten => 400,1,Dial(SIP/${EXTEN},40)
exten=>400,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 400, 3,Hangup()

exten=>123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)
exten=>123,2,Hangup()

exten => _1XX,1,Goto(Direction,105,1)
exten => _2XX,1,Goto(Compta,${EXTEN},1)
exten => _3XX,1,Goto(Commercial,${EXTEN},1)

; Appel à l'exterieur
exten => _.,1,Dial(SIP/${EXTEN},20,t)


[Compta]
exten => 200,1,Dial(SIP/200&SIP/201&SIP/202,40)                     ;tout les postes de ce contexte sonnent en meme temps
exten=>200,2,VoiceMail(120@VoiceMail&121@VoiceMail&122@VoiceMail)   ;tout les postes de ce contexte partagent une voicemail
exten => 200, 3,Hangup()

exten => 201,1,Dial(SIP/${EXTEN},40)
exten=>201,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 201, 3,Hangup()

exten => 202,1,Dial(SIP/${EXTEN},40)
exten=>202,2,VoiceMail(${EXTEN}@compta_vm)
exten => 202, 3,Hangup()

exten=>123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)
exten=>123,2,Hangup()

exten => _1XX,1,Goto(Direction,101,1)
exten => _3XX,1,Goto(Commercial,${EXTEN},1)
exten => _4XX,1,Goto(Atelier,${EXTEN},1)

; Appel à l'exterieur
exten => _.,1,Dial(SIP/${EXTEN},20,t)

[Commercial]
exten => 300,1,Dial(SIP/${EXTEN},40)
exten => 300,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 300, 3,Hangup()

exten => 301,1,Dial(SIP/${EXTEN},40)
exten => 301,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 301, 3,Hangup()

exten => 302,1,Dial(SIP/${EXTEN},40)
exten=>302,2,VoiceMail(${EXTEN}@VoiceMail)
exten => 302, 3,Hangup()

exten=>123,1,VoiceMailMain(${CALLERID(num)}@VoiceMail)
exten=>123,2,Hangup()

exten => _1XX,1,Goto(Direction,105,1)
exten => _2XX,1,Goto(Compta,${EXTEN},1)
exten => _4XX,1,Goto(Atelier,${EXTEN},1)

; Appel à l'exterieur
exten => _.,1,Dial(SIP/${EXTEN},20,t)





[incoming]

exten => contact,1,Goto(Direction,101,1)

```


# APERCU DES RESULTATS
Sur l'image suivante on peut voir un appel entre le directeur et la secretaire
![](https://github.com/Pourbaix/ProjetAdminII/blob/main/voip/sip%20conf.png)
