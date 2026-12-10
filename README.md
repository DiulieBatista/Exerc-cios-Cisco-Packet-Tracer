# Exercícios Cisco Packet Tracer

## Cenário 1 - Rede com duas máquinas
Monte uma rede local contendo apenas dois computadores conectados entre si. <br>

<div align="center">
<img width="585" height="249" alt="WhatsApp Image 2026-12-10 at 19 20 11" src="https://github.com/user-attachments/assets/d3764b39-4e39-40c8-8393-fe8b04577339" />
</div>

**Requisitos:**
- Utilizar dois computadores.
- Estabelecer a conexão física entre eles.
- Configurar endereços IPv4 na mesma rede.
- Verificar a comunicação entre os computadores utilizando o comando ping. <br>

<div align="center">
<img width="876" height="885" alt="WhatsApp Image 2026-12-10 at 19 21 11" src="https://github.com/user-attachments/assets/9f4b282d-f272-449a-8cfc-2a44519a28d8" />
</div>

**Justificativa:** Neste cenário, foi utilizada uma conexão cabeada direta entre dois computadores, por meio de um cabo de rede Ethernet, sem a necessidade de equipamentos intermediários, como switches ou HUBs.

Essa conexão é adequada por se tratar de uma rede composta por apenas dois dispositivos, proporcionando uma comunicação simples, estável e de baixo custo.

A configuração dos endereços IPv4 na mesma rede permite a comunicação direta entre os computadores, que pode ser verificada por meio do comando ping, utilizando o protocolo ICMP.

## Cenário 2 – Rede com seis máquinas utilizando apenas wireless
Monte uma rede local com seis computadores conectados exclusivamente por comunicação sem fio. <br>

<div align="center">
<img width="490" height="375" alt="WhatsApp Image 2026-12-10 at 19 38 38" src="https://github.com/user-attachments/assets/30585b0e-6710-4e75-9128-e9c23b33854d" />
</div>


**Requisitos:**
- Utilizar seis computadores.
- Utilizar um Access Point ou roteador wireless.
- Não utilizar cabos de rede para conectar os computadores.
- Configurar o acesso à rede wireless.
- Garantir que todos os computadores estejam na mesma rede IP.
- Testar a comunicação entre os dispositivos.<br>

<div align="center">
<img width="875" height="892" alt="WhatsApp Image 2026-12-10 at 19 36 35" src="https://github.com/user-attachments/assets/e868a7e7-fd9a-4b37-919e-58fdd5bb9664" />
</div>

<div align="center">
<img width="879" height="884" alt="WhatsApp Image 2026-12-10 at 19 37 44" src="https://github.com/user-attachments/assets/a230c67f-47c3-4fa3-9693-05ad6607484d" />
</div>

**Justificativa:** Neste cenário, foi utilizada uma rede wireless para conectar seis computadores por meio de um equipamento central de comunicação sem fio. Todos os dispositivos foram configurados na mesma rede IPv4, possibilitando a troca de dados sem a necessidade de cabos de rede.

A tecnologia wireless é adequada para esse cenário por proporcionar maior mobilidade, flexibilidade na instalação dos equipamentos, facilidade de expansão e redução da necessidade de cabeamento físico.

Entretanto, em comparação com uma rede cabeada, a comunicação wireless apresenta algumas limitações, como interferências eletromagnéticas, alcance limitado, variações na velocidade de transmissão e maior exposição a acessos não autorizados quando não configurada adequadamente.

Dessa forma, a utilização de uma rede wireless é uma solução eficiente para ambientes que necessitam de mobilidade e praticidade, desde que sejam adotadas medidas adequadas de segurança e configuração da rede.

## Cenário 3 – Rede com seis ou mais máquinas utilizando switch
Monte uma rede local com pelo menos seis computadores conectados por meio de um switch. <br>


<div align="center">
<img width="716" height="589" alt="WhatsApp Image 2026-12-10 at 19 52 13" src="https://github.com/user-attachments/assets/70ee63e7-70f4-42a1-b481-2192660e27c4" />
</div>


