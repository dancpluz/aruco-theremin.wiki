## ArUco Theremin: Instrumento Virtual Controlado por Visão Computacional

Bem-vindo à Wiki oficial do projeto **ArUco Theremin**. Este software foi desenvolvido como requisito avaliativo da disciplina de **Linguagens de Programação** (2025.2) da Universidade de Brasília (UnB).

### 1\. Identificação do Projeto

  * **Instituição:** Universidade de Brasília (UnB)
  * **Departamento:** Ciência da Computação (CIC)
  * **Disciplina:** Linguagens de Programação
  * **Docente:** Prof. Marcelo Ladeira
  * **Semestre:** 2025.2

### 2\. Equipe de Desenvolvimento

| Nome | Matrícula | Função Principal |
| :--- | :--- | :--- |
| **Tiago Amaral de Azevedo** | 211068468 | Integração de Sistemas |
| **Daniel da Cunha Pereira Luz** | 211055540 | Visão Computacional & Rust Core |
| **Daví Ferreira Vidal** | 232013004 | Síntese de Áudio & Documentação |

### 3\. Resumo do Projeto

O **ArUco Theremin** é uma aplicação escrita em **Rust** que simula o funcionamento de um instrumento Theremin. Diferente do instrumento analógico original, que utiliza campos eletromagnéticos, este projeto emprega **Visão Computacional** para rastrear a posição espacial de um marcador fiducial (ArUco).

O sistema captura vídeo em tempo real, detecta um marcador específico e mapeia suas coordenadas $(x, y)$ para parâmetros de síntese sonora:

  * **Eixo X (Horizontal):** Controla a Amplitude (Volume).
  * **Eixo Y (Vertical):** Controla a Frequência (Notas Musicais).

### 4\. Tecnologias Empregadas

  * **Linguagem:** [Rust](https://www.rust-lang.org/) (Edição 2024) - Escolhida pela segurança de memória (*memory safety*) e performance.
  * **Visão Computacional:** [OpenCV 4](https://opencv.org/) (via crate `opencv`) - Para captura de vídeo e processamento de imagem.
  * **Áudio:** [Rodio](https://github.com/RustAudio/rodio) - Para síntese de áudio em tempo real e gerenciamento de *threads* de som.