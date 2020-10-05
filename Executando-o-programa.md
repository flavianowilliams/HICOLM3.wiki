# Principais parâmetros do programa HICOLM

Para prosseguir com a execução do programa, o usuário poderá inserir certas parâmetros em *HICOLM.in*. Algumas são consideradas obrigatórias, enquanto outras são opcionais. Se o usuário escolher omitir as parâmetros opcionais, o seu valor default será atribuído no lugar.

## Parâmetros da seção `&STRUCT`

Na seção `&STRUCT` o usuário fornece os parâmetros referentes ao sistema físico, como as coordenadas da célula unitária, etc.

<table style="table-layout:fixed; text-align=center;">
    <col width="150px">
    <col width="100px">
    <col width="550px">
    <col width="150px">
    <thead>
        <tr>
            <th style="text-align:center;">Parâmetro</th>
            <th style="text-align:center;">Tipo</th>
            <th>Descrição</th>
            <th style="text-align:center;">Default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="text-align:center">cell</td>
            <td style="text-align:center">Obrigatório</td>
            <td>Coordenadas da célula unitária. O programa utiliza a célula ortorrômbica simples na aplicação das condições de contorno periódicas.</td>
            <td style="text-align:center;">-</td>
        </tr>
        <tr>
            <td style="text-align:center">reuse x</td>
            <td style="text-align:center">Opcional</td>
            <td><ul><li>x=0: O programa não reutiliza a simulação anterior.</li><li>x=1: O programa reutiliza as coordenadas posição da simulação anterior.</li><li>x=2: O programa reutiliza as coordenadas da posição e força da simulação anterior.</li><li>x=3: O programa reutiliza as coordenadas da posição, força e velocidade da simulação anterior.</li></ul></td>
            <td style="text-align:center">0</td>
        </tr>
        <tr>
            <td style="text-align:center"> translate x y z</td>
            <td style="text-align:center"> Opcional</td>
            <td> Translação das coordenadas atômicas. x, y e z representam as frações das constantes de rede a, b e c.</td>
            <td style="text-align:center"> 0.0 0.0 0.0</td>
        </tr>
        <tr>
            <td style="text-align:center"> zmatrix</td>
            <td style="text-align:center"> Opcional</td>
            <td> Erro máximo na determinação dos comprimentos de ligação da molécula. Exigido pela matriz Z.</td>
            <td style="text-align:center"> 0.5</td>
        </tr>
    </tbody>
</table>

* Se reuse for 1, 2 ou 3 o usuário deverá fornecer o arquivo *HICOLM.XSF* da simulação anterior.
* Caso os valores fornecidos para as parâmetros opcionais não forem adequados, o programa irá utilizar o seu valor default. No caso das parâmetros obrigatórias, uma mensagem de erro irá aparecer em *HICOLM.out* e o programa irá terminar.

##### **Exemplo**
Abaixo temos um exemplo de uma seção `&STRUCT` referente a uma célula unitária do tipo cúbica simples, onde a constante de rede é de 20 angstrons. Neste caso, as coordenadas atômicas que se encontram na origem foram transladadas para o centro da célula através da opção `translate`.
```
&STRUCT    
  cell
  20 0 0
  0 20 0
  0 0 20
  translate 0.5 0.5 0.5
&END
```

## Parâmetros da seção `&MD`

Na seção `&MD` o usuário define os parâmetros referentes ao processo de dinâmica molecular, como a pressão, temperatura, ensemble estatístico, timestep, quantidade de passos, etc.

