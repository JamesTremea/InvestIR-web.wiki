# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

<a name="rng001"/> 
   
### RNG001 - Somente usuários cadastrados e logados podem acessar o sistema.  
Todo usuário precisa, após efetuar um cadastro básico com seu Nome, Senha e e-mail, efetuar Logon no sistema para poder acessá-lo.

   
<a name="rng002"/> 

### RNG002 - Somente usuários Premium terão acesso a algumas funcionalidades.     
As seguintes funcionalidades só estarão disponíveis aos usuários Premium:   
Inclusão automatizada de Notas de Corretagem;   
Emissão de relatório anual para IRPF;    
Aviso, por e-mail, de Imposto a pagar;    
Emissão de DARF.   
        
   
<a name="rng003"/>  

### RNG003 - Cálculo de imposto - geral   
Somente há tributação de IR quando há lucro na venda de ativos.        
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   
 
  
<a name="rng004"/>  

### RNG004 - Data da tributação - geral
A tributação será aplicada no vencimento de uma operação ou no momento do seu encerramento, isto é, quando se vende ativos que estão em carteira ou quando se compram ativos que foram vendidos a descoberto. A data considerada para a tributação é a de Liquidação da operação. [(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)        
    

<a name="rng005"/>  

### RNG005 - IRRF  
O Imposto de Renda Retido na Fonte (IRRF) cobrado em todas as operações poderá ser descontado em qualquer operação que resulte em pagamento de imposto de renda, seja ela no mesmo mês ou em qualquer mês subsequente. 
Caso haja IRRF residual acumulado no final de um ano fiscal, este pode ser restituído ou compensado na declaração de ajuste anual.         
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   
[(IN RFB 1585 - art 70)](http://normas.receita.fazenda.gov.br/sijut2consulta/link.action?visao=anotado&idAto=67494#1564214)
   
<a name="rng006"/>  

### RNG006 - IR em operações normais (Operações à vista)   
As operações de venda, no mercado normal, de Ações, Ouro ativo financeiro, Opções, mercado a termo e Futuros são tributadas em 15% sobre os lucros auferidos no mês.  
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   
        
   
<a name="rng007"/>  

### RNG007 - IR em operações intraday (Operações daytrade)   
As operações de venda daytrade de Ações, Ouro ativo financeiro e Opções são tributadas em 20% sobre os lucros auferidos no mês.          
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   

  
<a name="rng008"/>  

### RNG008 - IR em operações com FII's
Todas as operações de venda de FII's são tributadas em 20% sobre os lucros auferidos no mês.          
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   

  
<a name="rng009"/>  

### RNG009 - Isenção em operações com ações   
Pessoas físicas que realizarem vendas de ações que, somadas no mês, não ultrapassem o valor de R$ 20.000,00, ficam isentas de pagamento de imposto de renda, independente de ter auferido ou não lucro nessas vendas. 
Essa isenção é apenas para operações normais de venda de ações. Operações daytrade não têm isenção, porém são contabilizadas para efeito de totalização das vendas no mês.   
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   

  
<a name="rng010"/>  

### RNG010 - Isenção em operações com Ouro ativo financeiro   
Pessoas físicas que realizarem vendas de Ouro ativo financeiro que, somadas no mês, não ultrapassem o valor de R$ 20.000,00, ficam isentas de pagamento de imposto de renda, independente de ter auferido ou não lucro nessas vendas. 
Essa isenção é apenas para operações normais de venda de Ouro ativo financeiro. Operações daytrade não têm isenção, porém são contabilizadas para efeito de totalização das vendas no mês.   
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   


<a name="rng011"/>  

### RNG011 - Isenção em operações com Ações ou Ouro ativo financeiro   
Para efeitos de isenção, a data considerada da venda de ativos é a de Execução da operação

  
<a name="rng012"/>  

### RNG012 - Compensação de prejuízos passados/acumulados   
Todo e qualquer prejuízo auferido em operações na bolsa poderá ser abatido dos lucros em operações no mesmo mês ou em meses futuros. 
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   


<a name="rng013"/>  

### RNG013 - Compensação de prejuízos passados/acumulados    
Não é possível abater prejuízo futuro, ou seja, o prejuízo de um mês não pode ser abatido de impostos devidos em meses anteriores ao do prejuízo.    
[(RIR/1999 - Regulamento do Imposto de Renda)](http://www.planalto.gov.br/ccivil_03/decreto/d3000.htm)   

  
<a name="rng014"/>  

### RNG014 - Compensação de prejuízos passados/acumulados    
Os prejuízos de operações normais só podem ser abatidos de impostos devidos de operações normais, assim como os prejuízos de operações daytrade só podem ser abatidos de impostos devidos de operações daytrade, mesmo que estes ocorram em um mesmo mês fiscal.   


<a name="rng015"/>  

### RNG015 - Abatimento de despesas
As despesas efetivamente pagas constantes em notas de corretagem para a realização de operações de compra ou venda (corretagens, taxas de custódia etc.) podem ser consideradas na apuração do ganho líquido, sendo acrescidas ao preço de compra e deduzidas do preço de venda dos ativos ou contratos negociados.
[(Perguntão IRPF)](https://www.receita.fazenda.gov.br/PessoaFisica/IRPF/2006/perguntas/AplicFinanRenFixaRenVariavel.htm)

  
<a name="rng016"/>  

### RNG016 - Compensação de prejuízos passados/acumulados - FII's   
Os prejuízos de operações com FII's só podem ser abatidos de impostos devidos de operações operações com FII's.
[(IN RFB 1585)](http://normas.receita.fazenda.gov.br/sijut2consulta/link.action?visao=anotado&idAto=67494#1564214)   

  
<a name="rng017"/>  

### RNG017 - Idade mínima do Usuário   
Por se tratar de um sistema voltado para pessoas que operam ativos em bolsa, todo usuário do aplicativo deverá ter atingido a maioridade legal (18 anos completos) para poder efetuar seu cadastro no sistema.


<a name="rng018"/>  

### RNG018 - Sigilo de dados   
Somente o próprio Usuário terá acesso aos seus dados pessoais.
O administrador poderá ter acesso às informações públicas dos clientes, como seu nome, e-mail e login, para efeitos de restabelecimento de acesso do usuário à sua conta, quando solicitado, e envio de informações/mensagens autorizadas pelo próprio cliente. 

  
<a name="rng019"/>  

### RNG019 - Senha   
O Próprio usuário deverá definir a sua senha de acesso que deverá possuir as seguintes características:   
Mínimo de 6 e máximo de 20 caracteres;   
Pelo menos 1 algarismo numérico;   
Pelo menos 1 letra minúscula;   
Pelo menos 1 letra maiúscula;   
No máximo 3 caracteres repetidos em quaisquer posições;   
Não pode conter, na íntegra, o CPF nem a data de nascimento do usuário;    
Não pode ser o nome nem o sobrenome do usuário;   
Não pode conter mais de 3 números ou letras em sequência crescente o descrescente;   
Pode conter os seguintes caracteres, além dos já citados: !@#$%&*/\§çÇ+-_=¢£  


<a name="rng020"/>  

### RNG020 - Troca de Senha   
O sistema deve permitir que o próprio usuário possa redefinir a sua senha a qualquer momento, desde que já esteja logado no sistema.  
Para executar a alteração, é necessário que seja informada a senha atual.   

  
<a name="rng021"/>  

### RNG021 - Esquecimento de Senha   
O sistema deve disponibilizar a funcionalidade de redefinição da senha do usuário para uso em caso de esquecimento desta pelo usuário. Esta opção poderá ser executada pelo próprio usuário, na tela de Login do sistema, ou pelo Administrador, mediante solicitação do próprio usuário via e-mail.  
A senha do usuário somente será redefinida após o usuário confirmar essa solicitação através de uma mensagem enviada, pelo próprio sistema ou pelo Administrador, para o seu e-mail pessoal.


<a name="rng022"/>

### RNG022 - Informações Iniciais da Carteira   
As informações iniciais da carteira do Usuário não podem se referir a data posterior à de cadastro do Usuário no sistema. [(MSG013)](#msg013)  


<a name="rng023"/>

### RNG023 - Realce de campo com dado inconsistente   
Caso haja algum campo de inserção de dados cujo conteúdo seja inconsistente, o sistema deverá apresentar mensagem de alerta e realçar o referido campo com borda na cor vermelha e exibir um asterisco ao seu lado, também na cor vermelha.  


<a name="rng024"/>

### RNG024 - O preço médio de qualquer ativo tem que ser positivo  
O preço médio de qualquer ativo m carteira não pode ser menor nem igual a R$ 0,00. [(MSG015)](#msg015)     


<a name="rng025"/>

### RNG025 - Crédito de IRRF ou Prejuízos Acumulados  
O valor do crédito de IRRF ou dos Prejuízos Acumulados não podem ser negativos. Caso estes não sejam informados na hora da criação da carteira, o sistema os considerará iguais a R$ 0,00.  


<a name="rng026"/>

### RNG026 - Confirmar criação de carteira vazia
Caso a carteira, no momento de sua criação, não possua nenhum ativo, o sistema deverá solicitar confirmação antes de salvá-la [(MSG002)](#msg002).


<a name="rng027"/>

### RNG027 - Débito de IRRF ou Lucros Acumulados  
O valor inicial do crédito de IRRF ou dos Prejuízos Acumulados não podem ser negativos. Essa situação geraria um débito de Imposto de Renda anterior ao cadastro no sistema que deveria ser quitado com a Receita Federal antes do Usuário começar a utilizar o sistema.
Caso esses dados sejam informados com valores negativos na hora da criação da carteira, o sistema apresentará uma mensagem de erro e solicitará a correção dos dados informados [(MSG016)](#msg016).


<hr>
  
## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

<a name="msg001"/>  

### MSG001: 
Nome de usuário ou senha inválido, por favor tente novamente. (**Notificação**) 
 

<a name="msg002"/> 

### MSG002:  
Não há ativos cadastrados em sua carteira. Deseja salvá-la mesmo assim? (**Alerta**)  


<a name="msg003"/>  

### MSG003:  
Você tem certeza que deseja excluir definitivamente o registro? (**Alerta**)  


<a name="msg004"/>  

### MSG004: 
Confirma descartar as alterações? (**Notificação**)  


<a name="msg005"/>  

### MSG005:  
Falha na conexão. Tente novamente mais tarde ou verifique a sua conexão com a internet.(**Erro**)   


<a name="msg006"/>     

### MSG006:  
Erro ao realizar a importação da nota (**Erro**)  


<a name="msg007"/>    

### MSG007:  
{x} inserida com sucesso  (**Notificação**)  


<a name="msg008"/>    

### MSG008:  
Nota de corretagem importada com sucesso  (**Notificação**)  


<a name="msg009"/>    

### MSG009:  
O imposto devido relativo ao mês de mmm/yy é de R$ xxx,xx com vencimento em dd/mm/yy. (**Notificação**)     


<a name="msg010"/>    

### MSG010  
Não há imposto a pagar relativo ao mês mmm/yy. (**Notificação**)   


<a name="msg011"/>    

### MSG011  
Você não possui essa quantidade de xxxxxx em sua carteira. Confirma venda a descoberto? (**Notificação*)   


<a name="msg012"/>    

### MSG012  
Sua senha não está de acordo com os requisitos mínimos. Favor definir outra senha. (**Alerta**)   

 
<a name="msg013"/>    

### MSG013  
A data inicial da carteira não pode ser posterior à atual. (**Alerta**)  


<a name="msg014"/>    

### MSG014  
A sua carteira ainda não foi criada. Deseja criá-la agora? (**Notificação**)     


<a name="msg015"/>    

### MSG015  
Preço médio do ativo em carteira não pode ser igual ou menor que R$ 0,00. Insira o valor correto. (**Erro**)  


<a name="msg016"/>    

### MSG016  
Dados iniciais de Crédito de IRRF e Prejuízos em Operações Normais, Daytrade e com FII's não podem ser negativos. (**Erro**)


<a name="msg017"/>    

### MSG017 
Confirma a inserção dos campos {xxx} em branco? (**Alerta**)


  