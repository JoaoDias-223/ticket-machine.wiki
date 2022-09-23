# Ticket Machine

## Engenharia de Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.


### Catálogo dos Atores

Ator  Descrição


Cliente Usuário da máquina de vender bilhetes.

### Diagrama dos Casos de Uso

![](https://github.com/JoaoDias-223/ticket-machine/blob/antuniooh-doc_images/doc-images/usecasediagram.png)

### Especificação dos Casos de Uso

#### CSU01 – Inserir dinheiro

| Identificador      | CSU01                                                                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome               | Inserir dinheiro                                                                                                                               |
| Atores             | Cliente                                                                                                                                        |
| Sumário            | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda |
| Complexidade       | Médio                                                                                                                                          |
| Regras de Negócio  | N/D                                                                                                                                            |
| Pré-condições      | N/D                                                                                                                                            |
| Pós-condição       | O valor inserido é adicionado ao saldo total disponível.                                                                                       |
| Pontos de Inclusão | N/D                                                                                                                                            |
| Pontos de Extensão | N/D                                                                                                                                            |

#### CSU02 – Solicitar bilhete

| Identificador      | CSU02                                                            |
|--------------------|------------------------------------------------------------------|
| Nome               | Solicitar bilhete                                                |
| Atores             | Cliente                                                          |
| Sumário            | Um único bilhete de transporte é impresso.                       |
| Complexidade       | Fácil                                                            |
| Regras de Negócio  | N/D                                                              |
| Pré-condições      | N/D                                                              |
| Pós-condição       | Um bilhete é impresso e seu valor é debitado do saldo disponível |
| Pontos de Inclusão | N/D                                                              |
| Pontos de Extensão | N/D                                                              |


| Ações do Ator                                             | Ações do Sistema                                             |
|-----------------------------------------------------------|--------------------------------------------------------------|
| 1. O Cliente solicita impressão do bilhete de transporte. |                                                              |
|                                                           | 2. O Sistema verifica o saldo e emite o bilhete              |
|                                                           | 3. O sistema debita o valor do bilhete do saldo.             |
|                                                           | 4. O sistema informa o saldo atual. Caso de Uso é encerrado. |

#### CSU03 – Solicitar troco

| Identificador      | CSU03                                                                            |
|--------------------|----------------------------------------------------------------------------------|
| Nome               | Solicitar troco                                                                  |
| Atores             | Cliente                                                                          |
| Sumário            | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| Complexidade       | Fácil                                                                            |
| Regras de Negócio  | N/D                                                                              |
| Pré-condições      | N/D                                                                              |
| Pós-condição       | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado         |
| Pontos de Inclusão | N/D                                                                              |
| Pontos de Extensão | N/D                                                                              |


### Protótipos

#### Tela principal

# Projeto Orientado a Objetos

## Diagrama de Classes Principal
![fei_tests_class drawio (1)](https://user-images.githubusercontent.com/63318342/192065768-76a2ff8a-a998-456d-86e0-da8eca05ce9d.png)

## Diagrama de Classes de interação
<img width="578" alt="image" src="https://user-images.githubusercontent.com/63318342/192065832-d2c08c67-b832-4abe-b5d0-69e14e089ff0.png">

## Diagrama de Seqüência – Inserir dinheiro
<img width="673" alt="image" src="https://user-images.githubusercontent.com/63318342/192065848-4ca715d7-d409-4d58-81df-b1656ea86bbf.png">

## Diagrama de Seqüência – Solicitar bilhete
<img width="649" alt="image" src="https://user-images.githubusercontent.com/63318342/192065857-81243d30-0e9f-4d51-8add-904c4ce46d68.png">

## Diagrama de Seqüência – Solicitar troco
<img width="1107" alt="image" src="https://user-images.githubusercontent.com/63318342/192065870-b5d2acb4-37ff-4903-ad8d-31633e224762.png">






