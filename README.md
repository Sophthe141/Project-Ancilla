<p align="center">
  <img src="assets/project-ancilla-banner.png" alt="Banner do Project Ancilla: uma figura estilizada sobre um fundo roxo espacial" width="100%">
</p>

<h1 align="center">Project Ancilla</h1>

<p align="center">
  Uma iniciativa de fãs para cuidar da experiência de Halo 4.
  <br>
  <strong>Campanha · Spartan Ops · Cooperativo</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-pesquisa%20inicial-7e3b79?style=flat-square" alt="Status: pesquisa inicial">
  <img src="https://img.shields.io/badge/foco-Halo%204-a04472?style=flat-square" alt="Foco: Halo 4">
  <img src="https://img.shields.io/badge/plataformas-Windows%20%7C%20Linux-604978?style=flat-square" alt="Plataformas pretendidas: Windows e Linux">
</p>

---

**Project Ancilla** é uma iniciativa de Sophthe141 dedicada a melhorar a experiência de Halo 4 no **Halo: The Master Chief Collection para Steam**. Inspirado pelo Project Reclaimer, o projeto nasce do desejo de dar mais atenção à campanha e a Spartan Ops, preservando aquilo que torna Halo 4 especial.

> **Em pesquisa inicial.** Ainda não há versão jogável, ganhos de desempenho comprovados ou solução de rede implementada. As ideias abaixo são objetivos e caminhos de investigação.

## Nossa missão

- **Campanha e Spartan Ops:** cuidar das experiências solo e cooperativa, mantendo missões, mecânicas e identidade do jogo em vista.
- **Cooperativo mais responsivo:** investigar o atraso nos comandos dos jogadores convidados e maneiras de reduzi-lo sem perder a consistência da sessão.
- **Melhor desempenho:** identificar as causas de quedas de FPS e irregularidades nos tempos de quadro, e avaliar melhorias com medições reproduzíveis.
- **Windows e Linux:** projetar para as duas plataformas e investigar a compatibilidade entre elas. Os primeiros testes possíveis serão no Linux com Steam e Proton; o Windows será validado quando estiver disponível.

## O caminho

Uma das ideias a estudar é a simulação autoritativa no anfitrião com predição local para os convidados, inspirada na opção experimental de cooperativo descrita pelo [Project Reclaimer](https://projectreclaimer.dev/engine). Em termos simples, o anfitrião mantém a referência do mundo enquanto cada jogador pode ver sua própria movimentação responder mais cedo. Ainda é necessário investigar como isso poderia funcionar em Halo 4, incluindo IA, veículos, scripts, dano e checkpoints.

Também vamos investigar o custo dos componentes do MCC e outras possíveis causas de desempenho. Uma integração mais leve ou um launcher próprio são possibilidades futuras, não soluções escolhidas ou comprovadas.

## Próximos passos

- [ ] Preparar o ambiente Linux com MCC, Halo 4 e Proton.
- [ ] Registrar uma referência de desempenho na campanha e em Spartan Ops.
- [ ] Medir a resposta dos comandos em solo e, quando possível, no cooperativo.
- [ ] Investigar o funcionamento da rede e os pontos de integração disponíveis para Halo 4.
- [ ] Explorar uma prova de conceito de rede em código próprio e avaliar sua integração com o jogo.
- [ ] Validar comportamento e desempenho no Windows quando houver acesso.

O [plano de investigação inicial](docs/investigacao-inicial.md) reúne hipóteses, testes e limitações. Ele será atualizado conforme surgirem resultados.

## Referências

- [Project Reclaimer: Reclaimer Engine](https://projectreclaimer.dev/engine) — inspiração para a pesquisa sobre cooperativo e desempenho.
- [Halo 4 Mod Tools na Steam](https://store.steampowered.com/app/1695792/Halo_4_Mod_Tools__MCC/) — ferramentas oficiais de criação de conteúdo.
- [Atualização de desenvolvimento do MCC](https://www.halowaypoint.com/en-us/news/mcc-september-development-update-september-2021) — explicação dos modelos de rede em outros modos de Halo.
- [Termos de licença de MCC e modding](https://wpassets.halowaypoint.com/wp-content/2021/11/MCCandMODDING_EULA_ENG.pdf) — referência para avaliar integração e distribuição.

---

<p align="center">
  Criado por <strong>Sophthe141</strong> · Projeto independente de fãs
  <br>
  Project Ancilla não é afiliado à Microsoft ou ao Halo Studios.
</p>
