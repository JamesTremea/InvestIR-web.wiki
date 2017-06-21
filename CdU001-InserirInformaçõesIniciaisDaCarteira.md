# CdU001 - Inserir Informações Iniciais da Carteira  

**Resumo**: Este caso de uso tem como objetivo permitir ao Usuário inserir as informações iniciais da carteira do Usuário, tais como seu crédito de IRRF, seus prejuízos acumulados em operações Normais, Daytrade e com FII's. Também é nesse momento que o Usuário insere todos os ativos que ele possui em carteira na data de sua criação.  

**Tipo**: Concreto  
 
**Ator**:  
 - *Primário*: Usuário    

**Condições Preliminares**:  
 - Usuário devidamente registrado e logado no sistema [(RNG001)](./regras_mensagens/#rng001).  
 
## Fluxo Principal de Eventos:  

* P1. O ator solicita visualizar informações da sua carteira [(RNG018)](./regras_mensagens/#rng018).  
* P2. O sistema Exibe uma mensagem [(MSG014)](./regras_mensagens/#msg014) alertando que a carteira do Usuário ainda não foi criada e pergunta se ele deseja criar sua carteira.  
* P3. O ator confirma a criação de uma nova carteira.  
* P4. O sistema exibe o formulário de inserção de dados na carteira [(IV001)](https://investir-web.herokuapp.com/carteira/carteiraInicial.html).     
* P5. O ator insere a data a que se referem as informações que ele irá fornecer ([E1](#e1)).  
* P6. O sistema solicita a inserção dos dados de crédito acumulado de IRRF e prejuízos acumulados em operações Normais, Daytrade e com FII's. ([A1](#a1)).  
* P7. O ator insere os valores acumulados de crédito de IRRF, Prejuízos em operações Normais, Daytrade e FII e seleciona Salvar. [(RNG025)](./regras_mensagens/#rng025) ([E3](#e3)).  
* P8. O sistema salva as informações inseridas e solicita a inserção das informações dos ativos em carteira.  
* P9. Para cada Ativo em carteira, na data de referência citada no passo P5, o Ator insere o tipo, nome, quantidade e valor de compra e solicita Salvar ([A2](#a2)) ([E2](#e2)).  
* P10. O sistema salva o novo Ativo na carteira e exibe a lista de ativos já inseridos. ([A3](#a3)).   
* P11. O caso de uso se encerra.  
   

## Fluxos Alternativos:  
<a name="a1"/>  
  
### A1. Não há crédito ou prejuízo a registrar:   
* A1.1 No passo P7, o ator não informa algum dos valores (crédito IRRF ou Prejuízo em operações Normais, Daytrade ou FII).
* A1.2 O sistema solicita confirmação da inserção de campos em branco [(MSG017)](./regras_mensagens/#msg017). 
* A1.3 O ator confirma a inserção de dados em branco.  
* A1.2 O sistema registra o(s) campo(s) com valor R$0,00 e o caso de uso retorna a partir do passo P8.  

<a name="a2"/>  

### A2. Não há Ativos a cadastrar na carteira:  
* A2.1 No passo P10, o ator deixa os campos de inserção de ativos em branco e solicita Salvar.  
* A2.2 O sistema pede confirmação da criação da carteira sem ativos [(MSG002)](./regras_mensagens/#msg002).
* A2.3 O ator confirma a opção.
* A2.4 O sistema salva a carteira sem nenhum ativo cadastrado e o caso de uso se encerra.  

<a name="a3"/>  

### A3. O ator deseja excluir Ativos da Carteira:  
* A3.1 No passo P10, o ator solicita excluir um dos ativos já inseridos na sua carteira.  
* A3.2 O sistema pede confirmação da exclusão do Ativo selecionado da carteira [(MSG002)](./regras_mensagens/#msg002).
* A3.3 O ator confirma a opção.
* A3.4 O sistema remove o ativo da carteira e retorna au fluxo principal no passo P10.  


## Fluxos de Exceção:  

<a name="e1"/>  

### E1. Data de referência inválida:  
* E1.1 No passo P5, o ator insere data posterior à atual.  
* E1.2 O sistema alerta o ator de que a data inserida não pode ser posterior à atual [(MSG013)](./regras_mensagens/#msg013) [(RNG022)](./regras_mensagens/#rng022).  
* E1.3 O ator informa a data correta à qual os dados de sua carteira correspondem.   
* E1.4 O sistema retorna ao fluxo principal, no passo P5.

<a name="e2"/>  

### E2. Preço médio inválido:   
* E2.1 No passo P9, o ator fornece dados que fazem com que o preço médio do ativo seja igual ou menor que R$ 0,00 [(RNG024)](./regras_mensagens/#rng024).   
* E2.2 O sistema exibe mensagem informando o erro [(MSG015)](./regras_mensagens/#msg015) [(RNG023)](./regras_mensagens/#rng023).  
* E2.3 O ator informa o(s) valor(es) correto(s) para o(s) ativo(s).  
* E2.4 O sistema retorna ao fluxo principal, no passo P9.  

<a name="e3"/>  

### E3. Valor de Crédito de IRRF ou Prejuízo em operações Normais, Daytrade ou FII inválido:   
* E3.1 No passo P7, o ator informa algum dos valores (crédito IRRF ou Prejuízo em operações Normais, Daytrade ou FII) negatvo [(RNG024)](./regras_mensagens/#rng024).   
* E3.2 O sistema exibe mensagem informando o erro [(MSG016)](./regras_mensagens/#msg016) [(RNG027)](./regras_mensagens/#rng027).  
* E3.3 O ator informa o(s) valor(es) correto(s) para o(s) campo(s).  
* E3.4 O sistema retorna ao fluxo principal, no passo P7.  


