## 1. Inspiração: O Instrumento Theremin

A concepção deste projeto baseia-se no funcionamento do **Theremin**, um dos primeiros instrumentos musicais eletrônicos da história, patenteado pelo físico russo Leon Theremin em 1928. A característica distintiva do instrumento é a sua execução sem contato físico (*touchless*).

No modelo analógico original, o som é gerado através de dois osciladores de alta frequência. O instrumento possui duas antenas de metal que detectam a posição relativa das mãos do músico:
* **Antena Vertical:** Controla a altura (*pitch*) ou frequência da nota. A aproximação da mão aumenta a frequência.
* **Antena Horizontal:** Controla a amplitude (volume). A aproximação da mão diminui o volume.

O princípio físico envolvido é a **capacitância**: o corpo humano atua como uma placa de um capacitor virtual em relação às antenas, alterando a frequência do circuito oscilador.

### Adaptação para o Domínio Digital
O projeto "ArUco Theremin" propõe uma transposição desse paradigma de interação gestual para a Ciência da Computação. Substituímos o sensoriamento eletromagnético (capacitância) pelo sensoriamento ótico (**Visão Computacional**). Neste sistema, o "corpo" do músico é representado pelo marcador fiducial, e as "antenas" são os eixos cartesianos $X$ e $Y$ da imagem capturada pela câmera.

## 2. Marcadores Fiduciais (ArUco)

Marcadores ArUco são padrões binários quadrados compostos por uma borda preta larga e uma matriz interna de células que codificam um identificador único (ID). Eles foram desenvolvidos para aplicações de Realidade Aumentada (RA) e robótica devido à sua robustez e baixo custo computacional para detecção.

No contexto deste trabalho, utilizamos a detecção de pose 2D. O algoritmo identifica os quatro cantos do quadrado e calcula o centroide geométrico:

$$
C_x = \frac{\sum_{i=1}^{4} x_i}{4}, \quad C_y = \frac{\sum_{i=1}^{4} y_i}{4}
$$

Este centroide atua como o cursor de interação, onde a coordenada $C_x$ modula a amplitude e $C_y$ modula a frequência, emulando a experiência bimanual do Theremin clássico em um único ponto de controle vetorial.

## 3. Mapeamento Sonoro Discreto

Diferente de um Theremin analógico que varia a frequência continuamente (glissando), optamos por uma abordagem discretizada para o eixo Y (Frequência).

O espaço vertical normalizado $[-1.0, 1.0]$ foi segmentado em intervalos que correspondem a notas musicais específicas da escala diatônica (Dó, Ré, Mi, etc.). Isso foi implementado através de *Pattern Matching* no Rust (`match y { ... }`), facilitando a execução de melodias afinadas por usuários sem treinamento musical prévio, mitigando a dificuldade de entonação inerente ao instrumento original.

A função de mapeamento comporta-se como uma função escada (*step function*), onde intervalos de entrada $Y$ resultam em constantes de frequência $f$ pré-determinadas:

$$
f(y) = \begin{cases} 
440Hz & \text{se } 0.8 \le y \le 1.0 \\
392Hz & \text{se } 0.6 \le y < 0.8 \\
\dots & \dots
\end{cases}
$$