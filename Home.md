# Guia do usuário

## Introdução
HICOLM é um pacote computacional destinado a realizar cálculos de sistemas condensados através da utilização de técnicas baseadas em modelagem molecular, onde atualmente. Atualmente a dinâmica molecular e técnicas baseadas em análise de dados vem sendo amplamente empregadas como recursos metodológicos para a obtenção e interpretação de propriedades fisico-químicas. Mais informações podem ser encontradas em [doi: 10.22456/2175-2745.92486](https://seer.ufrgs.br/rita/article/view/RITA_VOL26_NR3_90).

## Diretórios
A estrutura do pacote HICOLM baseia-se nos diretórios *src*, *contrib*, *examples* e *docs*. O diretório *src* contém os códigos fontes do programa HICOLM. o diretório *contrib* contém os códigos fontes e scripts para a execução dos programas auxiliares, como scripts de análises estatísticas e produção de gráficos, parâmetros requiridos pelo campo de força AMBER99, cálculo de espectro vibracional e código para a geração do programa hsystem, que possui a finalidade de gerar o arquivo *HICOLM.sys*, necessário para a execução do programa hicolm. o diretório *examples* possui exemplos de simulações de alguns sistemas físicos, que podem auxiliar iniciantes no aprendizado das primeiras simulações. O diretório *docs* contém documentações referentes a funcionalidade e estrutura do programa.

## Instalação
O programa HICOLM foi inteiramente desenvolvido e testado na plataforma linux Mint, portanto é sugerido a instalação e execução em ambientes Linux. Para a instalação será necessário executar o script *install.sh*, que se encontra no diretório raiz do pacote. Portanto digite o comando
```
./install.sh
```

### Atenção
* Caso a opção default seja escolhida, o compilador gfortran deverá estar pré-instalado no seu computador. Para os usuários das distribuições linux baseadas no debian, como ubuntu e linux Mint, a instalação do compilador pode ser feita através do gerenciador de pacotes apt-get. Assim, digite o comando
```
sudo apt install build-essential
```
* Caso queira utilizar o suporte gráfico ou os recursos de análise estatística fornecida pelo pacote HICOLM, o ambiente R deverá estar pré-instalado (os pacotes do ambiente R poderão ser obtidos em [cran.org](https://www.r-project.org/)). Em seguida execute o script prepare.R, que se encontra no diretório *contrib/R*.
* Caso aceite a opção default de instalação, o script *install.sh* deverá ser executado com permissões de superusuário.
```
su ./install.sh
```
ou
```
sudo ./install.sh
```
para usuários de distribuições linux baseados no debian.

## Iniciando uma simulação

