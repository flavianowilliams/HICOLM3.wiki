# Guia do usuário

## Introdução
HICOLM é um pacote computacional destinado a realizar cálculos de sistemas condensados através da utilização de técnicas baseadas em modelagem molecular, onde atualmente. Atualmente a dinâmica molecular e técnicas baseadas em análise de dados vem sendo amplamente empregadas como recursos metodológicos para a obtenção e interpretação de propriedades fisico-químicas. Mais informações podem ser encontradas em [doi: 10.22456/2175-2745.92486](https://seer.ufrgs.br/rita/article/view/RITA_VOL26_NR3_90).

## Diretórios
A estrutura do pacote HICOLM baseia-se nos diretórios *src*, *contrib*, *examples* e *docs*. O diretório *src* contém os códigos fontes do programa, o diretório *contrib* os códigos fontes para a execução dos programas auxiliares, o diretório *examples* exemplos de simulações de sistemas físicos e o diretório *docs* contém a documentação do programa.

## Instalação
Para a instalação do programa será necessário executar o script *install.sh*, que se encontra no diretório raiz do pacote.

### Atenção
* Caso a opção default seja escolhida, o compilador gfortran de deverá estar pré-instalado no seu computador. Para os usuários das distribuições linux baseadas no debian, como ubuntu e linux Mint, a instalação do compilador pode ser feita através do gerenciador de pacotes apt-get. Assim, digite o comando
```
sudo apt install build-essential
```
* Caso queira utilizar o suporte gráfico ou os recursos de análise estatística fornecida pelo pacote HICOLM, o ambiente R deverá estar pré-instalado (os pacotes do ambiente R poderão ser obtidos em [cran.org](https://www.r-project.org/)). Em seguida execute o script prepare.R, que se encontra no diretório *contrib/R*.

## Iniciando uma simulação

