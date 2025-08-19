# Folha-de-Ponto

# Gerador de Frequência em PDF

Este script gera **folhas de ponto (frequência)** em formato PDF a partir de uma planilha Excel com dados de **colaboradores** e **feriados**.
Foi desenvolvido para rodar no **Google Colab**, permitindo exportar relatórios individuais, por setor ou em lote.


## Requisitos

Antes de rodar, instale as dependências:

```bash
!pip install pandas reportlab openpyxl
```

Bibliotecas utilizadas:

* **pandas** → leitura e manipulação da planilha Excel
* **reportlab** → criação dos PDFs
* **openpyxl** → suporte à leitura de arquivos `.xlsx`
* **os, shutil, re, datetime** → manipulação de arquivos e datas
* **google.colab.files** → upload e download de arquivos no Colab


## Estrutura esperada da planilha (`FOLHA_DE_PONTO_BASE_DE_DADOS.xlsx`)

O arquivo Excel deve conter duas abas:

1. **COLABORADORES** (colunas obrigatórias):

   * `SERVIDOR`
   * `MATRÍCULA`
   * `CARGO`
   * `SETOR`

2. **FERIADOS** (colunas obrigatórias):

   * `DATA` (no formato `dd/mm/aaaa`)
   * `FERIADO` (descrição do feriado)


## Como usar

1. **Upload dos arquivos no Colab**

   * Faça upload da logo (`logo.png`)
   * Faça upload da planilha (`FOLHA_DE_PONTO_BASE_DE_DADOS.xlsx`)

2. **Selecione o modo de geração**
   O sistema oferece três opções:

   ```
   1 - Gerar Ponto Individual
   2 - Gerar por Setor
   3 - Gerar em Lote
   ```

3. **Informe o mês/ano** no formato `mm/aaaa`.
   Exemplo: `08/2024`

4. O script gera os PDFs na pasta **frequencia\_gerada** e, ao final, cria um arquivo compactado `frequencias_geradas.zip` para download.

## Funcionalidades

* Geração de **tabela de frequência mensal**, incluindo:

  * Dias úteis
  * Feriados (marcados automaticamente)
  * Fins de semana (sábado e domingo)
* Geração automática de:

  * **Frequência individual (um PDF por servidor)**
  * **Frequência por setor (um PDF com todos os servidores do setor)**
  * **Frequência geral (um PDF único com todos os setores e servidores)**
* Exportação final compactada em `.zip`


## Observações

* Servidores do cargo **Portaria** não têm feriados/fins de semana marcados com traços.
* Nomes de arquivos são higienizados para evitar caracteres inválidos.
* Campos de **assinatura do servidor e do superior** são incluídos no rodapé.
* É possível ignorar setores específicos editando a lista `setores_ignorar` no código.


## Exemplo de saída

* `Maria_Silva_AGOSTO_2024.pdf` → (modo individual)
* `Frequencia_FINANCEIRO_AGOSTO_2024.pdf` → (modo setor)
* `Frequencias_TODOS_AGOSTO_2024.pdf` → (modo lote)
* `frequencias_geradas.zip` → compactado com todos os PDFs
