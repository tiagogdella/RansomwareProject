🇧🇷 Ransomware em Python – Projeto DIO
🔐 Sobre o Projeto

Este repositório contém uma implementação simples de um Ransomware educacional desenvolvido em Python, com base no desafio da DIO.
O objetivo é demonstrar o funcionamento de técnicas de criptografia e descriptografia de arquivos utilizando AES em modo CTR.

⚠️ Este projeto é exclusivamente para fins de estudo. Não utilize este código para qualquer atividade maliciosa.

📁 Arquivos do Projeto

encrypter.py — criptografa um arquivo usando AES

decrypter.py — descriptografa um arquivo previamente criptografado

teste.txt — arquivo de exemplo

🎯 Objetivos de Aprendizagem

Ao realizar este projeto, você será capaz de:

Aplicar conceitos de criptografia simétrica com AES

Entender o fluxo de encriptação/desencriptação de arquivos

Exercitar boas práticas de documentação

Utilizar Git/GitHub para versionamento e apresentação de projetos técnicos

🚀 Como Executar o Projeto
1. Instale o pyaes
pip install pyaes

2. Execute o Encrypter
python3 encrypter.py


Esse script:

Lê teste.txt

Criptografa seu conteúdo

Remove o arquivo original

Gera teste.txt.ransomwaretroll

3. Execute o Decrypter
python3 decrypter.py


Esse script:

Lê teste.txt.ransomwaretroll

Descriptografa o conteúdo

Remove o arquivo criptografado

Reconstrói o arquivo teste.txt

🧠 Como o Código Funciona
🔒 encrypter.py

Lê o arquivo original

Aplica AES CTR usando a chave "testeransomwares"

Remove o arquivo

Cria versão criptografada com extensão .ransomwaretroll

🔓 decrypter.py

Lê o arquivo criptografado

Usa a mesma chave AES

Remove o arquivo criptografado

Reconstrói o arquivo original

_________________________________________

🇺🇸 Ransomware in Python – DIO Challenge
🔐 About the Project

This repository contains an educational implementation of a Python Ransomware created for the DIO challenge.
The purpose is to demonstrate file encryption and decryption using AES (CTR mode).

⚠️ Educational use only. Do not use this code for malicious purposes.

📁 Project Files

encrypter.py — encrypts a file using AES

decrypter.py — decrypts the encrypted file

teste.txt — sample file

🎯 Learning Objectives

By completing this project, you will be able to:

Use symmetric encryption concepts with AES

Understand encryption/decryption workflows

Document technical reasoning clearly

Use Git/GitHub for project versioning and presentation

🚀 How to Run
1. Install pyaes
pip install pyaes

2. Run the Encrypter
python3 encrypter.py

3. Run the Decrypter
python3 decrypter.py

🔍 How the Code Works
🔒 encrypter.py

Reads original file

Encrypts content using AESModeOfOperationCTR

Deletes original file

Generates encrypted version

🔓 decrypter.py

Reads encrypted file

Uses same AES key

Deletes encrypted file

Restores original file
