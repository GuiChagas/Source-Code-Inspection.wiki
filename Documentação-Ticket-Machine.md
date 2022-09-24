# TICKET MACHINE - INSPEÇÃO
## PROF. CALEBE DE PAULA BIANCHINI

# 1 Requisitos
> As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem
> um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
> máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
> sua operação.
## 1.1 Atores
| Ator | Descrição | 
| ---- | --------- | 
| Cliente | Usuário da ticket machine. | 

 
# 1.2 Diagrama dos Casos de Uso
![image](https://user-images.githubusercontent.com/56607025/192072047-6c353f49-b507-4cdf-a274-e281998129b9.png)

# 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro

| Identificador | CSU01 | 
|---|---|
| Nome | Inserir dinheiro | 
| Atores | Cliente | 
| Sumário| Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda | 
| Complexidade | Médio | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor inserido é adicionado ao saldo total disponível. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.2 CSU02 – Solicitar bilhete

| Identificador | CSU02 | 
|---|---|
| Nome | Solicitar bilhete | 
| Atores | Cliente | 
| Sumário| Um único bilhete de transporte é impresso. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | Um bilhete é impresso e seu valor é debitado do saldo disponível | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.3 CSU03 – Solicitar troco

| Identificador | CSU03 | 
|---|---|
| Nome | Solicitar troco | 
| Atores | Cliente | 
| Sumário| O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

# 1.4 Protótipos
![image](https://user-images.githubusercontent.com/56607025/192072236-c301250d-ffdf-47db-a029-155d2ebc671a.png)

# 2. Projeto Orientado a Objetos
## 2.1 Diagrama de Classes Principal
![image](https://user-images.githubusercontent.com/56607025/192072257-cd00f86d-cf57-47c4-ad79-bae38285d95e.png)

## 2.2 Diagrama de classes de integração
![image](https://user-images.githubusercontent.com/56607025/192072269-e4f5a6ea-ba8a-470f-9eab-5b4d2a14cc47.png)

## 2.3 Diagrama de sequência - Inserir dinheiro
![image](https://user-images.githubusercontent.com/56607025/192072309-dfea1be4-d65a-4dac-b172-80f4a9c7ffcb.png)

## 2.4 Diagrama de sequência - Solicitar bilhete
![image](https://user-images.githubusercontent.com/56607025/192072338-b55b8ba3-f485-4d33-b0b4-ffb276c25ae2.png)

## 2.5 Diagrama de sequência - Solicitar troco
![image](https://user-images.githubusercontent.com/56607025/192072353-28c36bfe-822e-4e05-8c43-301ce980c6bf.png)
