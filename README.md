# texto-natural-ptbr

Skill para editar, reescrever ou auditar textos em português brasileiro sem
apagar a voz do autor.

A edição começa pela entrega e respeita o pedido de tom, extensão e formato.
Os exemplos mostram como reduzir excessos sem inventar fatos, apagar ressalvas
ou transformar informação limitada em certeza.

Versão atual da skill: **1.10.0** (campo `version` em [`SKILL.md`](SKILL.md)).

## Estrutura do repositório

| Caminho | Função |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Instruções do agente (fluxo, modos, critérios) |
| [`references/padroes-ptbr.md`](references/padroes-ptbr.md) | Padrões de escrita artificial em pt-BR (leitura obrigatória antes de editar) |
| [`references/avaliacao.md`](references/avaliacao.md) | Checklist e regressões por modo |
| [`references/exemplos.md`](references/exemplos.md) | Entradas e saídas de calibração |
| [`references/livros/`](references/livros/) | Fichas do Domínio Público (consulta opcional; ver [`README`](references/livros/README.md)) |
| [`references/fontes-modernas/`](references/fontes-modernas/) | Imprensa, acessibilidade, dados, guias e livros recentes (consulta opcional; ver [`README`](references/fontes-modernas/README.md)) |
| [`SOURCES.md`](SOURCES.md) | Atribuição e URLs das fontes |
| [`CHANGELOG.md`](CHANGELOG.md) | Histórico de versões da skill |

## O que faz

- Remove linguagem genérica, inflada, promocional ou mecânica.
- Preserva fatos, intenção, público, registro, regionalismos e humor.
- Detecta padrões sem alegar que um texto foi escrito por IA.
- Calibra a edição a partir de uma amostra da voz do autor.
- Preserva frontmatter, código, dados, links e sintaxe estrutural em arquivos.

## Como usar

Peça a ação e cole o texto, ou indique o arquivo:

```text
Edite este email para ficar mais direto, mantendo o tom informal:
[texto]
```

```text
Detecte os padrões de escrita artificial neste artigo, sem reescrevê-lo:
[texto]
```

```text
Edite `docs/guia.md`, preserve o Markdown e não altere código nem links.
```

O modo padrão é `editar`. Os modos disponíveis são:

| Modo | Entrega |
| --- | --- |
| `editar` | Texto final com a menor intervenção possível; `O que mudou` quando houver alterações e o formato permitir |
| `reescrever` | Estrutura e frases refeitas conforme o pedido; mesmos limites de fidelidade |
| `detectar` | Padrão, trecho exato e correção sugerida |
| `calibrar voz` | Edição guiada por uma amostra do autor |
| `arquivo` | Edição gravada quando pedida; auditoria apenas lê e relata |
| `embutido` | Segue o contrato da tarefa principal; na edição, apenas o texto final |

## Critérios de edição

As referências em [`references/`](references/) fazem parte do trabalho:

- [`padroes-ptbr.md`](references/padroes-ptbr.md) lista 41 padrões com
  exemplos de antes e depois, as ressalvas para não marcar falso positivo e
  os sinais de voz que devem sobreviver. Leitura obrigatória antes de editar.
- [`avaliacao.md`](references/avaliacao.md) valida fidelidade, voz, clareza,
  escopo e entrega conforme o modo. Inclui 32 casos de regressão para revisar
  a skill. Confira os critérios aplicáveis antes de entregar.
- [`exemplos.md`](references/exemplos.md) traz entradas e saídas completas
  nos modos editar, reescrever e detectar. Consulta opcional.
- [`livros/`](references/livros/) reúne oito obras de autores brasileiros com regras
  adaptadas à prosa atual. Consulta opcional após `padroes-ptbr.md`.
- [`fontes-modernas/`](references/fontes-modernas/README.md) reúne 19 fichas. Consulte
  pelo tipo de dúvida: como encurtar uma manchete sem ampliar a amostra, por
  exemplo, ou como distinguir a espera na fila do prazo total de um serviço.

A regra principal é simples: especificidade deve vir do original ou do
contexto fornecido pelo usuário. Se faltar um detalhe, preserve uma versão
simples ou sinalize a lacuna; nunca invente fatos. Amostras de voz orientam
estilo, sem transferir experiências ou informações para o texto editado.

Sem pedido explícito, a skill preserva citações de terceiros, código, dados,
links, termos técnicos, voz e quantidade de informação. Pedidos como “mais
formal”, “resuma” e “só o texto” prevalecem sobre esses padrões de edição.
Revisão de estilo não confirma a veracidade do texto nem determina autoria.

Em respostas numa conversa, a skill retira recapitulações apenas quando o
contexto compartilhado está disponível. Fatos novos, razões decisivas e
explicações pedidas permanecem. Também distingue moral redundante após um
exemplo, título de efeito e narração da montagem do documento de informações
que ajudam o leitor a interpretar ou agir. Quando a fonte só emoldura um fato
já dito (“o perfil o identifica como”), declara o fato e mantém a atribuição,
sem completar cargo ou dado que a frase não trouxe. Comentário e roteiro
deixados para o autor saem, sem serem executados.

## Instalação

Clone o repositório dentro do diretório de skills do seu agente. O nome da
pasta precisa ser `texto-natural-ptbr`, igual ao campo `name` do
[`SKILL.md`](SKILL.md).

