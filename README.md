# Rio Pardo Events

Protótipo de agenda de eventos de São José do Rio Pardo (SP), com filtros por dia e categoria, destaque para eventos patrocinados, espaço publicitário e formulário para divulgação de eventos.

## Contexto e Problema

Eventos de uma cidade pequena (festas, shows, gastronomia e cultura) costumam ser divulgados em grupos de mensagens e perfis dispersos, sem um lugar único para consultar o que acontece. Ao mesmo tempo, organizadores e comércios locais precisam de uma forma de divulgar e de anunciar.

Este repositório é um protótipo front-end que valida a experiência: consultar a agenda, filtrar e enviar um evento para verificação.

## Solução Proposta

Uma página única, pensada para celular, com a agenda carregada de uma lista de eventos de exemplo dentro do próprio código.

```text
Visitante
  -> Destaque da semana (primeiro evento patrocinado)
  -> Filtros por dia (Todos, Hoje, Sexta, Sábado, Domingo) e por categoria
  -> Cartões de evento (com selo de destaque nos patrocinados)
     e um espaço publicitário a cada 4 itens
  -> Detalhe do evento (modal)
  -> Divulgar evento: formulário -> aviso de verificação manual
```

## Problemas Resolvidos e Desafios Técnicos

| Problema ou Desafio | Solução Adotada | Resultado / Benefício |
|---|---|---|
| Encontrar eventos de um dia ou tipo específico | Filtros combinados por dia e categoria sobre a lista de eventos, com mensagem quando nada é encontrado | Consulta rápida da agenda |
| Monetização sem poluir a lista | Eventos patrocinados com borda e selo, destaque da semana e um bloco de publicidade a cada quatro cartões | Espaço para anunciantes locais dentro do fluxo de leitura |
| Envio repetido de formulários | Intervalo mínimo de 5 minutos entre envios, controlado por `localStorage`, com contagem regressiva | Reduz envios em sequência feitos do mesmo navegador |

## Funcionalidades

- Destaque da semana, filtros por dia e categoria, lista de eventos e detalhe em modal.
- Formulário de cadastro de evento com nome, responsável, WhatsApp, data, horário, local, categoria e pacote de visibilidade.
- Espaço publicitário e navegação inferior para celular.

## Arquitetura e Tecnologias

| Camada | Tecnologia | Papel na Solução |
|---|---|---|
| Marcação e lógica | HTML e JavaScript em um único `index.html` | Renderização da agenda, filtros e modais |
| Estilo | Tailwind CSS (CDN) e CSS próprio | Tema escuro e layout responsivo |
| Fontes | Manrope e JetBrains Mono (Google Fonts) | Identidade visual |

## Decisões Técnicas e Trade-offs

- **Dados de exemplo dentro do código.** Permite demonstrar a interface sem backend, mas a agenda não é atualizável por usuários.
- **Verificação manual dos eventos.** O fluxo prevê que a equipe confirme cada evento antes de publicar, para reduzir conteúdo indevido.

## Instalação e Execução

```bash
git clone https://github.com/Rafael-Boaro/hub-eventos.git
cd hub-eventos
python3 -m http.server 8000
```

Abra `http://localhost:8000`. No Windows, use `py -m http.server 8000` no PowerShell. Também é possível abrir o `index.html` diretamente no navegador.

## Configuração

O projeto não usa variáveis de ambiente.

## Resultados e Limitações Conhecidas

- **Resultados verificados:** a interface, os filtros, os eventos patrocinados e o intervalo entre envios descritos acima estão no código.
- **Limitações conhecidas:**
  - É um protótipo sem backend: o formulário **não envia os dados a lugar algum**. Ao enviar, o site apenas limpa o formulário, grava o horário em `localStorage` e exibe a mensagem de verificação pendente.
  - Os eventos e as datas são exemplos fixos no código.
  - O intervalo entre envios vale só no navegador e pode ser contornado limpando os dados do site.
  - Os links "Fale no Comercial" e "Contratar Destaque Pago" apontam para `#`, e as abas Início, Agenda, Destaques e Contato da navegação inferior não têm ação associada (só "Divulgar" abre o formulário).
  - Os links de Política de Privacidade, Termos de Uso e Suporte do rodapé também apontam para `#`.
  - Não há testes automatizados.
