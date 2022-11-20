![image](https://github.com/EnzoPellegrini/ElevadorProject/blob/main/diagrama-casos-de-uso.png)

# Especificação de Casos de Uso:

# Agente: Passageiro

# Caso de uso: Seleciona andar

### Pré-condição
* O Locador precisa estar cadastrado no sistema.

### Fluxo Principal
* Sistema solicita os dados referentes ao veículo que deseja ser cadastrado (tipo do veículo, marca, modelo, período de empréstimo, preço do empréstimo e, se necessário, informações específicas).
* Locador informa os dados referentes ao veículo:
   * Tipo do veículo;
   * Marca;
   * Modelo;
   * Período de Empréstimo;
   * Preço do Empréstimo;
   * Informações Específicas (Carros/Motos/Vans: Ano, Placa);
* Sistema informa para o locador os dados para que ele envie o carro para a realização da vistoria (Endereço, data e hora de funcionamento) e deixa o pedido de cadastro como pendente. [FS101]

### Fluxo Alternativo [FS101]
* Locador decide não enviar carro para vistoria.
   * Após um período de 5 dias, o pedido de cadastro de veículo é expirado e então o veículo não é liberado para poder ser alugado.

### Pós-condição
* Pedido de cadastro de veículo fica em espera até ou a vistoria ser realizada ou até o período máximo estabelecido de dias ser atingido.