```bash
# Codex e outros agentes que leem .agents/skills
git clone https://github.com/forge-z/texto-natural-ptbr.git \
  .agents/skills/texto-natural-ptbr

# Claude Code
git clone https://github.com/forge-z/texto-natural-ptbr.git \
  ~/.claude/skills/texto-natural-ptbr

# Cursor
git clone https://github.com/forge-z/texto-natural-ptbr.git \
  .cursor/skills/texto-natural-ptbr
```

Para atualizar, rode `git pull` dentro da pasta. Não há dependências de
runtime.

## Licença e fontes

Distribuída sob MIT. As fontes e atribuições estão em
[`SOURCES.md`](SOURCES.md).

### Livros do Domínio Público

Oito fichas em [`references/livros/`](references/livros/), com citações conferidas nos PDFs do Wayback (ou espelhos indicados em cada ficha) e exemplos Antes/Depois em pt-BR atual. Apenas autores brasileiros sobre escrita em português brasileiro:

- [Ao correr da pena](references/livros/alencar-ao-correr-da-pena.md) (José de Alencar)
- [Como e por que sou romancista](references/livros/alencar-como-e-por-que-sou-romancista.md) (José de Alencar)
- [Camões](references/livros/nabuco-camoes.md) (Joaquim Nabuco)
- [Críticas teatrais](references/livros/machado-criticas-teatrais.md) (Machado de Assis)
- [Páginas críticas e comemorativas](references/livros/machado-paginas-criticas-e-comemorativas.md) (Machado de Assis)
- [O cônego ou Metafísica do estilo](references/livros/machado-o-conego-ou-metafisica-do-estilo.md) (Machado de Assis)
- [Ironia e piedade](references/livros/bilac-ironia-e-piedade.md) (Olavo Bilac)
- [História da literatura brasileira: Fatores](references/livros/romero-historia-da-literatura-brasileira-fatores.md) (Sílvio Romero)

### Fontes modernas

O [índice por dúvida](references/fontes-modernas/README.md) reúne 19 fichas. As oito novas se baseiam em textos integrais de acesso público consultados em 27/12/2026. [SOURCES.md](SOURCES.md) distingue as licenças abertas dos casos com restrições ou sem permissão específica identificada.

- [Títulos e navegação](references/fontes-modernas/scielo-titulos-e-navegacao.md) (Grupo SciELO Acessibilidade, 2024)
- [Texto alternativo](references/fontes-modernas/ifrs-texto-alternativo.md) (Anderson Dall Agnol, 2022)
- [Títulos de pesquisas](references/fontes-modernas/zilioli-titulos-de-pesquisa.md) (Estevão Zilioli, 2021)
- [Associação e causa](references/fontes-modernas/escola-de-dados-correlacao.md) (Adriano Belisario e Anicely Santos, 2021)
- [Revisão de projeções](references/fontes-modernas/ipea-revisao-de-projecoes.md) (Estêvão Kopschitz Xavier Bastos e Caio Rodrigues Gomes Leite, 2026)
- [Etapas e prazos](references/fontes-modernas/govbr-etapas-e-prazos.md) (Portal Gov.br, 2019, atualização de 2024)
- [Notas de correção](references/fontes-modernas/nucleo-notas-de-correcao.md) (Equipe Núcleo, 2024)
- [Revisão e voz](references/fontes-modernas/ghedin-revisao-e-voz.md) (Rodrigo Ghedin, 2026)

As onze anteriores foram consultadas em 15/11/2026. As três fichas de livros usam só as apresentações da editora ou do autor:

- [UX writing e linguagem simples](references/fontes-modernas/destro-ux-writing-linguagem-simples.md) (Paloma Destro, 2023)
- [Linguagem simples](references/fontes-modernas/carvalho-tipo-aquilo-linguagem-simples.md) (Cadu Carvalho, 2024)
- [Escrita e fala](references/fontes-modernas/goncalves-escrever-como-fala.md) (Thalita Gonçalves, 2022)
- [Boas práticas PBH](references/fontes-modernas/pbh-boas-praticas-linguagem-simples.md) (Prefeitura de BH, 2021–2025)
- [Guia Comunicação Cidadã](references/fontes-modernas/labges-guia-comunicacao-cidada.md) (LAB.ges / ES, 2023)
- [Escrever é humano](references/fontes-modernas/rodrigues-escrever-e-humano.md) (Sérgio Rodrigues, 2025 — ficha da editora)
- [Escrever ficção](references/fontes-modernas/assis-brasil-escrever-ficcao.md) (Luiz Antonio de Assis Brasil, 2019 — ficha da editora)
- [UX Writing](references/fontes-modernas/rodrigues-ux-writing.md) (Bruno Rodrigues, 2019 — página do autor)
- [Escrever bem](references/fontes-modernas/castro-escrever-bem.md) (Ruy Castro, *Folha*, 2023)
- [Meia palavra](references/fontes-modernas/roedel-meia-palavra.md) (Patricia Roedel, *piauí*, 2025)
- [Clichês da língua](references/fontes-modernas/rodrigues-cliches-da-lingua.md) (Sérgio Rodrigues, *Folha*, 2023)

Tabelas e URLs em [`SOURCES.md`](SOURCES.md).
