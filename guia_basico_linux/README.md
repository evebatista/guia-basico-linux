📘 Guia Básico de Linux — Terminal

📌 Introdução
Este guia tem como objetivo apresentar os principais comandos do Linux utilizados no terminal.

📂 Listagem de Arquivos e Diretórios

* ls — Lista os arquivos e pastas do diretório atual
* ls -l - Exibe a listagem detalhada (permissões, tamanho, data)
* ls -la - Exibe a listagem detalhada incluindo arquivos ocultos

Exemplo:
ls -la

📁 Navegação entre Diretórios

* cd nome_da_pasta  - Entra em um diretório 
* cd .. - Volta um nível
* cd ~ - Retorna ao diretório pessoal do usuário

Exemplo
cd Documentos

📦 Criação de Pastas

* mkdir nome_da_pasta - Criar uma nova pasta
* mkdri -p caminho/completo - Criar pastas em sequência

Exemplo: 
mkdir -p "Cursos/Hardware/Modulo 2"

📑 Listagem Recursiva

* ls -R pasta - Lista todo o conteúdo da pasta e subpastas

Exemplo:
ls -R Cursos

📝 Criação e Edição de Arquivos

* touch arquivo.txt - Cria um arquivo vazio
* nano arquivo.txt - Abre o editor de texto no terminal
* cat arquivo.txt - Exibe o conteúdo do arquivo

Exemplo:
touch exercicios.txt
nano exericicios.txt
cat exercicios.txt

🗑️ Remoção de Arquivos e Pastas

⚠️ Atenção: alguns comandos de remoção são irreversíveis.

* rm arquivo.txt - Remove um arquivo
* rmdir pasta - Remove uma pasta vazia
* rm -rf pasta - Remove a pasta e todo o seu conteúdo

Exemplo:
rm -rf Cursos/

⚙️ Diretórios Importantes do Sistema

* /etc - Arquivos de configuração do sistema
* /bin - Comandos essenciais do sistema

Exemplos:
ls /etc/
ls /etc/*.conf
ls /bin

🧠 Curiosidade

As primeiras versões do Linux foram desenvolvidas utilizando a linguagem C, o que contribuiu para sua portabilidade e desempenho.

✅ Conclusão

Este guia apresenta os comandos básicos do Linux necessários para iniciar o uso do terminal. Ele serve como material de apoiox para estudos e prática.

📌 Projeto pessoal desenvolvido por Evelin