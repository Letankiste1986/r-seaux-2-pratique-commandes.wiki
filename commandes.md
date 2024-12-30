-mettre les ip, masque, default gateway et dns server sur S1-SRV-01 et DMZ-SRV-01 (attention ils sont dans 2 réseaux différents)

-mettre les hostname sur tous les switch et router : 
* en
* conf t
* hostname S1-SW-01(par exemple)

-sur les switchs(S1-SW-01, S1-SW-02,S1-CSW-01), définir et nommer les vlan:
* vlan 10
* name PROD
* vlan 90
* name SERVER
* vlan 100
* name IT

**ATTENTION: sur la DMZ, il faut pas toutes les mettre (voir consignes)**

-attribuer des ports physiques aux vlan (**pas la DMZ, c'est un peu différent, voir plus tard**):

* int f0/1 (interface)
* switchport mode access
* switchport access vlan 90 (vlan reliée(s) au switch) 
* int g0/1 (interface vers le **router**
* switchport mode trunk

**ATTENTION**

avant de faire ces commandes (ci dessus)
-aller sur le router S1-RT-01, sur l'interface g0/1 et mettre la commance no shutdown
* int g0/1
* no shutdown

-attribuer des ports physiques aux vlan sur la DMZ:

* int f0/1
* switchport mode access
* switchport access vlan 90
* int g0/1
* switchport mode trunk
* switchport trunk allowed vlan 1, 90, 100 (**voir consignes :** seuls VLAN autorisées sur le trunk: 1, 90 et 100.)

-sur S1-CSW-01:
* int vlan 10
* ip add 10.25.10.254[adresse de la vlan que vous configurez (ici vlan 10)]255.255.255.0 [masque de la vlan que vous configurez]
* no shutdown
* int vlan 90
* ip add 10.25.90.254 255.255.255.0
* no shutdown
* int vlan 100
* ip add 10.25.100.254 255.255.255.0
* no shutdown

-quand vous avez fait ca:
* ip routing
* int vlan 10
* ip helper-address 10.25.90.11(adresse du serveur(S1-SRV-01), a rajouter pour la vlan 10 et la vlan 100(puisque la vlan 90 est le serveur)
* int vlan 100
* ip helper-address 10.25.90.11(la meme adresse, le serveur dhcp ne change pas)

-ensuite connexion avec le router:
* int g1/0/24
* no switchport
* ip add 10.25.0.253 255.255.255.248 (adresse de core2distribution et le masque est comme ca car /29)

-maintenant on configure S1-RT-01:

* int g0/0/0
* ip add 200.0.0.100 255.255.255.0
* no shutdown
* int g0/0
* ip add 10.25.0.254 255.255.255.0
* no shutdown

-pour l'interface g0/1 (tjrs sur S1-RT-01) c'est un peu différent car vous avez une interface et plusieurs vlan. On doit donc la diviser en sous adresses.

*int g0/1.1(.1 car vlan 1, non utilisée mais présente, se référer aux consignes)
* encapsulation dot1Q 1(1 pour vlan 1)
* ip add 172.25.1.0 255.255.255.0
* no shutdown
* int g0/1.100(.100 car on fait la vlan 100)
* encapsulation dot1Q 100(10 car vlan 100)
* ip add 172.25.100.0 255.255.255.0
* no shutdown
* int g0/1.90(.90 car vlan 90)
* encapsulation dot1Q 90(car vlan 90)
* ip add 172.25.90.0 255.255.255.0
* no shutdown
* exit

-faire la connectivité entre S1-CSW-01 et S1-RT-01, ici a l'aide d'ospf mais cela pourrait être rip a l'exam:

(tjrs sur S1-RT-01)

* router ospf 1
* network 10.29.0.248 0.0.0.7 area 0(pour l'ip, c'est celle du réseau core2distribution et pour le masque, c'est un /29 donc 255.255.255.248 mais vous devez faire 255.255.255.255 - le masque qui est ici 255.255.255.248 ce qui vous donne 0.0.0.7 et pour area 0 bah c'est juste comme ca)
* network 172.25.90.0 0.0.0.255
* network 172.25.100.0 0.0.0.255
* passive-interface g0/1.1(les interface qui sont pas connectées a un router)
* passive-interface g0/1.90
* passive-interface g0/1.100
* defaut-information originate(parce que c'est lui **le plus proche d'internet**, sorte de masque par défaut pour dire "c'est lui qui est connecté a internet")
* exit
* ip route 0.0.0.0 0.0.0.0 200.0.0.254

-opération a répéter sur S1-SW-02:

* router ospf 1
* network 10.25.0.248 0.0.0.7 area 0
* network 10.25.10.0 0.0.0.255 area 0
* network 10.25.90.0 0.0.0.255 area 0
* network 10.25.100.0 0.0.0.255 area 0
* network 10.25.1.0 0.0.0.255(non utilisé mais présent, voir consignes)
* passive-interfaces vlan 10(ici c'est les vlan, jsp pourquoi)
* passive-interfaces vlan 90
* passive-interfaces vlan 100

ensuite dhcp sur S1-SRV-01:

**ATTENTION: les ip sur les screenshot ne sont pas les memes car je n'avais pas le meme "exam" que benjamin**

pour le vlan 10:

![image](https://github.com/user-attachments/assets/4a672ff3-8115-43ba-bb59-3538aed77e98)

pour le vlan 100:

 
![image](https://github.com/user-attachments/assets/6c9d71b7-67ca-4072-aeb9-acc4019a7f97)

-ensuite les dns(voir consignes):


![image](https://github.com/user-attachments/assets/e3a3295f-be3f-4886-99b0-025ceda50ef3)


![image](https://github.com/user-attachments/assets/469931cb-67c1-400e-930d-517611454b95)


![image](https://github.com/user-attachments/assets/549f2599-82ca-42bd-b67a-3c36d1ba2af4)



-Attention, il faut rajouter qq chose dans la partie isp (ISP-SRV-01):

![image](https://github.com/user-attachments/assets/b74a1bdf-68c3-4913-9bf0-4621dd44bfb4)

- a faire sur PROD-01 et IT-01, activer le dhcp (c'est mieux de le faire 2 fois pour etre sur que ca marche)

![image](https://github.com/user-attachments/assets/9d7b1701-846f-4391-bcba-6e3ac2da1cec)

-il faut maintenant faire la nat(se référer aux consignes):
je n'ai pas les mêmes réseaux, remplacez simplement le 29 par un 25

![image](https://github.com/user-attachments/assets/afc35cbd-e063-4635-a5a3-3502db6d55c9)

-sur S1-RT-01

* int go/0
* ip inside nat(on précise qui est à l'intérieur et qui est à l'extérieur de la nat)
* int g0/0/0
* ip nat outside
* int g0/1.1
* ip nat inside
* int g0/1.90
* ip nat inside
* int g0/1.100
* ip nat inside
* exit
* access-list 1 permit 10.25.0.0 0.0.255(masque à l'envers: /16 donc 255.255.0.0 => 255.255.255.255 - 255.255.0.0 = 0.0.255.255)
* access-list 1 permit 172.25.0.0 0.0.255.255
* ip nat inside source list 1 interface g0/0/0 overload

utilité de la commande précédente d'apres chat gpt:

![image](https://github.com/user-attachments/assets/1d58b481-6767-4889-87f0-f5a3d2ba2c5a)

* ip nat inside source static tcp 172.25.90.10 80 200.0.0.100 80 (la j'ai pas capté) 

-maintenant il reste les mots de passe et ssh:

sur S1-SW-01:

* int vlan 100
* ip add 10.25.100.241 255.255.255.0
* no shutdown
* exit
* ip default-gateway 10.25.100.254
* ip domain-name formation.lab
* crypto key generate rsa (1024)
* username admin secret cisco
* line console 0
* password cisco
* login
* exit
* ip access-list standard permit_it
* permit 10.25.100.0 0.0.0.255
* permit 172.25.100.0 0.0.0.255
* exit
* line vty 0 15
* transport input ssh
* login local
* acces-class permit_it in
* exit
* ip ssh version 2





=> meme chose sur S1-SW-02

sur DMZ-SW-01

* int vlan 100
* ip add 172.25.100.241 255.255.255.0
* exit
* ip default-gateway 172.25.100.254
* ip domain-name formation.lab
* crypto key generate rsa (1024)
* username admin secret cisco
* line console 0
* password cisco
* login
* exit
* ip access-list standard permit_it
* permit 10.25.100.0 0.0.0.255
* permit 172.25.100.0 0.0.0.255
* exit
* line vty 0 15
* transport input ssh
* login local
* acces-class permit_it in
* exit
* ip ssh version 2



-sur S1-RT-01

* ip domain-name formation.lab
* crypto key generate rsa (1024)
* username admin secret cisco
* line console 0
* password cisco
* login
* exit
* ip access-list standard permit_it
* permit 10.25.100.0 0.0.0.255
* permit 172.25.100.0 0.0.0.255
* exit
* line vty 0 4(de 0 a 4 car router)
* transport input ssh
* login local
* acces-class permit_it in
* exit
* ip ssh version 2



-sur S1-CSW-01

* ip domain-name formation.lab
* crypto key generate rsa (1024)
* username admin secret cisco
* line console 0
* password cisco
* login
* exit
* ip access-list standard permit_it
* permit 10.25.100.0 0.0.0.255
* permit 172.25.100.0 0.0.0.255
* exit
* line vty 0 4(de 0 a 4 car router/switch de couche 3)
* transport input ssh
* login local
* acces-class permit_it in
* exit
* ip ssh version 2





