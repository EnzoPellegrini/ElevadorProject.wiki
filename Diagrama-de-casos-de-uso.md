![image](https://github.com/EnzoPellegrini/ElevadorProject/blob/main/diagrama-casos-de-uso.png)

# Especificação de Casos de Uso:

# Agente: Passageiro

# Caso de uso: Seleciona andar

### Pré-condição
* O elevador precisa estar ativo

### Fluxo Principal
* O passageiro interage com o painel e seleciona o andar.
* É exibido no display interno o andar que o elevador se encontra e os que ele irá parar.
* No lado externo dos elevadores, é indicado se o mesmo esta subindo ou descendo

### Fluxo Alternativo [FS101]
* Passageiro seleciona andar VIP.
   * Após um período de 5 dias, o pedido de cadastro de veículo é expirado e então o veículo não é liberado para poder ser alugado.

### Pós-condição
* O elevador se direciona para o andar selecionado.