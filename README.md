<!--
  Ryan Lucas Cardoso · github.com/RyanLucasC
  Paleta (dark): fundo #0d1117 · superfície #161b22 · borda #30363d
                 texto #e6edf3 / #c9d1d9 / #8b949e · acento #ab7df8 (uso pontual)
-->

<p align="right">
<a href="README.md"><img src="assets/buttons/lang-pt-active.svg" height="34" alt="PT · Português (atual)"/></a>
<a href="README.en.md"><img src="assets/buttons/lang-en.svg" height="34" alt="EN · English"/></a>
</p>

<div align="center">

<img src="assets/hero-v10.gif" width="100%" alt="Ryan Lucas Cardoso — Engenharia de Software, Dados e Inteligência Artificial"/>

<p>
<a href="https://ryanlucascardoso.pages.dev"><img src="assets/buttons/portfolio-pt.svg" height="34" alt="Portfólio"/></a>
<a href="https://www.linkedin.com/in/ryanlucascardoso/"><img src="assets/buttons/linkedin.svg" height="34" alt="LinkedIn"/></a>
<a href="https://www.instagram.com/ryanlucas.dev/"><img src="assets/buttons/instagram.svg" height="34" alt="Instagram"/></a>
<a href="mailto:ryan.lucascardoso3@gmail.com"><img src="assets/buttons/email-pt.svg" height="34" alt="E-mail: ryan.lucascardoso3@gmail.com"/></a>
<a href="https://ryanlucascardoso.pages.dev/curriculo-ryan-lucas-cardoso.pdf"><img src="assets/buttons/resume-pt.svg" height="34" alt="Currículo em PDF"/></a>
</p>

</div>

Estudante de Engenharia de Software na UEM, com foco em **Engenharia de Dados**, cloud e IA.

## Agora

- **RR Transportes e Terraplanagem** · atuo em operações; desenvolvi o ERP de gestão de frota que a empresa usa hoje
- **Main - Soluções em Software** · estágio na Área Comercial e como Assistente de Projetos
- **Cloud Native Maringá (CNCF)** · co-organizador da comunidade local, que vai levar eventos de cloud à UEM a partir de 2027
- **AWS Certified Cloud Practitioner** · em preparação

## Projetos

**ERP Logístico** · em produção na RR Transportes e Terraplanagem
<br/>A transportadora controlava viagens, custos e fretes da frota em planilhas, papel e WhatsApp. Desenvolvi e coloquei em produção o sistema que substituiu tudo isso: o gestor acompanha a operação num painel e os motoristas lançam os dados pelo celular, mesmo sem sinal.
<br/>**Processo:** entreguei uma parte de cada vez e corrigi o que só apareceu no uso real. A média de diesel saía pela metade porque o KM cobria só a ida; a conta passou a usar o hodômetro do caminhão. E, se o app reinicia na hora da foto, o motorista não perde mais o que digitou.
<br/>**Resultado:** o fechamento do financeiro caiu de 8 para 3 horas, ou seja, 62,5% menos tempo.
<br/><sub>Python · FastAPI · SQLite · JavaScript · Tailwind CSS · testes com pytest no GitHub Actions e testes de tela com Playwright · Linux com nginx</sub>

<p><a href="https://ryanlucascardoso.pages.dev/erp/"><img src="assets/buttons/screens-pt.svg" height="34" alt="Ver o estudo de caso"/></a></p>

**OrqSpace** · projeto pessoal, em produção
<br/>Tarefas, agenda, hábitos e gastos costumam ficar em apps separados, e anotar cada compra à mão cansa. O OrqSpace junta tudo num painel: no Android, lê o aviso do banco e lança a compra sozinho, e o assistente avisa antes de uma conta vencer.
<br/>**Processo:** comecei definindo por escrito a arquitetura, a API e as regras de segurança, e entreguei em etapas. Para manter o servidor a custo zero, as sincronizações entram numa fila que respeita os limites do plano gratuito. Sem internet, as edições esperam no aparelho e, se houver conflito, a pessoa escolhe a versão.
<br/>**Resultado:** em produção no navegador, no Android e no Windows, com as compras do cartão lançadas sem digitar.
<br/><sub>JavaScript · Cloudflare Workers · PWA · Capacitor · testes de unidade e de ponta a ponta no GitHub Actions</sub>

<p><a href="https://orqspace.ryanlucas-cardoso.workers.dev"><img src="assets/buttons/orqspace-pt.svg" height="34" alt="Abrir o OrqSpace"/></a></p>

**FanSentry** · projeto pessoal, de código aberto
<br/>O programa oficial da Dell para notebooks gamer, o Alienware Command Center, é pesado para quem só quer acompanhar temperatura e ventoinhas. O FanSentry é uma alternativa leve para Windows, que também troca o modo das ventoinhas no Dell G15 5515, controla a luz do teclado e avisa quando a ventoinha do processador não responde.
<br/>**Processo:** comecei analisando o programa da Dell e definindo regras de segurança, porque um erro no controle das ventoinhas pode superaquecer o notebook. Criei um notebook simulado para testar falhas sem risco e depois validei no aparelho real. Desenvolvi em Rust.
<br/>**Resultado:** 6 MB de memória em segundo plano, contra pelo menos 340 MB do programa da Dell no mesmo notebook, e 17 MB em disco, contra 1,1 GB.
<br/><sub>Rust · Slint · Windows API · testes no GitHub Actions</sub>

