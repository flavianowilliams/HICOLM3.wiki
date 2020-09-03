# Introdução

HICOLM é um pacote computacional destinado a realizar cálculos de sistemas condensados através da utilização de técnicas baseadas em modelagem molecular, onde atualmente. Atualmente a dinâmica molecular e técnicas baseadas em análise de dados vem sendo amplamente empregadas como recursos metodológicos para a obtenção e interpretação de propriedades fisico-químicas. Mais informações podem ser encontradas em [doi: 10.22456/2175-2745.92486](https://seer.ufrgs.br/rita/article/view/RITA_VOL26_NR3_90).

## Diretórios
A estrutura do pacote HICOLM baseia-se nos diretórios *src*, *contrib*, *examples* e *docs*. O diretório *src* contém os códigos fontes do programa HICOLM. o diretório *contrib* contém os códigos fontes e scripts para a execução dos programas auxiliares, como scripts de análises estatísticas e produção de gráficos, parâmetros requiridos pelo campo de força AMBER99, cálculo de espectro vibracional e código para a geração do programa hsystem, que possui a finalidade de gerar o arquivo *HICOLM.sys*, necessário para a execução do programa hicolm. o diretório *examples* possui exemplos de simulações de alguns sistemas físicos, que podem auxiliar iniciantes no aprendizado das primeiras simulações. O diretório *docs* contém documentações referentes a funcionalidade e estrutura do programa.

## Instalação
O programa HICOLM foi inteiramente desenvolvido e testado na plataforma linux Mint, portanto é sugerido a instalação e execução em ambientes Linux. Para a instalação será necessário executar o script *install.sh*, que se encontra no diretório raiz do pacote. Portanto digite o comando
```
./install.sh
```
ou
```
su ./install.sh
```
se o usuário optar pela instalação default.

### Atenção
* Caso a opção default seja escolhida, o compilador gfortran deverá estar pré-instalado no seu computador. Para os usuários das distribuições linux baseadas no debian, como ubuntu e linux Mint, a instalação do compilador pode ser feita através do gerenciador de pacotes apt-get. Assim, digite o comando
```
sudo apt install build-essential
```
* Caso queira utilizar o suporte gráfico ou os recursos de análise estatística fornecida pelo pacote HICOLM, o ambiente R deverá estar pré-instalado (as dicas para a instalação em uma distribuição linux podem ser obtidas em [cran.r-project.org](https://cran.r-project.org/bin/linux/ubuntu/README.html)). Em seguida execute o script prepare.R, que se encontra no diretório *contrib/R*.

## Iniciando uma simulação
O usuário poderá iniciar uma simulação executando em seu terminal o comando
```
hicolm
```
Em seguida os arquivos *HICOLM.out*, *HICOLM.md*, *HICOLM.df*, *HICOLM.XSF* e *HICOLM.AXSF* serão gerados automaticamente.

### Atenção
Antes de executar o comando `hicolm`, o usuário deverá fornecer os arquivos *HICOLM.in* e *HICOLM.sys* na área de trabalho onde o comando está sendo executado.

## Estrutura de arquivos

### Arquivos de entrada

#### Hicolm.in

Contém informações relevantes sobre o sistema físico, parâmetros de dinâmica molecular e campo de força. Praticamente é constituída por três seções distintas e o cabeçalho. Nas seções `&STRUCT`, `&MD` e `&FORCE` o usuário irá definir as diretivas essenciais para a simulação, onde algumas são obrigatórias e outras opicionais. Caso as diretivas forem omitidas, o seu valor default será utilizado. No cabeçalho o usuário deverá fornecer o cálculo que pretende realizar. Caso queira minimização da energia do sistema utilize a opção `@MDPREPARE`, caso queira realizar a dinâmica molecular utilize a opção `@MDRUNNING`. Cada seção inicia-se com o símbolo `&` e termina com `&END`. Na seção `&STRUCT` o usuário fornece as diretivas referentes ao sistema físico. A Tabela abaixo apresenta as principais diretivas da seção `&STRUCT`,
<table align=center>
    <thead>
        <tr>
            <th>Diretiva</th><th>Tipo</th><th>Descrição</th><th>Valor default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=1>cell</td>
            <td rowspan=1>Obrigatório</td>
            <td rowspan=1>Coordenadas da célula unitária</td>
            <td rowspan=1>-</td>
        </tr>
        <tr>
            <td rowspan=1>reuse</td>
            <td rowspan=1>Opicional</td>
            <td rowspan=1>xxxxxxxxxxxxx</td>
            <td rowspan=1>0</td>
        </tr>
        <tr>
            <td rowspan=1> xxxxx</td>
            <td rowspan=1> xxxxx</td>
            <td rowspan=1> xxxxx</td>
            <td rowspan=1> xxxxx</td>
        </tr>
    </tbody>
</table>

#### Atenção!
Caso a opção reuse for 1, 2 ou 3, o arquivo *HICOLM.XSF* deverá ser fornecido.

##### **Exemplo**
Abaixo temos um exemplo de uma seção `&STRUCT` referente a uma célula unitária do tipo cúbica simples, onde a constante de rede é de 20 angstrons. Os coordenadas atômicas foram transladadas para o centro da célula,através da opção `translate 0.5 0.5 0.5`.
```
 # direct molecular dynamics
 
 @MDRUNNING or @MDPREPARE

# System information

&STRUCT    
  cell
  20 0 0
  0 20 0
  0 0 20
  translate 0.5 0.5 0.5
&END
```
* HICOLM.sys

### Arquivos de saída

#### HICOLM.out
#### HICOLM.md
#### HICOLM.df
#### HICOLM.XSF
#### HICOLM.AXSF