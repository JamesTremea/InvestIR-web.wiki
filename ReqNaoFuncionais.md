# Requisitos Não Funcionais


## 1. Usabilidade
 
### 1.1 (RNF001) - Internacionalização
- O sistema deverá ter versões em Português(BR) e Inglês.  


## 2. - Segurança   

### 2.1 (RNF002) - Senhas e acesso    
- O sistema deve ter autenticação e autorização de acesso através de senhas armazenadas com uso de criptografia. Será usado o sistema Spring Security de autenticação.


## 3. Padrão de Navegação e Layout   

### 3.1 (RNF003) - Layout geral   
- O sistema deve apresentar uma interface gráfica padronizada, baseada no template StartBootstrap SB Admin 2. A janela será dividida em 3 partes: Uma barra superior com informações do Usuário logado, seleção de idioma, botão de logout e opções de exibição da tela; um menu de navegação entre as funcionalidades à esquerda ocupando, no máximo, 25% da largura da tela; e uma janela ocupando o restante da tela, onde aparecerão as informações e formulários relacionados à funcionalidade selecionada.

### 3.2 (RNF004) - Facilidade de uso 
- As funcionalidades deverão ser acessíveis em, no máximo, três cliques. Apenas funcionalidades que envolvam acesso a arquivos e navegação nos diretórios do sistema podem exigir mais de 3 cliques do Usuário.
 

## 4. Desempenho

### 4.1 (RNF005) - Tempo de resposta
- O tempo de resposta de chamada a uma página não deve ser superior a 5 segundos.


## 5. Interfaces com Sistemas Externos

### 5.1(RNF006) - Comunicação e rede  
- A comunicação com o servidor do sistema se dará através da Internet, protocolo TCP/IP padrão, acesso normal através da porta de comunicação 80, com velocidade mínima de download de 1 Mbps e upload mínimo de 360 kbps.
O envio de mensagens se dará através do protocolo POP3/SMTP para o email do Usuário.


