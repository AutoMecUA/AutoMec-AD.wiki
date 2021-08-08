Table of contents
1. [Imagem do Gazebo](#imagem-do-gazebo)
2. [Comandos](#comandos)


***


## Imagem do Gazebo
![Gazebo image](https://github.com/AutomecUA/AutoMec-AD/blob/dev/images/Gazebo_Screenshot.png)


## Comandos
Condução livre com o carro para testar <br>
```roslaunch simulation_bringup traxxas_free_drive.launch```

Sessão para guardar dados de condução para treinar <br>
```roslaunch simulation_bringup traxxas_drive_write.launch folder:=setX```

Treinar com os dados de uma sessão guardada <br>
```roslaunch simulation_bringup traxxas_training1.launch folder:=setX model:=modelX.h5```

Condução autónoma com um modelo previamente treinado <br>
```roslaunch simulation_bringup traxxas_drive1.launch model:=modelX.h5```

Condução autónoma com um modelo previamente treinado e reação aos sinais **TODO?**<br>
```roslaunch simulation_bringup traxxas_drive_signal1.launch model:=modelX.h5```


[Source](https://rospibot.azw.pt/automec-ad-user-commands-v02/)