### Este guia comenta por partes a aplicação motion_estimator_test da biblíoteca rgbd_rtk

- importação
- main
- estruturados utilizados
- execução

---

## **importação de bibliotecas**

```cpp
#include <cstdio>
#include <cstdlib>
#include <Eigen/Geometry>
#include <opencv2/core/core.hpp> 
#include <opencv2/highgui/highgui.hpp>
#include <opencv2/imgproc/imgproc.hpp>

#include <geometry.h>
#include <config_loader.h>
#include <rgbd_loader.h>
#include <event_logger.h>
#include <klt_tracker.h>
#include <motion_estimator_ransac.h>
#include <reconstruction_visualizer.h>
```

**cstdio** - Realizar input e output

**cstdlib** -  define várias funções de propósito geral, incluindo gerenciamento de memória dinâmica, geração de números aleatórios, comunicação com o ambiente, aritmética de inteiros, pesquisa, classificação e conversão.

**eigen** - oferece suporte a rotações 2D 3D

**opencv2** - permite o uso da infraestrutura de computação vizual

**Core** - contém os tipos básicos de objetos e suas operações

**highgui** - utilizada para gerar a interface que exibe as imagens

**imgproc** - módulo de processamento de imagens que pode ser usado para transformações, filtros, reconhecimento de bordas

**geometry** - define o 3D (profundidade) correspondente a dado ponto 2D

**config_loader** - carrega as configurações de acordo com o indicado pelo arquivo de config

**rgbd_loader** - carrega todas as imagens e imagens de profundidade contidos no dataset indicado pelo config

**event_logger** - registra as saídas do terminal e salva elas em um arquivo para facilitar a leitura

**klt_tracker** - responsável pelo rastreamento de pontos

**motion_estimator_ransac** - define os dados 3D de cada ponto 2D

ransac - significa que ele pega esses pontos randomicamente e só valida se o erro entre eles for aceitável

**reconstruction_visualizer** - constrói a visualização 3D da estimativa de movimento da câmera

## Função Main

---

Recebe *argc* que contém a quantidade de argumentos que foram passados ao chamar o programa e recebe *argv* que contém os argumentos, um para cada string passada na linha de comando.

---

1 if - (se a quantidade de argumentos recebidos em *argc* forem diferentes de 2 imprimir):

"[motion_estimation_test.cpp] Usage: %s <path/to/config_file.yaml>\n"

```cpp
if(argc != 2)
	{
		logger.print(EventLogger::L_INFO, "[motion_estimation_test.cpp] Usage: %s <path/to/config_file.yaml>\n", argv[0]);
		exit(0);
	}
```

1 for - ( laço de repetição que vai de 0 até a quantidade máxima de imagens)

```cpp
for(int i = 0; i < loader.num_images_; i++)
```

```cpp
loader.getNextImage(frame, depth); //carregar imagem
*curr_cloud = getPointCloud(frame, depth, intr);//salva os pontos de quadros anteriores
tracker.track(frame);[//](//rastreia)rastreia a movimentação na núvem de pontos
```

2 if - (condicional que funciona a partir da segunda imagem)

```cpp
if(i > 0)
```

```cpp
trans = motion_estimator.estimate(tracker.prev_pts_, prev_cloud,tracker.curr_pts_, curr_cloud);// instancia objeto
pose = pose*trans;//Define a nova pose multiplicando pose pela tranformação calculada pelo pose estimation
```

2 for - (laço que parte de 0 até a quantidade de pontos na imagens)

```cpp
for(size_t k = 0; k < tracker.curr_pts_.size(); k++)
```

```cpp
{
Point2i pt1 = tracker.prev_pts_[k];
Point2i pt2 = tracker.curr_pts_[k];
circle(frame, pt1, 1, CV_RGB(255,0,0), -1);
circle(frame, pt2, 3, CV_RGB(0,0,255), -1);
line(frame, pt1, pt2, CV_RGB(0,0,255));
} // “desenha” os pontos na imagem
```

3 if - (fixa o versor na coordenada da câmera no primeiro frame)

```cpp
if(i == 0) visualizer.addReferenceFrame(pose, "origin");
```

```cpp
visualizer.viewReferenceFrame(pose);//Exibe em uma interface a posição da câmera referente ao frame atual
visualizer.spinOnce();//permite girar o eixos
imshow("Image view", frame);//mostra imagem da câmera normal com os pontos
imshow("Image view", frame);//mostra imagem de profundidade
```

4 if - (condicional para encerrar o programa durante a execução)

```cpp
char key = waitKey(1);//armazena a tecla que o usuário digitar
if(key == 27 || key == 'q' || key == 'Q')
{logger.print(EventLogger::L_INFO, "[motion_estimator_test.cpp] Exiting\n", argv[0]);
break;} //se a tecla for "Q" encerra o for mais geral chegando a linha 
//visualizer.close(); no final do programa que fecha a janela de exibição

```

```cpp
*prev_cloud = *curr_cloud;// Atribui a nuvem de pontos atual a “nuvem anterior”
```

### estruturados

---

```markdown
basta usar | - de forma organizada
Tipo estruturado| Variável | Arquivo
:---: | :---: | :---: 
RGBDLoader  | loader | rgbd_loader.h
KLTTracker | tracker | klt_tracker.h
Intrinsics | intr(0) | motion_estimator_ransac.h
ReconstructionsVisualizer | visualizer | reconstruction_visualizer.h
```

## Executar

---

0. Dica : para obter o path da pasta que estiver aberta basta clicar com o direito>abrir no terminal e digitar pwd

outra forma seria clicar com o botão direito em qualquer arquivo, selecionar propriedades e visualizar em localização

1. Abra o arquivo marker_detection.yaml no path da biblioteca, se o sistema for ubuntu 16.04 será algo semelhante a:

klt_tracker_test /home/”USER”/lib/rgbd_rtk/config_files/marker_detection.yaml

(substituindo “USER” por seu nome de usuário).

2. Na segunda linha onde tem camera_calibration_file: coloque entre as aspas o path do dataset a ser utilizado nos testes, a linha vai ficar como no exemplo:

camera_calibration_file: "PATH/ar_mm_lab1" #default: "kinect_default.yaml"

3. Faça o mesmo na terceira linha porém incluindo /index obtendo resultado como no exemplo

index_file: "/PATH/ar_mm_lab1/index" #default: "path/index.txt"

salve e feche o arquivo.

4. agora abra o terminal na pasta: lib/rgbd_rtk/build/bin (na pasta onde compilou a biblioteca)

para executar a aplicação basta dar o nome da aplicação seguida do path da configuração. Ex:

klt_tracker_test /home/”FULANO”/lib/rgbd_rtk/config_files/marker_detection.yaml