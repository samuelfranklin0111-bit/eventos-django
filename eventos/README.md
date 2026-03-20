Etapa 1 — Respostas

1) Por que o arquivo .env não deve ser versionado?
Porque ele contém informações sensíveis, como chaves secretas e senhas. Se for enviado ao GitHub, qualquer pessoa pode ter acesso.

2) Qual a função do pip freeze no desenvolvimento em equipe?
Serve para gerar uma lista das bibliotecas instaladas com suas versões, permitindo que outras pessoas instalem as mesmas dependências.

3) O que pode acontecer se a SECRET_KEY for exposta?
Pode comprometer a segurança do sistema, permitindo acesso indevido e falsificação de dados.

4) Qual o papel do .gitignore em projetos colaborativos?
Evitar que arquivos desnecessários ou sensíveis sejam enviados ao repositório, como o .env, cache e ambiente virtual.S