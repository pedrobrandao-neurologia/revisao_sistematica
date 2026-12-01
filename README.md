# Triador

Triagem e deduplicação de registros para revisão sistemática, direto no navegador, para dois ou mais revisores que trabalham de forma independente.

É uma página única (`index.html`), sem servidor e sem bibliotecas externas. Os registros e as decisões ficam no navegador de quem usa; nada é enviado para a internet.

## O que faz

- **Importa** a tabela da triagem em CSV, exportações do Scopus (CSV ou RIS), do Web of Science (RIS ou texto com campos) e do PubMed (nbib).
- **Deduplica** em três níveis:
  - A: DOI ou PMID iguais;
  - B: título idêntico, mesmo ano e mesmo primeiro autor;
  - C: título idêntico com ano ou autor diferente, ou título parecido. Só é resolvido à mão.
- **Triagem** de título e resumo: incluir, dúvida ou excluir com motivo, por botão ou por teclado, com busca, filtros, termos realçados, rótulos e nota.
- **Modo cego**, ligado por padrão: esconde a decisão da IA e a de outros revisores.
- **Comparação** entre dois revisores: tabela de concordância, kappa de Cohen em três categorias e em duas (incluir ou dúvida contra excluir), lista de conflitos e decisão final.
- **Exporta** o rastreio em CSV, com todos os revisores e a decisão final no mesmo arquivo; uma base cega, sem decisões; e o projeto em JSON.
- **Resumo** com os números para o fluxograma PRISMA: registros por fonte, duplicatas removidas, decisões e motivos de exclusão.

## Publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione o ramo `main` e a pasta `/ (root)` e salve.
4. O endereço padrão de um site de projeto é `https://pedrobrandao-neurologia.github.io/revisao_sistematica/`.

O arquivo `.nojekyll` faz o GitHub Pages servir os arquivos como estão.

## Usar como aplicativo (PWA)

Depois da primeira visita ao endereço do Pages, o aplicativo funciona sem internet. Para instalar:

- Chrome ou Edge no computador: botão de instalar na barra de endereço.
- Android: menu do navegador, opção de instalar ou adicionar à tela inicial.
- iPhone ou iPad (Safari): Compartilhar, depois Adicionar à Tela de Início.

Também funciona sem instalar e sem Pages: baixe o `index.html` e abra no navegador.

## Fluxo para dois revisores

1. Uma pessoa importa todas as fontes, resolve as duplicatas e exporta a **base cega** (aba Projeto e ajuda).
2. Cada revisor abre o Triador, escreve o próprio nome em **Revisor**, importa a base cega e faz a triagem.
3. Cada revisor clica em **Exportar meu rastreio (CSV)**.
4. Um dos revisores importa o CSV do outro, desliga o modo cego e abre a aba **Comparação**.
5. Os conflitos são resolvidos registro a registro, com a **decisão final**. A exportação seguinte traz os dois revisores e a decisão final no mesmo arquivo.

## Teclado na triagem

| Tecla | Ação |
|---|---|
| `I` | Incluir |
| `D` | Dúvida |
| `E` | Excluir (depois escolha o motivo) |
| `1` a `9` | Excluir com o motivo daquela posição na lista |
| `U` | Limpar a decisão |
| `J` ou seta para baixo | Próximo registro |
| `K` ou seta para cima | Registro anterior |

Os motivos de exclusão e os termos realçados são editados na aba Projeto e ajuda.

## Arquivos aceitos

| Arquivo | Como é reconhecido |
|---|---|
| CSV da triagem | Separador ponto e vírgula, vírgula ou tabulação; precisa de uma coluna `Título` ou `Title`. Colunas `PMID`, `DOI`, `Ano`, `Periódico`, `1º autor`, `Resumo (PubMed)` e as colunas de decisão são lidas quando existem. |
| CSV do Scopus | Colunas `Authors`, `Title`, `Year`, `Source title`, `DOI`, `Abstract`, `PubMed ID`. |
| RIS | Campos `TI`, `AU`, `PY`, `JO`, `AB`, `DO`. |
| Texto com campos do Web of Science | Campos `TI`, `AU`, `PY`, `SO`, `AB`, `DI`, `PM`. |
| nbib do PubMed | Campos `PMID`, `TI`, `AU`, `DP`, `JT`, `AB`, `LID` ou `AID` com `[doi]`. |
| JSON do projeto | Arquivo gerado por **Salvar projeto**. |

No CSV exportado, cada revisor ocupa seis colunas: `Decisão (nome)`, `Código (nome)`, `Motivo (nome)`, `Rótulos (nome)`, `Nota (nome)` e `Data (nome)`. Ao importar um CSV com essas colunas, as decisões entram no projeto; as do revisor atual só preenchem registros ainda sem decisão.

## Onde ficam os dados

- No armazenamento do navegador (IndexedDB), separado por navegador e por endereço. Abrir o arquivo local e abrir o endereço do Pages são dois lugares diferentes.
- O navegador pode apagar esse armazenamento. Use **Salvar projeto (.json)** ao fim de cada sessão e para continuar em outro computador.
- Este repositório não guarda dados da revisão. O `.gitignore` ignora arquivos `.csv` e arquivos de projeto, para que não sejam enviados por engano.

## Estrutura

| Arquivo | Função |
|---|---|
| `index.html` | O aplicativo inteiro: página, estilos e código |
| `manifest.webmanifest` | Nome, cores e ícones do PWA |
| `sw.js` | Service worker: rede primeiro; sem rede, usa a cópia guardada |
| `icons/` | Ícones em SVG e PNG |
| `.nojekyll` | Desliga o processamento Jekyll do GitHub Pages |

Para forçar a troca da cópia guardada depois de uma mudança grande, altere o nome do cache em `sw.js` (`triador-v1`).

## O que foi testado

Testes automáticos no Chrome sem interface, em 01/12/2026:

- fluxo completo com arquivos pequenos escritos para o teste: importação, decisões por teclado, exportação, base cega, segundo revisor, comparação com kappa conferido à mão em um caso, deduplicação nos três níveis, projeto em JSON e recarga da página;
- o CSV real da triagem do PubMed (2.967 registros, 5,6 MB): importado em menos de 1 segundo, com as contagens por decisão iguais às do arquivo;
- o PWA servido em `/revisao_sistematica/`: service worker ativo, manifesto e ícones carregados, recarga sem internet com registros e decisões preservados.

Não testado: exportações reais do Scopus e do Web of Science; Safari, Firefox e Edge; instalação em celular; o site já publicado no GitHub Pages.
