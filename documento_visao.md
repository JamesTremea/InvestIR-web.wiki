# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema_  



## 2. Descrição do Problema  
 - A dificuldade observada no cálculo do Imposto de Renda a ser pago sobre as operações em renda variável  
 - afeta a todos os investidores, principalmente os que não dispõem de uma assessoria contábil especializada em Direito Tributário.
 - Isto pode resultar em prejuízo financeiro por pagamento de impostos não devidos bem como multas por inadimplência ou atraso no pagamento dos impostos devidos.  
 - Uma solução de sucesso seria o desenvolvimento de um sistema capaz de calcular automaticamente o valor do imposto de renda devido sobre as operações em renda variável, evitando o pagamento de tributos indevidos ou o não pagamento destes, o que pode gerar multas por inadimplência e juros por atraso.



## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: Usuário comum  
   - **Descrição**: Pequeno ou médio investidor da Bolsa de Valores que não dispõe de assessoria contábil especializada em Direito Tributário.  
   - **Responsabilidades**: Fornecer e gerenciar suas informações de login, pessoais e de contato para efeitos de cadastro no sistema;  
Fornecer informações relacionadas à sua carteira de investimentos para melhor utilizar as funcionalidades do sistema;  
Fornecer informações de todas as transações financeiras executadas em renda variável;  
Informar ao time de desenvolvimento sobre necessidades de ajuste ou adequação das funcionalidades.   

 2. **Nome**: Usuário premium  
   - **Descrição**: Idem ao Usuário comum, porém adquiriu o pacote premium, pago.  
   - **Responsabilidades**: Além das responsabilidades do Usuário Comum:  
Oferece suporte financeiro ao sistema;  
Define as principais funcionalidades do sistema.  

 3. **Nome**: Administrador  
   - **Descrição**: Usuário especial que gerencia os dados de acesso dos usuários.  
   - **Responsabilidades**: Gerencia dados de acesso primário dos usuários às suas contas, como Login(Username), nome e e-mail;  
Redefine a senha do Usuário quando solicitado a fazê-lo;  
Zelar pela segurança e confidencialidade dos dados dos Usuários;  
Encaminha mensagens críticas relacionadas ao sistema a todos os usuários deste;  
Encaminha mensagens não críticas, sejam elas relacionadas ao sistema ou de patrocinadores, a todos os Usuários comuns bem como aos Usuários Premium que tenham concordado previamente em recebê-las.   


### Time de Desenvolvimento  (Fornecedor)

 1. **Nome**: Professor - Rodrigo Perozzo Noll  
   - **Descrição**: Professor da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017.  
   - **Responsabilidades**: Será responsável pelo gerenciamento do projeto, orientando seu aluno para que esse possa executar a análise, o desenvolvimento, testes, implementação e correções do sistema.   

2. **Nome**: Aluno - James Maurício Tremea  
   - **Descrição**: Aluno da disciplina de Laboratório de Desenvolvimento de Software do Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas do primeiro semestre de 2017.  
   - **Responsabilidades**: Será responsável pela execução da análise, elaboração da documentação, pelo desenvolvimento, pela realização de testes, pela implementação e pela correção de falhas do sistema.   



## 4. Descrição do Produto  
 - Para pequenos ou médios investidores na Bolsa de Valores  
 - Que necessitam de um produto destinado ao cálculo correto e simples do imposto devido sobre suas operações financeiras  
 - O aplicativo InvestIR  
 - É um sistema de cálculo dos tributos federais sobre as operações na Bolsa de Valores  
 - Que tem como principal benefício a automatização do cálculo dos tributos, levando em consideração todas as deduções previstas na legislação tributária bem como os prejuízos históricos acumulados pelo investidor evitando, assim, o pagamento de tributos indevidos bem como multas por inadimplência.  
 - Ao contrário de outros sistemas, como Calc1, que é cobrado por mês em que é usado,  
 - Nosso produto tem apenas um custo inicial de aquisição, não sendo cobrado nada mais dos usuários.   



## 5. Necessidades e Funcionalidades do Produto  

### 1. Manter informações do Usuário   
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Cadastrar Usuário  
       - Usuário realiza cadastro no sistema;
    2. Manter dados pessoais do Usuário  
       - Usuário mantém seus dados pessoais atualizados no sistema;  
    3. Redefinir senha de acesso do Usuário  
       - Usuário ou Administrador redefinem a senha de acesso ao sistema; 

