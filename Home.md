# Câmara na Campainha
## Introdução

Sistemas embutidos são sistemas baseados em microcontroladores e dedicados especificamente para uma determinada aplicação, ou seja, sistemas que executam apenas uma tarefa por vez e possuem poucos recursos. Estes sistemas são amplamente utilizados nas mais variadas áreas, desde a indústria ao quotidiano das pessoas. Graças ao desenvolvimento tecnológico e redução de custos, é possível desenvolver sistemas cada vez mais complexos e eficientes com menor consumo de energia.

O projeto que apresentamos neste relatório tem como objetivo desenvolver um sistema de vigilância, onde temos uma câmera instalada na porta de uma casa ou apartamento. Este sistema consiste numa câmera que é ativada sempre que alguém carrega na campainha ou é detectado algum movimento nas proximidades da porta. As imagens capturadas pela câmera são gravadas em stop-motion, ou seja, com várias fotos em vez de um vídeo, para poupar espaço de armazenamento. O utilizador do sistema tem acesso a todas as imagens através de uma APP de smartphone.
A solução implementada é realizada com a utilização de subsistemas de hardware: Arduino, RaspberryPi e Android, que se comunicam entre si de modo a atingir os objetivos do projeto.

## Requisitos

Nesta seção são descritos os requisitos funcionais e não funcionais que são propostos para o funcionamento correto e esperado do sistema de vigilância.

### Requisitos funcionais:

*     A câmera deve ser ativada automaticamente quando detecta movimento ou quando a campainha é pressionada;
*     Deve haver uma luz indicadora vermelha para indicar que a câmera está a gravar;
*     As imagens devem ser gravadas em formato "stop-motion" para economizar espaço de armazenamento;
*     O utilizador deve ser notificado no smartphone quando a campainha é pressionada;
*     O utilizador deve ser capaz de solicitar uma transmissão de vídeo ao vivo;
*     O utilizador deve ser capaz de visualizar e excluir as gravações "stop-motion" armazenadas na câmera;
*     O sistema deve parar de gravar após 5 minutos de inatividade;

### Requisitos não funcionais:

*     A detecção de presença na porta deve ser inferior a 3 segundos;
*     O início da gravação após detecção de movimento ou toque na campainha deve ser inferior a 3 segundos;
*     O pedido de stream de vídeo do smartphone deve ter um atraso inferior a 10 segundos;
*     A presença deve ser detectada no mínimo a 50 cm de distância;
*     O sistema deve ser fácil de usar e instalar para usuários não técnicos;
*     A câmera deve ser confiável e resistente às condições climáticas;
*     O sistema deve ser seguro e proteger as gravações de acesso não autorizado;
*     A câmera e o sistema de gravação devem consumir uma quantidade mínima de energia.