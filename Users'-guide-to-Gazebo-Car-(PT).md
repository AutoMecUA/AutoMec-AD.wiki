Table of contents
1. [Imagem do Gazebo](#imagem-do-gazebo)
2. [Comandos](#comandos)


***


## Imagem do Gazebo
![Gazebo image](https://github.com/AutomecUA/AutoMec-AD/blob/dev/images/Gazebo_Screenshot.png)


## Comandos
Condução livre com o carro para testar: <br>
```roslaunch simulation_bringup traxxas_free_drive.launch```<br/>

Sessão para guardar dados de condução para treinar: <br>
```roslaunch simulation_bringup traxxas_drive_write.launch folder:=setX```<br/>

Treinar com os dados de uma sessão guardada: <br>
```roslaunch simulation_bringup traxxas_training1.launch folder:=setX model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_training2a.launch folder:=setX model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_training2av.launch folder:=setX model:=modelX.h5```<br/>

Condução autónoma com um modelo previamente treinado: <br>
```roslaunch simulation_bringup traxxas_drive1.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive2a.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive2av.launch model:=modelX.h5```<br/>

Condução autónoma com um modelo previamente treinado e reação aos sinais: **TODO?**<br>
```roslaunch simulation_bringup traxxas_drive_signal1.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive_signal2a.launch model:=modelX.h5```<br/>
```roslaunch simulation_bringup traxxas_drive_signal2av.launch model:=modelX.h5```<br/>

**Notas sobre os ficheiros launch/modules que estão nos pacotes bringup:** <br/>
Tem launch files que incluem os launch files dos nodes nos respectivos pacotes. Estes launch files são incluídos pelos launch files finais.<br/>
O propósito é facilitar as alterações quando um node ou um pacote muda de nome. Neste caso basta alterar os nomes dos pacotes nestes launch files.<br/>
Além disso também contem os parâmetros básicos pré-definidos para o contexto, evitando que todos os launch files finais tenham essas definições.<br/>

[Source](https://rospibot.azw.pt/automec-ad-user-commands-v02/)