**Requisitos:**
- Utilizar pelo menos seis computadores.
- Utilizar um switch como equipamento central de conexão.
- Conectar os computadores ao switch por meio de cabos.
- Configurar os endereços IPv4.
- Verificar a comunicação entre os dispositivos.<br>

<div align="center">
<img width="874" height="892" alt="WhatsApp Image 2026-12-10 at 19 54 15" src="https://github.com/user-attachments/assets/f740da99-b0ff-4e18-aabd-c71b97459cb1" />
</div>

<div align="center">
<img width="872" height="886" alt="WhatsApp Image 2026-12-10 at 19 54 31" src="https://github.com/user-attachments/assets/4b23db19-99d7-4a52-9f84-8c75a100dd24" />
</div>

**Justificativa:** O switch é um equipamento de rede responsável por interligar dispositivos em uma rede local (LAN). Ele utiliza os endereços MAC para identificar os dispositivos conectados e encaminhar os quadros de dados para as portas correspondentes aos destinatários.

A utilização do switch é uma boa escolha para conectar vários computadores, pois proporciona maior eficiência na transmissão de dados, reduz colisões e permite a comunicação simultânea entre os dispositivos.

Neste cenário, foi adotada a topologia em estrela, na qual os seis computadores são conectados a um switch central, facilitando a organização, a manutenção e a identificação de possíveis falhas na rede.


## Cenário 4 – Rede com HUB e wireless
Monte uma rede local utilizando um HUB para conectar dispositivos cabeados e um Access Point para
disponibilizar conexões wireless. <br>

<div align="center">
<img width="633" height="596" alt="WhatsApp Image 2026-12-10 at 20 27 11" src="https://github.com/user-attachments/assets/3d62f873-cdd6-42a3-bc2d-d805633de22c" />
</div>


**Requisitos:**
- Utilizar pelo menos seis computadores.
- Utilizar um HUB.
- Utilizar um Access Point conectado ao HUB.
- Conectar parte dos computadores por cabo ao HUB.
- Conectar os demais computadores por wireless ao Access Point.
- Configurar os endereços IPv4 na mesma rede.
- Testar a comunicação entre os dispositivos cabeados e wireless. <br>

<div align="center">
<img width="873" height="889" alt="WhatsApp Image 2026-12-10 at 20 26 59" src="https://github.com/user-attachments/assets/faacff18-956b-429e-95f9-cc43d0d1ce93" />

</div>


**Justificativa:** Neste cenário, foi desenvolvida uma rede local híbrida, utilizando um HUB para conectar os computadores cabeados e um Access Point para disponibilizar conexões wireless.

O HUB é responsável por interligar os dispositivos cabeados, repetindo os sinais recebidos para as demais portas. O Access Point funciona como uma ponte entre a rede cabeada e a rede sem fio, permitindo que os dispositivos wireless se comuniquem com os computadores conectados ao HUB.

A comunicação entre os dispositivos é possível porque todos estão configurados na mesma rede IPv4, utilizando a mesma máscara de sub-rede.

Entretanto, o HUB apresenta limitações, pois não possui capacidade de identificar os endereços MAC dos destinatários, repetindo os sinais para todas as demais portas. Isso resulta no compartilhamento da largura de banda, maior possibilidade de colisões, menor desempenho e menor privacidade na transmissão dos dados.

Por esses motivos, em infraestruturas modernas, recomenda-se a utilização de switches em substituição aos HUBs, proporcionando maior eficiência e melhor controle do tráfego de rede.

## Cenário 5 – Expansão de rede utilizando apenas HUB
Uma empresa possui uma rede local e precisa ampliar a quantidade de dispositivos conectados, mantendo
o uso de HUBs. <br>


<div align="center">
<img width="858" height="605" alt="image" src="https://github.com/user-attachments/assets/16dbaf6f-e6fc-4f80-b95b-9b8a554f2907" />
</div>


