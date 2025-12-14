## 1\. Marcadores Fiduciais (ArUco)

Marcadores ArUco são padrões binários quadrados compostos por uma borda preta larga e uma matriz interna de células que codificam um identificador único (ID). Eles foram desenvolvidos para aplicações de Realidade Aumentada (RA) e robótica devido à sua robustez e baixo custo computacional para detecção.

No contexto deste trabalho, utilizamos a detecção de pose 2D. O algoritmo identifica os quatro cantos do quadrado e calcula o centroide geométrico:

$$
C_x = \frac{\sum_{i=1}^{4} x_i}{4}, \quad C_y = \frac{\sum_{i=1}^{4} y_i}{4}
$$

Este centroide é utilizado como o "cursor" do nosso instrumento virtual.

## 2\. Mapeamento Sonoro Discreto

Diferente de um Theremin analógico que varia a frequência continuamente, optamos por uma abordagem discretizada para o eixo Y (Frequência).

O espaço vertical $[-1.0, 1.0]$ foi fatiado em intervalos que correspondem a notas musicais específicas da escala diatônica (Dó, Ré, Mi, etc.). Isso foi implementado através de *Pattern Matching* no Rust (`match y { ... }`), facilitando a execução de melodias afinadas por usuários sem treinamento musical prévio.

A função de mapeamento pode ser descrita como uma função escada (*step function*), onde intervalos de entrada $Y$ resultam em constantes de frequência $f$ pré-determinadas (ex: 440Hz para a nota Lá).