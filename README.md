# Mise-en-place-de-la-communication-inter-Vlan-
Créer 3 Vlan et faire communiquer 2 vlans 10 et 20 mais pas 30

# création de vlan 10 20 et 30 
Enable 
conf t
valan 10 # crée vlan 10
Name IT # donne le nom au vlan
vlan 20
name RH
vlan 30
name Commerce 
exit 

# Attribution des ports fa0//1-8 pour le vlna 10
interface range fa0/1- 8 # sélectionne les interfaces 
Switchport mode access #donne accès aux port
Switchport vlan 10 # donne accès au vlan 10
exit

# attribution des port au vlan 20

interface range fa0/9- 16
Switchport mode Access 
switchport access vlan 20
exit

# attribution des port aux vlan 30
switchport mode acess 
switchport access vlan 30
Exit 

# configuration des ports Trunk 
# supposon que  l'interface qui mène au routeur est gig0/1

interface gig0/0
Switchport mode trunk 

# configuration sur ke routeur dans le cas où on utilise le switch de L2

en 
conf t
# activation de l'interface physique 
interface gig0/0
no shutdown 
exit
# création de sius Interface pour le vlan10_IT

interface gig0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 0.0.0.31
exit

# sous interface pour vlan 20
interface gig0/0.20
encapsulation dot1q 20
ip address 192.168.20.1 0.0.0.31
exit
# sous interface pour vlan 30
interface gig0/0.30
encapsulation dot1q 30
ip address 192.168.30.1 0.0.0.31
exit

# configuration de serveur DHCP sur le routeur 
# pool pour le valan 10_IT

ip dhcp pool Vlan_IT # donne le nom de pool d'adresse 
network 192.168.10.0 255.255.255.224
default-router 192.168.10.1
dns-server 8.8.8.8
exit

# reprendre les même configuration pour les 2 autres vlan , seul les adresses ip changent 

# faite le test ping pour voir si tou va bien 
