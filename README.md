Park Sense: Estacionamento inteligente, simplificado

> Projeto prático de tecnologia desenvolvido na disciplina de Arquitetura de Computadores. (UPE Campus Caruaru)
> Professor: Fernando Ferreira de Carvalho

👥 Integrantes da Equipe
- Victor Antônio Moreira Aires (GitHub: VK1ngg)
- Pedro Ferreira Luna Rocha (GitHub: MateusHFSantos)
- Mateus Henrique Ferreira dos Santos (GitHub: Pedroflrocha)
- Caua Gabriel da Silva (GitHub: gabcaua)

📖 1. Contexto

No dia a dia, o transporte de automóveis, incluindo, mas não se limitando a carros e motos, tornou-se amplicado em grande massa e realmente indispensável para a mobilidade do dia a dia da maioria das pessoas. Com essa amplicação de uso, também mostra-se necessário a criação de grandes estacionamentos para comportar a permanência de automóveis em um determinado local.

Porém, quanto maior o estacionamento, mais difícil é encontrar vagas para o automóvel. Os motoristas são forçados a percorrer uma maior distância e gastar ainda mais tempo somente para estacionar o seu carro, e ainda assim, há a possibilidade de não houver alguma, e a longa procura ter sido em vão.

Tendo em vista esse problema, como estudantes de Sistemas de Informação, podemos desenvolver uma solução que melhore a busca de vagas: Usando censores e LEDs, seria possível criar um sistema em que LEDs posicionadas em cima de cada vaga poderiam indicar se a vaga está sendo ocupada ou não, e assim a busca se tornaria mais fácil e orientada, pois as luzes já indicariam mais facilmente do que o motorista poderia ver dentro de seu automóvel.

⚙️ 2. Funcionalidades do Dispositivo
- Análise da ocupação de um espaço
- LEDs reativas ao sinal dos censores.
- Contagem de vagas disponíveis.

🛠️ 3. Especificações Técnicas e Componentes
1 Sensor de distância ultrassônico (quatro pinos) (DIST1)
1 Verde LED (D2)
Arduino Uno R3 (U1)
1 Vermehlo LED (D1)
2 Resistores de 330Ω
1 Placa de ensaio pequena

🔌 4. Diagrama de Conexões (Pinout)

<img width="653" height="505" alt="image" src="https://github.com/user-attachments/assets/d892451b-0389-4cfc-be62-531c5427e98e" />

🚀 5. Instruções de Compilação e Gravação
1. Clone o repositório: https://github.com/VK1ngg/Park-Sense.git
2. Conecte o Arduino ao computador por USB
3. Selecione o modelo da placa e a porta no menu Ferramentas do IDE
4. Selecione o Arquivo "ParkSenses" para enviar
5. Clique em Enviar