<p><a href="https://github.com/RyanLucasC/FanSentry"><img src="assets/buttons/code-pt.svg" height="34" alt="Ver o código"/></a></p>

**Travessia** · projeto pessoal, para o meu próprio estudo
<br/>Meus planos de estudo estavam espalhados em documentos, notas e conversas, e faltava responder rápido a uma pergunta: qual é o próximo passo? O Travessia junta tudo em uma sequência, com simulados e perguntas de revisão, no computador e no celular, mesmo sem internet.
<br/>**Processo:** comecei comparando planners, roadmaps e apps de revisão, e decidi organizar tudo em uma sequência clara, com o próximo passo sempre à vista. Mudar um plano em dois aparelhos podia desfazer o que já estava concluído; agora vale a mudança mais nova de cada item. Uma IA conectada ajusta os planos pelo chat, e tudo o que ela faz pode ser desfeito.
<br/>**Resultado:** em produção, com 76 simulados, 2.605 questões e 1.675 perguntas de revisão. As questões foram escritas com IA, trazem o link de uma fonte e passam por um validador.
<br/><sub>JavaScript · PWA · Cloudflare · MCP · testes de unidade e de tela</sub>

<p><a href="https://ryanlucascardoso.pages.dev/#projeto-travessia"><img src="assets/buttons/travessia-pt.svg" height="34" alt="Ver as telas do Travessia"/></a></p>

**Este portfólio** · resume as code
<br/>Site, currículo e versão em inglês costumam ser atualizados à mão, em lugares separados, e logo passam a se contradizer. Aqui, o conteúdo fica num arquivo de dados por idioma, e dele saem o site e o PDF. A Vega, assistente com IA, responde com base no mesmo currículo.
<br/>**Processo:** comecei pelos dados e pelas regras que bloqueiam a publicação se algo faltar em um idioma ou parecer sensível. Quando a Vega entrou, corrigi uma falha na publicação e respostas que vinham em branco; hoje um segundo modelo fica de reserva.
<br/>**Resultado:** site e PDF publicados juntos a cada mudança, com nota 100 no Lighthouse em desempenho, acessibilidade, boas práticas e SEO.
<br/><sub>Astro · Tailwind CSS · Cloudflare · Workers AI</sub>

<p><a href="https://ryanlucascardoso.pages.dev"><img src="assets/buttons/site-pt.svg" height="34" alt="Ver o site"/></a> <a href="https://github.com/RyanLucasC/ryanlucas-portfolio"><img src="assets/buttons/code-pt.svg" height="34" alt="Ver o código"/></a></p>

## Tecnologias

<p>
<img src="assets/stack/python.svg" height="40" alt="Python"/>
<img src="assets/stack/javascript.svg" height="40" alt="JavaScript"/>
<img src="assets/stack/sql.svg" height="40" alt="SQL"/>
<img src="assets/stack/fastapi.svg" height="40" alt="FastAPI"/>
<img src="assets/stack/sqlite.svg" height="40" alt="SQLite"/>
<img src="assets/stack/html.svg" height="40" alt="HTML"/>
<img src="assets/stack/css.svg" height="40" alt="CSS"/>
<img src="assets/stack/tailwind-css.svg" height="40" alt="Tailwind CSS"/>
<img src="assets/stack/astro.svg" height="40" alt="Astro"/>
<img src="assets/stack/pwa.svg" height="40" alt="PWA"/>
<img src="assets/stack/linux.svg" height="40" alt="Linux"/>
<img src="assets/stack/nginx.svg" height="40" alt="nginx"/>
<img src="assets/stack/cloudflare.svg" height="40" alt="Cloudflare"/>
<img src="assets/stack/git.svg" height="40" alt="Git"/>
<img src="assets/stack/pytest.svg" height="40" alt="pytest"/>
<img src="assets/stack/playwright.svg" height="40" alt="Playwright"/>
<img src="assets/stack/github-actions.svg" height="40" alt="GitHub Actions"/>
</p>

**IA** · nos produtos e nas ferramentas de desenvolvimento

<p>
<img src="assets/stack/workers-ai.svg" height="40" alt="Workers AI"/>
<img src="assets/stack/apis-de-llm.svg" height="40" alt="APIs de LLM"/>
<img src="assets/stack/claude-code.svg" height="40" alt="Claude Code"/>
<img src="assets/stack/antigravity.svg" height="40" alt="Antigravity"/>
</p>

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">
<sub>Aberto a oportunidades de estágio em dados, cloud ou desenvolvimento &nbsp;·&nbsp; Maringá, PR</sub>
</div>
