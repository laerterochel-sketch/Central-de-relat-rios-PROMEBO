# Central de Relatórios PROMEBO

Painel em um único arquivo HTML para consultar os relatórios de avaliação genética do **PROMEBO** (Programa de Melhoramento de Bovinos de Carne). Você importa a planilha do relatório (.xlsx) e passa a selecionar, comparar, consultar fichas e imprimir os animais. Não precisa instalar nada nem ter servidor.

## Como usar

1. Abra o `index.html` no **Google Chrome** ou no **Microsoft Edge**, seja com dois cliques no arquivo ou pelo endereço do GitHub Pages.
2. Na tela inicial, clique em **Escolher planilha (.xlsx)** ou arraste o arquivo para o quadro. Com um relatório já aberto, use **⭱ Importar relatório**, na barra de cima.
3. A Central reconhece o tipo de relatório, a raça e o criador e abre a tela certa. Um relatório de animais e um de Ventres podem ficar abertos juntos; alterne pelos botões da barra de cima.
4. Na primeira vez, o guia **Como usar** abre sozinho e mostra uma parte por vez (◀ Anterior / Próximo ▶). Pode ser fechado a qualquer momento e reaberto pelo botão **❓ Como usar**, na barra de cima.

> A planilha deve ser usada como foi exportada pelo PROMEBO, sem mudar as colunas.

## Relatórios aceitos

| Tela | Tipos de relatório |
|---|---|
| **Desmama · Sobreano · Completo** | Desmama, Sobreano, Sobreano com Ultrassom, Completo |
| **Ventres** | Ventres Ativos Completo, Ventres Geral Completo |

Testado com Aberdeen Angus, Braford, Hereford, Devon e Charolês. A pelagem (preta/vermelha) só aparece em **Angus** e **Brangus**; nas demais raças os filtros de pelagem ficam ocultos.

## Funcionalidades

**Relatórios de animais (Desmama, Sobreano, Completo)**
- **Seleção por Percentual:** separa os melhores animais em uma característica ou índice (top 10%, 20%, 30%…), com filtros de sexo, geração e pelagem. A seleção pode ser exportada em **PDF ou Excel**, escolhendo as colunas (dados do animal, índices, características, acurácia).
- **Ficha e Comparação:**
  - lista com busca e filtros (sexo, pelagem, selo, geração, grupo);
  - marcação ★ dos animais que entraram na seleção por percentual;
  - comparação lado a lado de até 6 animais, com DEP, acurácia e percentil.
- **Ficha individual:** dados do animal, genealogia e avaliação por fase.
- **Selos:** imagens dos selos que o animal possui no relatório (Qualidade de Carne, Performance, Adaptação, Beef on Dairy Holandês e Jersey).
- **Médias por Touro Pai, Visão Geral e Tabela Completa:** tabela com grupos de animais e exportação para Excel e PDF.

**Relatórios de Ventres**
- Indicadores do plantel e seções: Ficha e Comparação, Tabela Completa, Estrutura do Plantel (nascimentos por ano, pelagem e touros pai mais utilizados), Índices Genéticos e Destaques.
- Ficha da fêmea com dados gerais e histórico reprodutivo.

**Leitura do percentil:** quanto menor, melhor. As cores seguem a escala

| 1–10% | 11–30% | 31–50% | 51–75% | 76–100% |
|---|---|---|---|---|
| verde | azul | amarelo | laranja | vermelho |

## Privacidade

- **Tudo roda no navegador:** a planilha é lida localmente e nenhum dado é enviado para a internet.
- **Sem dados de clientes:** o arquivo não traz planilhas nem dados de clientes. As imagens do guia usam dados fictícios.
- **Grupos de animais:** ficam salvos no próprio navegador (`localStorage`). Use **Baixar backup dos grupos (.json)** para guardar uma cópia ou levar para outro computador.

## Publicar no GitHub Pages

1. Envie o `index.html` para a raiz do repositório.
2. Em **Settings → Pages**, escolha a branch (ex.: `main`) e a pasta `/ (root)`.
3. A Central fica disponível em `https://<usuario>.github.io/<repositorio>/`.

## Compatibilidade

- **Navegadores:** Google Chrome e Microsoft Edge, nas versões atuais.
- **Sem conexão:** funciona offline, porque o leitor de Excel já vem dentro do arquivo.
- **Visualizadores embutidos:** pré-visualização de e-mail ou de chat podem bloquear impressão e downloads. Nesse caso, abra o arquivo direto no navegador.

## Estrutura

```
index.html   Central completa (HTML, CSS, JavaScript e imagens embutidos)
README.md    Este arquivo
```
