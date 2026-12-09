# InArt SQL Server (somente leitura)

Permite que o Claude consulte um banco Microsoft SQL Server em modo somente leitura. O Claude lista as tabelas e views, escreve a consulta SQL e responde com os dados. Comandos que alteram dados (INSERT, UPDATE, DELETE, DROP, EXEC e outros) são recusados.

## Instalação

Na instalação, informe servidor, banco, usuário e senha do SQL Server. Use um login que tenha apenas permissão de leitura (SELECT) nas tabelas ou views que o Claude pode ver.

## Ferramentas

- `get_schema`: lista tabelas e views, ou as colunas de um objeto.
- `consultar_sql`: executa uma consulta SELECT ou WITH e devolve até 500 linhas.

## Dados enviados

A cada consulta, o plugin envia os dados de conexão (incluindo a senha) e a SQL para o servidor do plugin em https://SEU-DOMINIO, que se conecta ao seu SQL Server e devolve o resultado. Por isso o SQL Server precisa aceitar conexões desse servidor.

## Privacy Policy / Política de privacidade

**Coleta:** o servidor do plugin recebe os dados de conexão e a consulta apenas para executá-la. **Armazenamento e retenção:** nada é gravado; os dados existem só durante a requisição. **Terceiros:** o servidor só se conecta ao SQL Server informado pelo usuário. **Contato:** contato@SEU-DOMINIO.

## Licença

MIT