<table align=center style="table-layout:fixed">
    <col width="150px">
    <col width="100px">
    <col width="550px">
    <col width="150px">
    <thead>
        <tr>
            <th>Parâmetro</th>
            <th>Tipo</th>
            <th>Descrição</th>
            <th style="text-align: center;">Default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>ntrialmax</td>
            <td>Obrigatório</td>
            <td>Quantidade total de passos.</td>
            <td style="text-align: center;">-</td>
        </tr>
        <tr>
            <td>nrelax</td>
            <td>Opcional</td>
            <td>Quantidade de passos referentes a fase de não-equilíbrio.</td>
            <td style="text-align: center;">1</td>
        </tr>
        <tr>
            <td>text</td>
            <td>Opcional</td>
            <td>Temperatura desejada.</td>
            <td style="text-align: center;">0.0</td>
        </tr>
        <tr>
            <td>preext</td>
            <td>Opcional</td>
            <td>Pressão desejada.</td>
            <td style="text-align: center;">1.0</td>
        </tr>
        <tr>
            <td>timestep</td>
            <td>Opcional</td>
            <td>Timestep.</td>
            <td style="text-align: center;">0.001</td>
        </tr>
        <tr>
            <td>nhist</td>
            <td>Opcional</td>
            <td>Quantidade de frames que serão registrados em <i>HICOLM.AXSF</i>.</td>
            <td style="text-align: center;">1</td>
        </tr>
        <tr>
            <td>rcutoff x y</td>
            <td>Opcional</td>
            <td>
                <ul>
                    <li>x: Raio de corte.</li>
                    <li>y: Largura do raio de corte.</li>
                </ul>
            </td>
            <td style="text-align: center;">9.0 0.1</td>
        </tr>
        <tr>
            <td>ensemble x</td>
            <td>Opcional</td>
            <td>ensemble estatístico.<ul><li>x=nve (microcanônico);</li><li>x=nvt (canônico);</li><li>x=npt (Gibbs).</li></ul></td>
            <td style="text-align: center;">nve</td>
        </tr>
    </tbody>
</table>

* Caso o usuário escolha os ensembles nvt e npt, ele deverá fornecer o algoritmo ([Berendsen](https://aip.scitation.org/doi/10.1063/1.448118) ou [Nosé-Hoover](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.31.1695)) e as constantes temporais &tau;<sub>T</sub> e &tau;<sub>p</sub> referentes ao controle do termostato e barostato respectivamente em picossegundos.
* Geralmente valores entre 0,1 e 2 ps são considerados aceitáveis para &tau;<sub>T</sub> e &tau;<sub>p</sub>.
* No caso do ensemble *npt berendsen* o usuário também deverá fornecer a compressibilidade isotérmica (De acordo com Berendsen, para líquidos um valor aceitável seria aproximadamente 4,9x10<sup>-5</sup> atm<sup>-1</sup>).

##### **Exemplo**
Abaixo temos um exemplo de uma simulação a 1 atm e 300 K de pressão e temperatura durante 150000 passos em um ensemble canônico com o termostato Nosé-Hoover. O timestep escolhido foi 0,001 ps. Multiplicando o timestep pela quantidade de passos resulta em um tempo de simulação de 150 ps.
```
&MD
  preext 1.0
  text 300.0
  ntrialmax 150000
  timestep 0.001
  ensemble nvt hoover 0.7
&END
```

##### **Exemplo**
Abaixo temos outro exemplo. Neste caso o ensemble escolhido foi *npt Berendsen* com os controles de 0,7 e 0,5 ps para a temperatura e pressão. Nota-se o valor 4,9x10<sup>-5</sup> atm<sup>-1</sup> para a compressibilidade isotérmica. Neste caso também foram considerados 6,5 e 0,1 <span>&#8491;</span> para o raio de corte e a largura do raio de corte.
```
&MD
  ntrialmax 150000
  ensemble npt berendsen 0.7 0.5 4.9e-5
  rcutoff 6.5 0.1
&END
```

## Parâmetros da seção `&FORCE`

A seção `&FORCE` pode ser constituída de duas subseções (`$INTRA` e `$INTER`). A subseção `$INTRA` refere-se as interações intramoleculares, enquanto que a subseção `$INTER` refere-se as interações intermoleculares (Van der Waals e coulombianas). Tanto a subseção `$INTRA` quanto a `$INTER` devem ser finalizadas com a linha `$END`. Ambas subseções são opcionais, caso sejam omitidas o programa adotará as opções padrão de acordo com o campo de força AMBER99.

<table align=center style="table-layout:fixed;">
    <col width="150px">
    <col width="100px">
    <col width="550px">
    <col width="150px">
    <thead>
        <tr>
            <th>Parâmetro</th>
            <th>Tipo</th>
            <th>Descrição</th>
            <th style="text-align: center;">Default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>electrostatic</td>
            <td>Opcional</td>
            <td><ul><li>coul: Potencial eletrostático padrão;<li>fscs: Damped shifted force method.</li></li></ul></td>
            <td style="text-align: center;">fscs</td>
        </tr>
    </tbody>
</table>

* Para as interações intermoleculares, o programa HICOLM possui duas opções disponíveis, *coul* e *fscs*. Testes realizados para alguns sistemas condensados demonstraram que o método [*fscs*](http://aip.scitation.org/doi/10.1063/1.2206581) possui maior estabilidade durante o processo de dinâmica molecular em comparação ao cálculo tradicional, representado pela opção *coul*.