### 2. Manter informações da carteira do Usuário 
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Inclusão inicial dos dados da carteira  
       - O Usuário insere as informações de sua carteira de investimentos bem como seu crédito acumulado de IRRF e seus saldos credores em FIIs, operações Normais e Daytrade, caso existam.
    2. Inclusão de notas de corretagem manualmente 
       - O Usuário insere, de forma manual, os dados das notas de corretagem das operações realizadas em bolsa.  
    3. Inclusão de notas de corretagem de forma automatizada 
       - O Usuário importa, de forma automatizada, os dados das notas de corretagem das operações realizadas em bolsa, a partir de arquivos do tipo .xls, .xlsx, XML, formato CSV ou PDF(Não é garantida a total compatibilidade). Esta funcionalidade estará disponível apenas para os usuários Premium.

### 3. Calcular imposto devido  
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Calcular o imposto devido sobre as operações realizadas no mês  
       - O sistema calcula o imposto, caso exista, sobre as operações em renda variável realizadas pelo Usuário no mês, respeitando todas as regras e legislação a elas pertinentes. 
	Esse cálculo deverá ser feito no início (após o terceiro dia útil) do mês subsequente às operações realizadas e deverá ficar disponível para pesquisa pelo usuário a qualquer tempo.  
 
### 4. Gerar DARF mensal para pagamento do IR 
 - **Benefício**: Interessante 
 - **Funcionalidades**:  
    1. Geração de DARF:
	- Caso haja imposto a pagar, calculado na funcionalidade 3.1, o sistema deve gerar, no início do mês seguinte, um DARF com as informações necessárias para a quitação dos tributos devidos, bem como a sua data de vencimento. Esta funcionalidade estará disponível apenas para os usuários Premium.  

### 5. Alertar o usuário da existência de imposto a pagar  
 - **Benefício**: Crítico 
 - **Funcionalidades**:  
    1. Alerta de imposto devido em janela do sistema:
	- O sistema deve alertar o usuário, através de uma janela de alerta no próprio sistema, de que há imposto a pagar sobre as operações do mês anterior. 
    2. Envio de mensagem por correio eletrônico:  
       - O sistema deve enviar ao usuário um e-mail informando que há imposto a pagar sobre as operações do mês anterior. Esta funcionalidade estará disponível apenas para os usuários Premium e está sujeita à disponibilidade de servidores e sistemas que não estão sob a responsabilidade do Fornecedor. 

### 6. Registrar operações diversas   
 - **Benefício**: Importante 
 - **Funcionalidades**:  
    1. Registro de operações diversas realizadas na carteira  
       - O Usuário registra operações realizadas em sua carteira que não são relacionadas à compra e/ou venda de ativos, como desdobramentos, agrupamentos, bonificações, fusões, etc...  
    2. Recálculo da carteira  
       - O Sistema atualiza os dados da carteira a partir das informações inseridas na funcionalidade 6.1

### 7. Gerar relatório anual para fins de declaração de ajuste anual do IRPF   
 - **Benefício**: Importante 
 - **Funcionalidades**:  
    1. Gerar relatório anual 
       - O sistema gera um relatório completo com todas as informações necessárias para o preenchimento da Declaração de Ajuste Anual do IRPF, separado por cada tipo de ficha a ser preenchido na declaração. Esta funcionalidade estará disponível apenas para os usuários Premium.  



## 6. Proposta de Solução Tecnológica Escolhida  
<sub> Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc. </sub>  
### Hardware
Computador desktop ou notebook com:
- Processador: Core i3 2.30 Ghz ou superior
- Tela de 14" ou acima com resolução a partir de 1024 x 768
- Memória RAM de 4GB 
- HD a partir de 500GB 
- Placa de vídeo integrada
- Placa de rede / wireless;  
Impressora laser ou jato de tinta - opcional;

### Software
- Sistema Operacional: Windows 7 ou versões mais recentes;
- Navegador: Chrome, Firefox, Opera ou Internet Explorer.

### Rede
- Internet: banda de transmissão da rede no mínimo, 1 Mbps para download e 360KBps para upload. 
- Navegador: utilizar o protocolo HTTP, sendo desejável que o URL do sistema esteja cadastrado como site confiável.



## 7. Restrições  
Sistema será suportado pelos navegadores Firefox, Chrome e Internet Explorer 8.

Sistema necessita da Jre 1.8 para realizar o deploy em ambiente de produção.

Sistema comporta dispositivos com diferentes tamanhos de tela.

