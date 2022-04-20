## CONFIGURATION
toutes les étapes de configuration ont été décrites [ici](https://github.com/Pourbaix/ProjetAdminII/wiki/Analyse-service-DNS)

## ORGANISATION DES FICHIERS
l'ensemble des fichiers nécessaire a la configuration se trouve dans  [ce repertoire](https://github.com/Pourbaix/ProjetAdminII/tree/main/SOA%20EXTERNE). 
on a donc:
1. le dockerfile
```FROM ubuntu:bionic 
#image ubuntu

#mise a jour image et installation de bind9 
RUN apt-get update \
  && apt-get install -y \
  bind9 \
  bind9utils \
  bind9-doc 

# activation IPv4
RUN sed -i 's/OPTIONS=.*/OPTIONS="-4 -u bind"/' /etc/default/bind9

# copie des fichiers de configuration de la machine locale vers image docker
COPY named.conf /etc/bind/ 
COPY l2-5.ephec-ti.be /etc/bind/ 

#ouverture du port 53 en udp de image
EXPOSE 53/udp 

#demarrage du serveur dns 
CMD named -g


  ```

2.fichier de configuration
```
options {
	directory "/etc/bind";

	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };

	// If you want to allow only specific hosts to use the DNS server:
	allow-query { any; };

	// Specify a list of IPs/masks to allow zone transfers to here.
	//
	// You can override this on a per-zone basis by specifying this inside a zone
	// block.
	//
	// Warning: Removing this block will cause BIND to revert to its default
	//          behaviour of allowing zone transfers to any host (!).
	allow-transfer {
		none;
	};

	// If you have problems and are behind a firewall:
	//query-source address * port 53;

	pid-file "/var/run/named/named.pid";

	// Changing this is NOT RECOMMENDED; see the notes above and in
	// named.conf.recursive.
	allow-recursion { none; };
	recursion no;
};

#Zone locale
zone "l2-5.ephec-ti.be" {
    type master;
    file "/etc/bind/l2-5.ephec-ti.be";
};
© 2022 GitHub, Inc.


```

3. fichier de zone
```

$TTL  604800
@        IN    SOA     ns.l2-5.ephec-ti.be. kouetcheu.ephec.be (
                                  2021060809         ; Serial
                                  43200      ; Refresh
                                  7100      ; Retry
                                  2419200     ; Expire
                                  86300 )    ; Negative Cache TTL
;
@           IN     NS      ns.l2-5.ephec-ti.be.
@           IN     MX      10 mail
;
ns          IN      A       176.96.231.186
b2b         IN      A       176.96.231.186
www         IN      A       176.96.231.186
mail        IN      A       176.96.231.186
sip         IN      A       176.96.231.186
_sip._udp.l2-5.ephec-ti.be. 86400	SRV	0	0	5060	sip
_sip._tcp.l2-5.ephec-ti.be. 86400	SRV     0	0	5060	sip
;
smtp        IN      CNAME    mail
imap        IN      CNAME    mail

;


```


## APERCU DES RESULTATS

![dig sur NS](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/DNS%20NS.png)

![](https://github.com/Pourbaix/ProjetAdminII/blob/main/images/dns%20checker%20web.png)



