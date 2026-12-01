# Investigação inicial: campanha e Spartan Ops

## Hipóteses e limites

- **Rede:** a predição local pode reduzir a espera percebida pelo convidado, mantendo o anfitrião como autoridade. Ela exige tratar correções e sincronizar IA, veículos, dano, scripts, checkpoints e outras partes do mundo. Precisamos primeiro identificar o comportamento e os pontos de integração específicos de Halo 4.
- **Desempenho:** componentes do MCC podem contribuir para a carga, mas isso ainda não foi medido neste projeto. O custo também pode estar no próprio jogo, GPU, CPU, armazenamento, drivers ou configurações.
- **Referência:** o [Reclaimer](https://projectreclaimer.dev/engine) descreve seu cooperativo autoritativo com predição como experimental. A [equipe do MCC](https://www.halowaypoint.com/en-us/news/mcc-september-development-update-september-2021) documentou os modelos síncrono e assíncrono ao falar de Reach e ODST; essa explicação não comprova, por si só, os detalhes da implementação de Halo 4.

## Protocolo inicial

Começar os testes disponíveis no Linux com Steam e Proton, pois o Windows não está disponível no momento. Planejar testes independentes no Windows e, quando possível, sessões entre Windows e Linux; não presumir compatibilidade antes de testá-la. O ambiente de execução precisa permitir acesso ao jogo, à interface gráfica e à GPU para testes de desempenho representativos.

Registrar versão do jogo, sistema operacional, CPU, GPU, memória, resolução, taxas de atualização e quadros, configurações gráficas e de sincronização vertical, dispositivo de entrada e condições de rede. Registrar também a missão, dificuldade, ponto inicial e duração. Evitar compartilhar identificadores de contas, endereços IP ou outros dados pessoais nos resultados públicos.

1. Escolher uma cena reproduzível da campanha e outra de Spartan Ops. Em cada uma, repetir o mesmo percurso por cerca de dois minutos, três vezes, em jogo solo.
2. Repetir as cenas com dois jogadores, usando as mesmas configurações. Trocar quem hospeda e repetir. Registrar o tipo de conexão e, quando possível, RTT, variação e perda entre as máquinas, indicando como foram medidos.
3. Coletar tempos de quadro, mediana de FPS e percentis de tempo de quadro, além de uso de CPU/GPU quando houver ferramenta disponível. Registrar travamentos e desconexões. Usar a mesma ferramenta e configuração em todas as comparações.
4. Para estimar a latência de entrada, filmar com uma câmera de alta taxa de quadros o acionamento físico do botão e a primeira resposta visível na tela. Repetir a mesma ação pelo menos 20 vezes para cada jogador, nas condições solo, anfitrião e convidado. Registrar a taxa da câmera e a incerteza de aproximadamente um quadro de vídeo; usar a mesma tela e configurações em cada comparação. Isso mede a latência total visível, não apenas a rede.
5. Anotar também diferenças de comportamento, IA, veículos, scripts e checkpoints. Comparar resultados com as condições da sessão; não atribuir uma causa somente a partir de uma correlação.

Se não houver um segundo jogador ou câmera, iniciar com os testes de desempenho solo e deixar os demais como pendentes. Não há medições realizadas até o momento.

## Primeira prova de conceito

Após a coleta, documentar o caminho de inicialização e as interfaces disponíveis para a versão instalada. Avaliar primeiro uma prova de conceito de observação e medição, seguida de um experimento isolado de simulação autoritativa e predição em código próprio. Esse experimento só demonstrará o princípio de rede; integrar o comportamento à engine de Halo 4 é uma etapa distinta e ainda não demonstrada.

Antes de escolher a integração ou distribuir qualquer componente, examinar os [termos de MCC e modding](https://wpassets.halowaypoint.com/wp-content/2021/11/MCCandMODDING_EULA_ENG.pdf), inclusive a restrição sobre usar código do jogo em outra aplicação fora do ambiente MCC. Não incluir arquivos ou código do jogo no projeto.
