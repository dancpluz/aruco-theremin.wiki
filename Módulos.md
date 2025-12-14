Esta seção aprofunda-se na implementação técnica, explicando como os conceitos de Rust foram aplicados em cada módulo do sistema.

## 1\. Módulo de Visão (`aruco.rs`)

O arquivo `src/aruco.rs` encapsula toda a lógica de interação com a biblioteca OpenCV.

### Estrutura `ArucoProcessor`

Esta *struct* mantém o estado do detector. Destaca-se o método de inicialização onde configuramos o `DetectorParameters`. Para um instrumento musical, a estabilidade é crucial; por isso, ajustamos parâmetros como `corner_refinement_method` para `CORNER_REFINE_SUBPIX`, que utiliza interpolação para encontrar as esquinas do marcador com precisão sub-pixel, reduzindo o "tremor" do som.

### Normalização de Coordenadas

O método `calculate_marker0_position` implementa uma transformação linear. As coordenadas da câmera (pixels) são convertidas para um sistema cartesiano normalizado $[-1.0, 1.0]$.

$$
P_{norm} = \frac{2 \cdot P_{px}}{Dimensão} - 1
$$

Isso desacopla a lógica do instrumento da resolução da câmera, permitindo que o sistema funcione igualmente em 720p ou 1080p.

## 2\. Módulo de Áudio e Concorrência (`theremin.rs`)

Este é o módulo que demonstra os recursos de segurança de concorrência do Rust.

### O Problema do Produtor-Consumidor

O sistema possui duas *threads* principais operando em velocidades diferentes:

1.  **Main Thread:** Captura vídeo a \~30Hz e calcula a posição.
2.  **Audio Thread:** A biblioteca `rodio` solicita amostras de áudio a 44.1kHz.

### Solução com `Arc<Mutex<>>`

Para compartilhar os dados de Amplitude e Frequência entre essas threads sem condição de corrida (*race condition*), utilizamos:

```rust
struct ThereminSource {
    state: Arc<Mutex<ThereminState>>, // Thread-safe reference counting + Mutual Exclusion
    // ...
}
```

  * **`Arc` (Atomic Reference Counting):** Permite que a propriedade (*ownership*) dos dados do Theremin seja compartilhada entre a thread da interface e a thread de áudio.
  * **`Mutex` (Mutual Exclusion):** Garante que, enquanto a thread de vídeo está atualizando a posição $(x,y)$, a thread de áudio não pode ler os dados, e vice-versa, garantindo consistência atômica.

### Síntese Digital (`Iterator` Trait)

A estrutura `ThereminSource` implementa a *trait* `Iterator`. Em Rust, isso permite criar um fluxo infinito de dados. A cada chamada de `next()`, o sistema calcula o próximo ponto da onda senoidal:

```rust
self.phase += 2.0 * PI * frequency / self.sample_rate;
let sample = self.phase.sin() * amplitude;
```

## 3\. Abstração de Hardware (`camera.rs`)

O módulo `src/camera.rs` implementa um padrão de **Fallback Robusto**.
A função `initialize_capture` tenta primeiramente abrir o dispositivo de vídeo índice `0` (Webcam padrão). Caso falhe (retornando um `Err`), o sistema captura o erro e itera sobre uma lista de vetores de caminhos de arquivos de vídeo (`VIDEO_PATHS` definidos em `config.rs`).

Isso demonstra o tratamento de erros idiomático em Rust, utilizando `Result` e *pattern matching* para garantir que o software não aborte (*panic*) inesperadamente na ausência de hardware.

## 4\. Interface e Debug (`ui.rs` e `debug.rs`)

A renderização visual é separada em camadas:

1.  **Feedback do Usuário (`ui.rs`):** Desenha informações essenciais como "Som: ON" e as coordenadas atuais.
2.  **Camada de Depuração (`debug.rs`):** Implementa uma lógica condicional. Quando a flag `debug_mode` é ativada, o sistema realiza clonagem de frames (`frame.clone()`) para desenhar vetores de orientação e IDs sem "sujar" a visualização principal do usuário.