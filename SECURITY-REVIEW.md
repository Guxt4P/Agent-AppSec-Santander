Relatório de Revisão de Segurança — Gustavo Henrique Peres de Souza
🔍 Vulnerabilidade identificada: SQL Injection no sistema de login
• Nível de severidade: Crítico
• Arquivo analisado:app.py
• Área afetada: Consulta de autenticação
• Referência MITRE ATT&CK:T1190 — Exploit Public-Facing Application
• Nível de confiança da análise: 10/10
Descrição da vulnerabilidade
Durante a análise do sistema de autenticação, foi identificada uma falha de segurança relacionada a SQL Injection.
O problema estava na forma como os dados de usuário e senha eram inseridos diretamente na consulta SQL, sem o tratamento adequado.
Essa prática poderia permitir que uma entrada maliciosa modificasse a estrutura da consulta ao banco de dados, possibilitando a tentativa de contornar o processo de autenticação sem possuir credenciais válidas.
Correção aplicada
Para solucionar o problema, a consulta SQL foi modificada para utilizar parâmetros vinculados (?).
Essa abordagem separa os dados recebidos dos comandos SQL, impedindo que as informações fornecidas pelo usuário sejam interpretadas como instruções executáveis.
Também foi aplicado o limite de retorno de um registro e utilizada uma consulta que retorna apenas uma constante, evitando a exposição desnecessária de informações do banco de dados.
⚠️ Observação importante
A correção implementada resolve o problema de injeção SQL na consulta apresentada, mas ainda utiliza comparação direta de senhas.
Em aplicações reais, as senhas não devem ser armazenadas em texto puro. O recomendado é utilizar algoritmos próprios para armazenamento seguro de credenciais, como Argon2id, bcrypt ou scrypt, acompanhados de uma biblioteca apropriada para verificação.
Essa melhoria exige uma adaptação na estrutura de armazenamento das senhas e não faz parte da correção mínima apresentada neste relatório.

───

💻 Código após a correção
python
import sqlite3


def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')

    try:
        cursor = conexao.cursor()

        cursor.execute(
            """
            SELECT 1
            FROM usuarios
            WHERE username = ? AND password = ?
            LIMIT 1
            """,
            (usuario, senha)
        )

        resultado = cursor.fetchone()

        if resultado:
            return "Acesso Permitido!"

        return "Acesso Negado."

    finally:
        conexao.close()


───

🛡️ Conclusão da análise
A revisão demonstrou a importância de utilizar consultas parametrizadas para proteger aplicações contra ataques de SQL Injection.
A alteração realizada torna a consulta de autenticação mais segura, reduzindo o risco de manipulação indevida dos comandos SQL.
O exercício também reforçou a importância de realizar revisões periódicas de código e adotar boas práticas de desenvolvimento seguro.
Autor: Gustavo Henrique Peres de Souza
Projeto: Bootcamp de Cibersegurança Santander & DIO.