**Requisitos:**
- Montar uma rede inicial com pelo menos quatro computadores conectados a um HUB.
- Demonstrar a expansão da rede utilizando um segundo HUB.
- Conectar os dois HUBs de maneira adequada.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a HUBs diferentes. <br>


<div align="center">
<img width="878" height="891" alt="image" src="https://github.com/user-attachments/assets/071c7978-b625-4d2d-a7fe-bb4919562640" />
</div>

<div align="center">
<img width="858" height="884" alt="image" src="https://github.com/user-attachments/assets/9bd2cf8b-d87a-4738-b7c2-ba825e82edb4" />
</div>


**Justificativa:** Neste cenário, a expansão da rede local foi realizada por meio da interligação de dois HUBs, permitindo aumentar a quantidade de computadores conectados de quatro para oito dispositivos, mantendo todos na mesma rede IPv4.

Os HUBs são responsáveis por repetir os sinais recebidos para todas as demais portas, possibilitando a comunicação entre computadores conectados a equipamentos diferentes, sem a necessidade de alterar a estrutura lógica da rede.

Entretanto, a utilização de HUBs apresenta limitações, como o compartilhamento da largura de banda, o aumento da possibilidade de colisões, a redução do desempenho conforme a quantidade de dispositivos conectados e a menor segurança na transmissão dos dados.

Embora essa solução permita ampliar a rede de maneira simples e com baixo custo, a utilização de switches é mais recomendada em ambientes empresariais, pois proporciona maior eficiência, melhor gerenciamento do tráfego e melhor desempenho na comunicação entre os dispositivos.


## Cenário 6 – Expansão de rede utilizando apenas switch
Uma empresa possui uma rede local e precisa ampliar sua infraestrutura para atender a novos
computadores. <br>

<div align="center">
<img width="941" height="589" alt="image" src="https://github.com/user-attachments/assets/cd04f27b-e808-4561-acdf-5766cce3fc41" />

</div>


**Requisitos:**
- Montar uma rede inicial com pelo menos quatro computadores conectados a um switch.
- Demonstrar a expansão utilizando um segundo switch.
- Interligar os switches.
- Adicionar pelo menos quatro novos computadores.
- Manter todos os dispositivos na mesma rede IP.
- Testar a comunicação entre computadores conectados a switches diferentes. <br>

<div align="center">
<img width="878" height="890" alt="image" src="https://github.com/user-attachments/assets/4cf43fb1-385f-4ff9-9e29-e7420429c1f4" />
</div>
<div align="center">
<img width="875" height="890" alt="image" src="https://github.com/user-attachments/assets/28513167-ec14-400a-ac36-8e48942eff62" />
</div>


**Justificativa:** Neste cenário, a expansão da rede local foi realizada por meio da interligação de dois switches, permitindo aumentar a quantidade de computadores conectados de quatro para oito dispositivos, mantendo todos na mesma rede IPv4.

Os switches utilizam os endereços MAC para identificar os dispositivos conectados e encaminhar os quadros de dados às portas correspondentes aos destinatários, possibilitando a comunicação entre computadores conectados a switches diferentes.

Em comparação com o HUB, o switch apresenta vantagens como maior eficiência na transmissão de dados, redução de colisões, melhor aproveitamento da largura de banda e possibilidade de comunicação simultânea entre os dispositivos.

Dessa forma, a utilização de switches para a expansão da rede proporciona maior desempenho, estabilidade, segurança e escalabilidade, sendo uma solução mais adequada para infraestruturas empresariais que necessitam ampliar a quantidade de dispositivos conectados sem comprometer a qualidade da comunicação.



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

</div>



**Justificativa:** explique a finalidade do DHCP e por que a distribuição automática de endereços IP facilita a
administração de uma rede.

## Cenário 8 – Montagem e configuração de servidor HTTP
Monte uma rede local contendo um servidor HTTP responsável por disponibilizar uma página web aos
computadores da rede. <br>

<div align="center">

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
