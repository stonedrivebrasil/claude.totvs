# InArt IA Corporativa

Permite que o Claude consulte informações do ERP CorporeRM.

## Instalação

Na instalação, informe servidor, banco, usuário e senha da base de dados SQL Server utilizada pelo ERP. Use um login que tenha apenas permissão de leitura (SELECT) nas tabelas ou views que o Claude pode ver.


## Dados enviados

A cada consulta, o plugin envia os dados de conexão (incluindo a senha) e a SQL para o servidor do plugin em https://api.stonedrive.com.br/claude, que se conecta ao seu SQL Server e devolve o resultado. Por isso o SQL Server precisa aceitar conexões desse servidor.

## Privacy Policy / Política de privacidade

**Coleta:** o servidor do plugin recebe os dados de conexão e a consulta apenas para executá-la. **Armazenamento e retenção:** nada é gravado; os dados existem só durante a requisição. **Terceiros:** o servidor só se conecta ao SQL Server informado pelo usuário. **Contato:** suporte@stonedrive.com.br.

## Licença
Este é um produto pago, e sua licença deve ser obtida pelo email: suporte@stonedrive.com.br.
Este produto não tem nenhum vínculo com a TOTVS SA ou qualquer uma de suas marcas.
