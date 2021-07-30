**NOTE**: This guide is undergoing completion and adjustments. Any sort of errors are expected.

 
## Hardware Requirements ( outside the material already in Automec’s inventory)
 
1. Laptop (Linux)
 
2. Laptop charger
 
3. Smartphone with ROS-Mobile installed
 
4. Smartphone charger
 
Note1: before starting the work with the car it is necessary to check if the car
batteries are charged, with one of 3 ways.
1. Using the charger with the built in mode to battery check
 
2. Using the external battery checker
 
3. Plugging in to the car, turning the ESC ON and checking the lights( if it is blinking slow red then it needs to charge)
 
Note2: the text editor usually used is *gedit* 
 
Note3: the terminal usually used is *terminator* 
 
## Accessing EDUROAM ( on ubuntu ) 
 
![net](https://github.com/DanielCoelho112/AutoMec-AD/blob/joy2/users_guide_md/Net.png)

## ROS cheatsheet
![ROS1](https://github.com/DanielCoelho112/AutoMec-AD/blob/joy2/users_guide_md/ROS1.png)
 
## Setting up the manual driving
 
### Laptop-smartphone communication (Using ROS-Mobile)
 
#### Step 1
To drive the car the laptop + smartphone need to be connected to the same wifi network. In practice this means creating an hotspot on the smartphone and accessing that same network from the laptop.
Now that the PC and Smartphone are one the same network they can communicate using ROS-MOBILE

#### Step 2
To set up ROS-Mobile:

  1. Copy the parts not crossed out of the ip configurations from the following screenshot:
[Ros ip configs image]

  2. In your laptop's terminal, type `hostname -I`. Write the output (your laptop's private ip) in the master url's textbox.

  3. Input your phone's private ip (the one where the ROS-Mobile app is running on). If you don't know how to get it, go to (Get_Private_Ip_Link)[https://www.makeuseof.com/tag/find-ip-address-mobile-smartphone/] or search the web for other similar articles.

  4. Set up widgets: TODO -> Write the widgets configuration instructions

#### Step 3
Check if the connection is working and the PC is getting the steering/velocity values.
After running roscore [Explain the roscore complete command?], run:
  `rostopic echo android_input`
This shows the twist messages the master (laptop) is receiving.

**Notes:**
* If the goal is to test the car with constant linear velocity then it's necessary to check if the ROS-Mobile is sending values that make sense, for example, using only 1 joystick is not enough to make the linear velocity ( Y-axis) constant, **so 2 joysticks are needed**.
* You should not change sessions in the same work session.


## Changing the car batteries

(PT)
Para começar é importante ter em atenção que o carregador usado, o Charger APC-1, já tem na sua 
memória o programa específico para carregar as Absima GreenHorn 5000mAh de 7.4V (deve ser só ligar o 
carregador à corrente e à bateria, iniciar o processo de carga e imediatamente começa a carregar), é 
também importante deixar as baterias a carregar dentro da bolsa específica para o armazenamento das 
baterias e longe de materiais inflamáveis. Para além disso, é aconselhável ligar o carregador antes de o ligar 
à corrente ou à própria bateria. 

Início do processo de carga (ver Fig. 1):
1. Ligar o carregador Charger APC-1 à corrente usando o cabo da entrada 8 (entrada de AC, se for 
carregado com DC usar entrada 9); 
2. Ligar o cabo balance ao carregador (entrada 7); 
3. Conectar a bateria ao adaptador balance na entrada de 3 pinos (Fig.2); 
4. Fazer a ligação entre bateria e carregador (entradas 6) com o cabo de alimentação 
principal,tendo o cuidado de respeitar as cores no carregador, caso contrário irá aparecer uma 
mensagem no LCD do carregador após o início da carga para inverter a polaridade (REVERSE 
POLARITY); 
5. Selecionar os parâmetros corretos para a carga da bateria, começar por selecionar o tipo de 
bateria (LIPO Battery), 2 células (2 S), 5000mAh (C = 5000mAh) e 0.8 A usando os botões START 
and STOP e mais e menos para gravar e passar para o próximo parâmetro e aumentar e diminuir
os valores de cada parâmetro. As baterias devem ser carregadas no BALANCE MODE para 
garantir que as células têm a mesma tensão; 
6. Finalmente, basta carregar no botão START durante 2 segundos e é iniciado o processo de 
carga. 