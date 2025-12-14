Esta seção apresenta a representação visual do fluxo de dados e controle do **ArUco Theremin**. Os diagramas ilustram como os módulos de Visão Computacional (OpenCV) e Processamento de Áudio (Rodio) interagem em tempo real, respeitando as garantias de segurança de memória da linguagem Rust.

## 1\. Visão Simplificada (Fluxo de Dados)

O diagrama simplificado foca na arquitetura de alto nível, destacando o modelo **Produtor-Consumidor** que rege a aplicação.

  * **Produtor (Thread Principal):** Responsável por "olhar" o mundo, detectar o marcador e atualizar o estado global.
  * **Consumidor (Thread de Áudio):** Responsável por ler o estado global e gerar a onda sonora correspondente.
  * **Estado Compartilhado:** Atua como a ponte segura (`Mutex`) entre os dois mundos.

![Fluxo de dados simplificado](https://raw.githubusercontent.com/dancpluz/aruco-theremin/refs/heads/main/docs/diagram-simple.png)
*Figura 1: Fluxo de dados simplificado demonstrando a separação entre captura de vídeo e síntese de áudio.*

## 2\. Visão Completa (Fluxo de Execução Detalhado)

O diagrama completo detalha o ciclo de vida da aplicação, desde a inicialização dos *drivers* de câmera até o *loop* de execução frame-a-frame. Ele explicita as decisões lógicas tomadas pelo algoritmo, como:

![Fluxograma detalhado](https://raw.githubusercontent.com/dancpluz/aruco-theremin/refs/heads/main/docs/diagram-full.png)
*Figura 2: Fluxograma detalhado incluindo tratamento de erros, lógica condicional e sincronização de threads.*