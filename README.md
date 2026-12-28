# Mega-Sena RAG

Aplicação em Python que consulta o histórico da Mega-Sena na API da Caixa, calcula estatísticas descritivas e gera um painel HTML com um jogo heurístico para o próximo concurso.

## O que faz

- Atualiza e mantém um cache local dos concursos.
- Calcula frequência, atraso, tendência e distribuição de dezenas.
- Compara concursos históricos semelhantes e faz backtesting descritivo.
- Gera uma combinação de 6 dezenas entre 1 e 60.
- Cria index.html com estatísticas e gráficos.
- Pode solicitar um comentário analítico a um modelo OpenAI, se a dependência e a chave estiverem configuradas.

> **Aviso:** resultados anteriores não permitem prever sorteios futuros. Cada concurso é independente. As análises e projeções deste projeto são heurísticas e não aumentam a probabilidade matemática de ganhar.

## Requisitos

- Python 3.10 ou superior
- Acesso à internet para consultar a API da Caixa
- A biblioteca requests

## Instalação

No PowerShell, dentro desta pasta:

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
~~~

## Executar

~~~powershell
python .\rag_megasena.py
~~~

Na primeira execução, o programa pode levar alguns minutos para baixar o histórico. Depois, ele reutiliza historico_megasena.json e busca concursos novos. O painel é salvo como index.html na pasta atual; abra esse arquivo no navegador para visualizar.

## Comentário opcional com OpenAI

Sem a biblioteca openai ou sem OPENAI_API_KEY, o restante da aplicação continua disponível e o painel mostra um aviso no lugar do comentário.

Para habilitar o comentário, instale a dependência opcional:

~~~powershell
python -m pip install openai
~~~

Configure a chave apenas na sessão atual do PowerShell:

~~~powershell
$env:OPENAI_API_KEY = "sua-chave"
python .\rag_megasena.py
~~~

Não coloque a chave no código, no README ou em arquivos enviados ao GitHub.

## Arquivos gerados

Estes arquivos ficam locais e são ignorados pelo Git:

- historico_megasena.json — cache dos concursos consultados
- index.html — painel gerado
- .venv/ e __pycache__/ — arquivos do ambiente Python

## Publicar no GitHub

Crie um repositório vazio no GitHub e, nesta pasta, execute:

~~~powershell
git init
git add .
git commit -m "Adiciona análise RAG da Mega-Sena"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
~~~

Troque a URL pelo endereço do repositório que você criou. Este projeto não inclui licença de uso; adicione uma licença se quiser definir como outras pessoas podem reutilizar o código.
