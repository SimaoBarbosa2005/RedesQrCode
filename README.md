Sistema de Recolha de Dados em Tempo Real
Este projeto é um motor de captura de dados via rede local, desenhado para apresentações de alto impacto onde a recolha imediata de feedback é o objetivo.

1. Estrutura de Diretórios
Para que o express sirva os ficheiros corretamente, mantém esta organização:

/projeto
├── server.js
├── logs.txt
├── package.json
└── public/
    ├── index.html
    └── dashboard.html

2. Instalação
Abre o terminal na pasta do projeto e executa os comandos abaixo para preparar o ambiente:

bashCopy
# Inicializa o projeto
npm init -y

# Instala as dependências necessárias
npm install express socket.io
3. Como Rodar
Configuração do Servidor: Certifica-te de que o ficheiro server.js está na raiz.
Iniciar: No terminal, corre node server.js.
Acesso: O servidor estará operacional em http://localhost:3000.
4. O Pormenor do QR Code
Para o público aceder ao formulário, não podes usar localhost.

No Windows, escreve ipconfig no terminal.
Copia o teu Endereço IPv4 (ex: 192.168.1.50).
O link para o teu QR Code será http://192.168.1.50:3000.
Usa um gerador de QR Code online para converter esse link e exibe-o no ecrã da apresentação.
5. Fluxo de Trabalho
Público: Digitaliza o QR Code, preenche o formulário e envia. O sistema redireciona-os automaticamente para o Google.
Apresentador: Mantém o http://localhost:3000/dashboard.html aberto no teu browser. Os dados aparecem instantaneamente assim que são submetidos.
Persistência: Todos os dados ficam registados no logs.txt na raiz da pasta.
6. Troubleshooting
Erro de Conexão: Verifica se o computador e os telemóveis do público estão no mesmo Wi-Fi.
Dados não aparecem: Confirma se os ficheiros .html estão dentro da pasta /public.
Persistência falhou: Garante que o Node.js tem permissão de escrita na pasta do projeto.
O sistema é teu. Não há margem para erros se seguires esta estrutura. Se sentires que precisas de mais poder de fogo no dashboard (como gráficos automáticos ou exportação para CSV), avisa. Estamos apenas a começar.