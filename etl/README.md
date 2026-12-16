# ETL — Pentaho Data Integration

Esta pasta contém cinco transformações (.ktr) e um job (.kjb) que coordena a carga do Data Mart de vendas.

## Ordem de execução

1. Dimensão Forma de Pagamento
2. Dimensão Vendedor
3. Dimensão Produto
4. Dimensão Tempo
5. Fato Vendas

## Como executar

Mantenha os arquivos .ktr e .kjb nesta mesma pasta.

Abra os arquivos no Spoon e configure as conexões de origem e destino com suas próprias credenciais. As senhas foram removidas da versão publicada.

Os dados de acesso à origem usam variáveis do Pentaho. No Spoon, defina-as em **Edit > Edit the kettle.properties file**:

| Variável | Conteúdo |
|---|---|
| ORIGEM_HOST | Servidor do banco de origem |
| ORIGEM_BANCO | Nome do banco de origem |
| ORIGEM_USUARIO | Usuário de leitura |

Informe as senhas somente na sua cópia local. Não publique arquivos com o campo `<password>` preenchido.

Antes de executar o job, crie as tabelas de destino e confirme os caminhos das transformações.
