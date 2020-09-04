# Iniciando uma simulação
O usuário poderá iniciar uma simulação executando em seu terminal o comando
```
hicolm
```
Em seguida os arquivos *HICOLM.out*, *HICOLM.md*, *HICOLM.df*, *HICOLM.XSF* e *HICOLM.AXSF* serão gerados automaticamente.

#### Atenção
Antes de executar o comando `hicolm`, o usuário deverá fornecer os arquivos *HICOLM.in* e *HICOLM.sys* na área de trabalho onde o comando está sendo executado.

# Estrutura de arquivos

## Arquivos de entrada

* Hicolm.in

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
&STRUCT    
  cell
  20 0 0
  0 20 0
  0 0 20
  translate 0.5 0.5 0.5
&END
```
* HICOLM.sys

## Arquivos de saída

* HICOLM.out
* HICOLM.md
* HICOLM.df
* HICOLM.XSF
* HICOLM.AXSF