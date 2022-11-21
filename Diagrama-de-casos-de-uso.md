![image](https://github.com/EnzoPellegrini/ElevadorProject/blob/main/diagrama-casos-de-uso4.png)

# Especificação de Casos de Uso:

# Agente: Passageiro

# Caso de uso: Seleciona andar

### Pré-condição
* O elevador precisa estar ativo

### Fluxo Principal
* O passageiro interage com o painel e seleciona o andar.
* É exibido no display interno o andar que o elevador se encontra e os que ele irá parar.
* No lado externo dos elevadores, é indicado se o mesmo esta subindo ou descendo

### Pós-condição
* O elevador se direciona para o andar selecionado.

# Agente: Periféricos

# Caso de uso: Verifica carga maxima

### Pré-condição
* O elevador precisa estar ativo

### Fluxo Principal
* O display interno do elevador informa a ultrapassagem da carga máxima permitida.
* O elevador não fecha as portas, evitando que os passageiros sejam levados para o andar de destino, até a retirada do excesso de carga.

### Pós-condição
* Assim que for feita a retirada do excesso de carga, as portas são fechadas e o elevador se direciona ao andar de destino.

# Caso de uso: Verifica incêndio

### Pré-condição
* O elevador precisa estar ativo

### Fluxo Principal
* O display interno do elevador exibe o alerta de incêndio.
* O elevador se dirige ao térreo. [FS101]

### Fluxo Alternativo [FS101]
* Caso o elevador já esteja localizado no térreo e sem passageiros, as portas continuam abertas e o alerta em exibição.

### Pós-condição
* O elevador não se movimenta enquanto o alerta estiver ativo.

# Caso de uso: Verifica emergencia

### Pré-condição
* O elevador precisa estar ativo

### Fluxo Principal
* O display interno do elevador exibe o alerta de emergencia.
* O elevador se dirige ao andar mais próximo.
* As portas do elevador se abrem
* Assim que todos os passageiros saírem do elevador, as portas se fecham.

### Pós-condição
* O elevador não se movimenta enquanto o alerta estiver ativo.

# Caso de uso: Verifica camera interna.

### Pré-condição
* O elevador precisa estar ativo.
* O passageiro deve selecionar um andar VIP.

### Fluxo Principal
* A câmera do elevador é ativada para efetuar o reconhecimento facial do passageiro. [FS102]

### Fluxo Alternativo [FS102]
* Caso o passageiro não seja reconhecido como VIP, o elevador não é autoriza a levar o passageiro ao andar VIP.

### Pós-condição
* O elevador se direciona ao andar VIP selecionado pelo passageiro.

# Agente: Master

# Caso de uso: Acessar sistema

### Pré-condição
* O usuário master deve estar cadastrado no sistema com as devidas permissões

### Fluxo Principal
* O usuário master insere suas credencias e efetua o login no sistema.[FS103]

### Fluxo Alternativo [FS103]
* Caso as credenciais estejam incorretas, o login é negado pelo sistema.

### Pós-condição
* O usuário master é autenticado no sistema.

# Caso de uso: Cadastrar usuários

### Pré-condição
* O usuário mestre deve estar logado no sistema.

### Fluxo Principal
* O usuário mestre poderá criar novos usuários.

### Pós-condição
* O usuário master cadastrou um novo usuário.

# Caso de uso: Deletar usuários

### Pré-condição
* O usuário mestre deve estar logado no sistema.

### Fluxo Principal
* O usuário mestre poderá deletar usuários.

### Pós-condição
* O usuário master deletou um usuário.

# Caso de uso: Gerenciar autorizações

### Pré-condição
* O usuário mestre deve estar logado no sistema.

### Fluxo Principal
* O usuário mestre poderá atribuir a permissão de master a usuários.
* O usuário mestre poderá atribuir a permissão de controlador a usuários.

### Pós-condição
* O usuário master atribui as permissões aos devidos usuários.

# Caso de uso: Grava log

### Pré-condição
* O usuário master deve estar logado no sistema.
* O usuário master deve ter tomado uma ação no sistema.

### Fluxo Principal
* O usuário master utilizou alguma ação no sistema.

### Pós-condição
* Logs com data e horário são registrados com as ações tomadas pelo usuário master e seu login.

# Agente: Controlador

# Caso de uso: Acessar sistema

### Pré-condição
* O usuário controlador deve estar cadastrado no sistema com as devidas permissões

### Fluxo Principal
* O usuário controlador insere suas credencias e efetua o login no sistema.[FS104]

### Fluxo Alternativo [FS104]
* Caso as credenciais estejam incorretas, o login é negado pelo sistema.

### Pós-condição
* O usuário controlador é autenticado no sistema.

# Caso de uso: Configura elevadores

### Pré-condição
* O usuário controlador deve estar logado no sistema.

### Fluxo Principal
* O usuário controlador insere no sistema a quantidade de elevadores do hotel.
* O usuário controlador insere no sistema a quantidade de andares do hotel.
* O usuário controlador insere no sistema quais desses andares são VIP. [FS105]
* O usuário controlador poderá ativar/desativar os elevadores.

### Fluxo Alternativo [FS105]
* Caso existam andares VIP, o usuário controlador insere no sistema quais passageiros possuem permissão desses andares VIP.

### Pós-condição
* O usuário controlador configurou com sucesso os elevadores.

# Caso de uso: Grava log

### Pré-condição
* O usuário controlador deve estar logado no sistema.
* O usuário controlador deve ter tomado uma ação no sistema.

### Fluxo Principal
* O usuário controlador utilizou alguma ação no sistema.


### Pós-condição
* Logs com data e horário são registrados com as ações tomadas pelo usuário controlador e seu login.