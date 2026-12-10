# Exercícios Cisco Packet Tracer

## Cenário 1 - Rede com duas máquinas
Monte uma rede local contendo apenas dois computadores conectados entre si. <br>

<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>



**Requisitos:**
- Utilizar dois computadores.
- Estabelecer a conexão física entre eles.
- Configurar endereços IPv4 na mesma rede.
- Verificar a comunicação entre os computadores utilizando o comando ping. <br>

**Justificativa:** explique qual tipo de conexão foi utilizado e por que ele atende à necessidade de
comunicação entre apenas dois dispositivos.

## Cenário 2 – Rede com seis máquinas utilizando apenas wireless
Monte uma rede local com seis computadores conectados exclusivamente por comunicação sem fio. <br>

<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Utilizar seis computadores.
- Utilizar um Access Point ou roteador wireless.
- Não utilizar cabos de rede para conectar os computadores.
- Configurar o acesso à rede wireless.
- Garantir que todos os computadores estejam na mesma rede IP.
- Testar a comunicação entre os dispositivos.<br>

**Justificativa:** explique por que a solução wireless é adequada para esse cenário e quais são suas vantagens
e limitações em comparação com uma rede cabeada.


## Cenário 3 – Rede com seis ou mais máquinas utilizando switch
Monte uma rede local com pelo menos seis computadores conectados por meio de um switch. <br>


<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Utilizar pelo menos seis computadores.
- Utilizar um switch como equipamento central de conexão.
- Conectar os computadores ao switch por meio de cabos.
- Configurar os endereços IPv4.
- Verificar a comunicação entre os dispositivos.<br>

**Justificativa:** explique a função do switch e por que ele é uma boa escolha para conectar vários
computadores em uma rede local.

## Cenário 4 – Rede com HUB e wireless
Monte uma rede local utilizando um HUB para conectar dispositivos cabeados e um Access Point para
disponibilizar conexões wireless. <br>

<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Utilizar pelo menos seis computadores.
- Utilizar um HUB.
- Utilizar um Access Point conectado ao HUB.
- Conectar parte dos computadores por cabo ao HUB.
- Conectar os demais computadores por wireless ao Access Point.
- Configurar os endereços IPv4 na mesma rede.
- Testar a comunicação entre os dispositivos cabeados e wireless. <br>

**Justificativa:** explique como os dispositivos cabeados e wireless conseguem se comunicar nessa topologia.
Apresente também as limitações do HUB nesse tipo de infraestrutura.

## Cenário 5 – Expansão de rede utilizando apenas HUB
Uma empresa possui uma rede local e precisa ampliar a quantidade de dispositivos conectados, mantendo
o uso de HUBs. <br>


<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Montar uma rede inicial com pelo menos quatro computadores conectados a um HUB.
- Demonstrar a expansão da rede utilizando um segundo HUB.
- Conectar os dois HUBs de maneira adequada.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a HUBs diferentes. <br>

**Justificativa:** explique como a expansão foi realizada e quais limitações devem ser consideradas ao utilizar
HUBs para ampliar uma rede.


## Cenário 6 – Expansão de rede utilizando apenas switch
Uma empresa possui uma rede local e precisa ampliar sua infraestrutura para atender a novos
computadores. <br>

<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Montar uma rede inicial com pelo menos quatro computadores conectados a um switch.
- Demonstrar a expansão utilizando um segundo switch.
- Interligar os switches.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a switches diferentes. <br>

**Justificativa:** explique como a expansão foi realizada e quais vantagens o switch apresenta em relação ao
HUB nesse cenário.


## Cenário 7 – Montagem e configuração de servidor DHCP
Monte uma rede local com um servidor DHCP responsável por distribuir automaticamente as
configurações IP dos computadores. <br>

<div align="center">
<img src="Imagens/WhatsApp Image 2026-12-10 at 19.20.11" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar e configurar o serviço DHCP.
- Definir um intervalo de endereços IP para distribuição.
- Configurar os computadores para obter endereço IP automaticamente.
- Verificar se os computadores receberam as configurações corretamente.
- Testar a comunicação entre os dispositivos. <br>

<div align="center">
<img src="Imagens/WhatsApp Image 2026-12-10 at 19.21.11 alt="Descrição" width="800"/>
</div>



**Justificativa:** explique a finalidade do DHCP e por que a distribuição automática de endereços IP facilita a
administração de uma rede.

## Cenário 8 – Montagem e configuração de servidor HTTP
Monte uma rede local contendo um servidor HTTP responsável por disponibilizar uma página web aos
computadores da rede. <br>

<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>


**Requisitos:**
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar o serviço HTTP.
- Personalizar o conteúdo da página inicial, identificando a empresa ou o serviço disponibilizado.
- Acessar a página web a partir dos computadores utilizando o navegador do Packet Tracer. <br>

**Justificativa:** explique a finalidade do serviço HTTP e como ele permite disponibilizar informações aos
usuários da rede.

## Cenário 9 – Montagem e configuração de servidor DNS
Monte uma rede local contendo um servidor DNS responsável por resolver nomes de domínio para
endereços IP. <br>


<div align="center">
<img src="Imagens/" alt="Descrição" width="800"/>
</div>

**Requisitos:**
- Utilizar pelo menos quatro computadores.
- Utilizar um switch.
- Adicionar um servidor à rede.
- Configurar um endereço IP fixo no servidor.
- Habilitar o serviço DNS.
- Criar pelo menos dois registros de nomes associados a endereços IP.
- Configurar os computadores para utilizar o servidor DNS.
- Testar a resolução dos nomes cadastrados. <br>

**Justificativa:** explique a finalidade do DNS e por que ele é importante para facilitar o acesso aos serviços de
rede.
