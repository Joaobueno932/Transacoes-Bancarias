# Simulação de Transações Bancárias em COBOL

## Visão Geral

Este projeto é um simulador de processamento de transações bancárias (créditos e débitos) em contas de clientes.
O programa lê um arquivo com transações, atualiza um arquivo mestre de contas indexado e registra o resultado de cada operação em um log.

## Funcionalidades

* **Processar transações** a partir de um arquivo sequencial (`TRANSACTIONS_IN.DAT`).
* **Atualizar contas** em um arquivo mestre indexado (`ACCOUNTS.DAT`).
* **Tratar erros** como conta inexistente, saldo insuficiente e transação inválida.
* **Gerar log detalhado** (`TRANSACTION_LOG.RPT`) com o status de cada operação.
* **Criar arquivo mestre de exemplo** se não existir, para facilitar testes.

## Estrutura dos Arquivos

* `TRANSSIM.COB` – Código-fonte principal
* `TRANSACTIONS_IN.DAT` – Arquivo de entrada com as transações
* `ACCOUNTS.DAT` – Arquivo mestre indexado das contas
* `TRANSACTION_LOG.RPT` – Log de execução

## Formatos de Arquivo

### `TRANSACTIONS_IN.DAT` (entrada)

* Posições 1–10: Número da conta
* Posição 11: Tipo (`C` = crédito, `D` = débito)
* Posições 12–18: Valor (sem ponto decimal, ex: 10000 = 100.00)
* Posições 19–48: Descrição

### `ACCOUNTS.DAT` (mestre indexado)

* Número da conta – chave primária (`PIC 9(10)`)
* Nome do titular (`PIC X(30)`)
* Saldo (`PIC S9(9)V99`)

## Como Executar

**Pré-requisito:** compilador COBOL (ex.: GnuCOBOL).

1. Entre no diretório do projeto:

   ```bash
   cd cobol_projects/bank_transaction_simulator
   ```

2. Crie `TRANSACTIONS_IN.DAT` no formato indicado, se necessário.

3. Compile:

   ```bash
   cobc -x TRANSSIM.COB
   ```

4. Execute:

   ```bash
   ./TRANSSIM
   ```

5. Confira os arquivos gerados/atualizados:

   * `ACCOUNTS.DAT`
   * `TRANSACTION_LOG.RPT`

## O que este projeto demonstra

* Manipulação de **arquivos indexados** no COBOL.
* Aplicação de **regras de negócio** para débitos e créditos.
* **Validação** de saldo e tipo de transação.
* Uso de `FILE STATUS` e tratamento de erros.
* Geração de logs para auditoria.
* Inicialização de dados para testes.

