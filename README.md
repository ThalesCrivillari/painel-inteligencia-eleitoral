# Painel de Inteligência Eleitoral

> Aplicação web interativa para análise geoespacial de dados eleitorais, gestão de campanha e inteligência territorial, construída em **R + Shiny**.

**Acesse a demonstração ao vivo:** [thalescrivillari.shinyapps.io/painel-eleitoral-demo](https://thalescrivillari.shinyapps.io/painel-eleitoral-demo)

> **Versão de demonstração.** Todos os dados (votos, nomes, emendas, contatos) são **fictícios e gerados aleatoriamente** para fins de portfólio. A geografia dos municípios de São Paulo é real; os números associados a ela não representam pessoas ou resultados reais.

![Mapa e Gestão](docs/print-mapa.png)

---

## Sobre o projeto

Este painel foi desenvolvido como ferramenta de **inteligência eleitoral** para uma campanha a Deputado Estadual em São Paulo. Ele transforma dados brutos de votação, gestão política e recursos públicos em um mapa navegável e acionável, ajudando a responder perguntas estratégicas como:

- Onde o candidato converte bem votos e onde há espaço para crescer?
- Quais municípios têm base aliada (coordenadores, prefeitos, vereadores) e quais estão descobertos?
- Como as emendas parlamentares se distribuem pelo território?
- Que perfis de município existem e como agrupá-los para orientar a estratégia?

---

## Principais recursos

### Mapa interativo e Gestão
Mapa coroplético dos **645 municípios de São Paulo**, com métricas alternáveis:
- Percentual de votos sobre válidos
- Votos absolutos
- Status de coordenação política
- Região do estado

Inclui ranking dinâmico, filtros estratégicos (região, status, dobrada, prefeito aliado), atalhos de destaque no mapa e uma tabela operacional com os contatos de cada município. Cada município é clicável e abre uma caixa com o detalhamento completo.

![Popup interativo do mapa](docs/print-popup.png)

### Emendas parlamentares
Duas abas de emendas (do candidato estadual e do federal aliado) com **mapas de calor** por município, gráfico de rosca por status (pago, em processamento, aguardando), barras de quantidade e tabela detalhada e filtrável.

![Mapa de calor de emendas](docs/print-emendas.png)

### Capital em detalhe
Mapa dos **96 distritos oficiais** da cidade de São Paulo, com votação agregada por distrito, ranking de aproveitamento por bairro e zoom interativo ao clicar. Cruzamento de quase 900 bairros nos distritos oficiais.

![Capital SP, distritos](docs/print-capital.png)

### Personas de município (análise de cluster)
Agrupamento estatístico (**k-means**) dos municípios por perfil, combinando desempenho eleitoral e indicadores socioeconômicos (IDH, escolaridade). Cada município é colorido no mapa pelo seu grupo, e cada persona vem com uma leitura estratégica própria, identificando onde investir.

![Personas de município](docs/print-personas.png)

### Resumos automáticos por IA
Cada município conta com um resumo estratégico de 1-2 frases, gerado automaticamente por um modelo de linguagem (LLM) a partir dos dados do próprio painel (votos, aproveitamento, emendas, IDH, escolaridade e persona). Os textos são pré-processados uma única vez por um script à parte e exibidos no popup do mapa, sem custo de execução para a aplicação publicada.

### Diretórios
Estrutura partidária por município, com presidentes de diretório e contatos.

---

## Tecnologias

| Camada | Ferramentas |
|--------|-------------|
| **Linguagem** | R |
| **Framework web** | Shiny, bslib (layout responsivo) |
| **Mapas** | Leaflet, sf (geoprocessamento) |
| **Manipulação de dados** | dplyr, tidyr |
| **Tabelas** | DT (DataTables) |
| **Análise** | k-means (clusterização de perfil) |
| **IA generativa** | Geração de resumos textuais via API de LLM |
| **Deploy** | shinyapps.io |

---

## Destaques técnicos

- **Geoprocessamento real:** leitura e simplificação de malhas geográficas, agregação de bairros em distritos oficiais por casamento de nomes entre camadas.
- **Atualização automática de dados:** o painel lê dados de gestão a partir de uma fonte externa em cascata (planilha na nuvem, arquivo local, dados embutidos), sem necessidade de reprocessamento.
- **Visualizações leves:** gráficos de rosca e barras desenhados em SVG puro, garantindo performance e portabilidade sem dependências pesadas.
- **Design responsivo:** layout que se adapta de desktop a celular, com sidebar recolhível, mapas e tabelas redimensionáveis.
- **Reatividade completa:** filtros, seleção de linha em tabela e troca de métrica atualizam mapa, ranking e indicadores em tempo real.
- **Análise de dados integrada:** clusterização de municípios por perfil diretamente no fluxo do painel.
- **Integração com LLM:** geração automática de resumos textuais por município via API, em processamento *batch* (uma vez), mantendo a aplicação publicada rápida e sem chaves expostas.

---

## Como acessar

A forma mais simples é acessar a **demonstração ao vivo** no link no topo deste documento, não é necessário instalar nada.

---

## Autoria

Desenvolvido por **Thales Crivillari** como projeto de consultoria em inteligência eleitoral.

Este repositório contém apenas a versão de demonstração, com dados fictícios. A versão de produção, com dados reais de campanha, é privada.

---

<p align="center">
  <i>Projeto de portfólio · R + Shiny · Dados fictícios para demonstração</i>
</p>
