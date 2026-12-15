# Controle de Ativos de TI

Protótipo de aplicação web para inventário de equipamentos e acompanhamento de manutenções.

## Escopo
- Cadastro de ativos por identificação patrimonial, local, setor e responsável.
- Registro de características dos equipamentos.
- Histórico de manutenção associado ao ativo e ao técnico responsável.

## Tecnologias
Python, Django 4.2, PostgreSQL (driver psycopg2), Bootstrap, Pandas e Plotly.

## Estrutura
- `ativos/`: configuração do projeto Django.
- `core/`: modelos e lógica da aplicação.
- `templates/` e `static/`: interface web.

## Estado do projeto
Versão histórica de desenvolvimento, não indicada para produção. Antes de executar, revisar configurações, atualizar dependências e substituir o modelo legado de autenticação pela autenticação segura do Django. Utilize exclusivamente dados fictícios; não cadastre senhas, chaves de licença ou informações corporativas reais.

## Execução local
Após revisar e configurar um banco de teste, crie um ambiente virtual, instale as dependências de `requirements.txt` e execute as migrações com `python manage.py migrate`. O servidor de desenvolvimento é iniciado com `python manage.py runserver`.

A execução não foi validada nesta revisão de documentação.
