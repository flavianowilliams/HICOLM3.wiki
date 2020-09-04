# Principais diretivas do programa HICOLM

Para prosseguir com a execução do programa, o usuário poderá inserir certas diretivas em *HICOLM.in*. Algumas são consideradas obrigatórias, enquanto que outras são opicionais. Se as diretivas opicionais forem omitidas no programa, o seu valor default será empregado.

## Diretivas da seção `&STRUCT`

<table align=center>
    <thead>
        <tr>
            <th>Diretiva</th><th>Tipo</th><th>Descrição</th><th>Default</th>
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
* Caso a opção reuse for 1, 2 ou 3, o arquivo *HICOLM.XSF* deverá ser fornecido.

##### **Exemplo**
Abaixo temos um exemplo de uma seção `&STRUCT` referente a uma célula unitária do tipo cúbica simples, onde a constante de rede é de 20 angstrons. Os coordenadas atômicas foram transladadas para o centro da célula,através da opção `translate`.
```
&STRUCT    
  cell
  20 0 0
  0 20 0
  0 0 20
  translate 0.5 0.5 0.5
&END
```
