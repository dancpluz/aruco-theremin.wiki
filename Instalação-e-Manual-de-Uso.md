Esta página detalha os procedimentos necessários para compilar e executar o ambiente de desenvolvimento.

## 1\. Pré-requisitos de Sistema

Para garantir a execução correta, o ambiente deve possuir:

1.  **Rust Toolchain:** Instalação padrão via `rustup` (versão estável mais recente).
2.  **OpenCV 4.11 (Crítico):**
      * O projeto possui dependência direta da biblioteca OpenCV versão 4.11.
      * **Windows:** Recomenda-se instalar via `vcpkg` ou baixar os binários oficiais e configurar as variáveis de ambiente `OPENCV_DIR` e adicionar as DLLs ao `PATH`.
      * **Linux/MacOS:** Instalar via gerenciador de pacotes (`apt`, `brew`) garantindo que os headers de desenvolvimento (`libopencv-dev`) estejam presentes.
3.  **Hardware:** Webcam funcional ou arquivos de vídeo de teste no diretório raiz.

## 2\. Compilação

Na raiz do projeto (onde se encontra o `Cargo.toml`), execute o comando abaixo. A *flag* `--release` é **altamente recomendada** para ativar as otimizações do compilador Rust, essenciais para manter a taxa de quadros (FPS) estável durante o processamento de imagem.

```bash
cargo run --release
```

## 3\. Instruções de Operação

### Configuração do Cenário

O usuário deve ter em mãos um marcador **ArUco ID 0** (Dicionário 4x4 ou Original). Este marcador pode ser impresso ou exibido na tela de um smartphone.

<picture>
  <img src="https://raw.githubusercontent.com/dancpluz/aruco-theremin/refs/heads/main/aruco-id-0.jpg" width="30%" >
</picture>

### Controles em Tempo de Execução

| Tecla | Ação | Descrição |
| :--- | :--- | :--- |
| **ESPAÇO** | Mute/Unmute | Ativa ou desativa a saída de som. Útil para silenciar o instrumento sem fechar o programa. |
| **V** | Debug Mode | Alterna a visualização da janela de depuração e *overlays* de status. |
| **ESC** | Sair | Encerra a execução do programa e libera os recursos da câmera e áudio. |

### Matriz de Compatibilidade

  * ✅ **Windows:** Suporte nativo completo.
  * ❌ **WSL (Windows Subsystem for Linux):** Incompatível devido a restrições de acesso direto a hardware de vídeo e drivers de áudio virtuais.
  * ⚠️ **Linux/Mac:** Não testado oficialmente pela equipe, mas teoricamente compatível desde que as bibliotecas do OpenCV estejam linkadas corretamente.