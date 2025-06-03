# HOME
A lógica de programação é a base fundamental para o desenvolvimento de softwares e sistemas computacionais. Ela consiste na habilidade de pensar de forma estruturada e lógica para resolver problemas e criar algoritmos que possam ser executados por um computador.

Sua importância reside no fato de que, sem uma boa compreensão da lógica de programação, é praticamente impossível escrever códigos eficientes e funcionais. Ela permite aos programadores decompor problemas complexos em partes menores e mais gerenciáveis, identificar padrões e aplicar algoritmos apropriados para alcançar a solução desejada.

Os conceitos da lógica de programação são aplicados em uma ampla variedade de áreas, incluindo desenvolvimento de software, engenharia de sistemas, ciência de dados, inteligência artificial, jogos digitais, automação, entre outros. Basicamente, qualquer domínio que envolva processamento de dados e automação requer uma compreensão sólida da lógica de programação para desenvolver soluções eficazes e eficientes.


# Curso Introdutório ao Python 🐍

Bem-vindo(a) ao seu guia completo para aprender **Python do zero**!

Essa wiki foi criada para servir como material de apoio para iniciantes que querem aprender programação usando a linguagem Python — uma das mais populares e versáteis do mundo.

---

## 📚 Índice

1. [Introdução](#1-introdução-ao-python-)
2. [Primeiros Passos](#2-primeiros-passos-com-python-)
3. [Variáveis e Tipos Básicos](#3-variáveis-e-tipos-básicos-)
4. [Controle de Fluxo](#4-controle-de-fluxo-)
5. [Estruturas de Dados](#5-estruturas-de-dados-)
6. [Funções](#6-funções-)
7. [Manipulação de Arquivos](#7-manipulação-de-arquivos-)
8. [Tratamento de Erros](#8-tratamento-de-erros-)
9. [Módulos e Pacotes](#9-módulos-e-pacotes-)
10. [Exercícios Práticos](#10-exercícios-práticos-)
11. [Recursos Adicionais](#11-recursos-adicionais-)

---

## 1. Introdução ao Python 🐍

### O que é Python?

Python é uma linguagem de programação de alto nível, interpretada, de propósito geral e com sintaxe simples e legível. Foi criada por Guido van Rossum e lançada em 1991.

### Por que aprender Python?

- ✅ Fácil de aprender e ler  
- 🔧 Versátil: usada em web, automações, ciência de dados, IA, jogos e mais!  
- 📦 Grande número de bibliotecas e frameworks  
- 👥 Comunidade ativa e grande  

### Principais características

- Código limpo e legível  
- Indentação define blocos de código  
- Multi-paradigma (Orientado a Objetos, Funcional, Procedural)  
- Multiplataforma  

### Onde Python é usado?

- Web: Django, Flask  
- Ciência de Dados: Pandas, NumPy, Matplotlib  
- Automação: scripts  
- Machine Learning: TensorFlow, Scikit-learn  
- Jogos: Pygame  

### Como instalar o Python

1. Acesse [python.org](https://www.python.org/) 
2. Baixe a versão mais recente para seu sistema operacional
3. Durante a instalação, marque a opção **"Add to PATH"**
4. Confirme a instalação abrindo o terminal/cmd e digitando:
   ```bash
   python --version

Editores recomendados
Visual Studio Code (VSCode)
PyCharm
Thonny
Jupyter Notebook (para ciência de dados)

2. Primeiros Passos com Python 💻
Seu primeiro programa
Vamos escrever o famoso "Olá, Mundo!" em Python:

python


1
print("Hello World")
Este comando exibe uma mensagem no terminal/console.

Comentários
Comentários são ignorados pelo interpretador Python e servem para explicar o código:

python


1
2
3
4
5
6
⌄
# Isso é um comentário de linha única

"""
Isso é um comentário
de múltiplas linhas
"""
Variáveis
Variáveis armazenam valores na memória:

python


1
2
3
4
nome = "João"
idade = 25
altura = 1.75
estudando = True
Tipos básicos
TIPO
EXEMPLO
int
10
float
3.14
str
"texto"
bool
True
ou
False

Entrada de dados
Você pode receber informações do usuário com input():

python


1
2
nome = input("Qual é o seu nome? ")
print("Olá,", nome)
💡 Dica: input() sempre retorna uma string. Use int() ou float() para converter:

python


1
idade = int(input("Quantos anos você tem? "))
3. Variáveis e Tipos Básicos 🧮
Strings
Strings são sequências de caracteres:

python


1
2
3
nome = "Ana"
sobrenome = 'Silva'
mensagem = f"Bem-vinda, {nome} {sobrenome}!"
Métodos úteis:
.upper() → transforma em maiúsculas
.lower() → transforma em minúsculas
.strip() → remove espaços extras
.replace('a', 'x') → substitui letras
Números
Tipos numéricos em Python:

python


1
2
3
idade = 20         # int
nota = 8.5         # float
complexo = 2 + 3j  # complex
Operadores matemáticos:
OPERADOR
FUNÇÃO
+
Soma
-
Subtração
*
Multiplicação
/
Divisão
//
Divisão inteira
%
Resto da divisão
**
Potenciação

Booleanos
Valores lógicos:

python


1
2
ativo = True
desligado = False
Operadores lógicos: and, or, not

Conversão entre tipos
python


1
2
3
idade_str = "25"
idade_int = int(idade_str)
altura_int = int(1.75)  # Resultado: 1
4. Controle de Fluxo 🔄
Condicionais
python


1
2
3
4
5
6
⌄
⌄
idade = 18

if idade >= 18:
    print("Você é maior de idade.")
else:
    print("Você é menor de idade.")
Também podemos usar elif para múltiplas condições:

python


1
2
3
4
5
6
7
8
⌄
⌄
⌄
nota = 7

if nota >= 9:
    print("Excelente!")
elif nota >= 6:
    print("Aprovado")
else:
    print("Reprovado")
Laços
for
python


1
2
⌄
for numero in range(1, 6):
    print(numero)
while
python


1
2
3
4
⌄
contador = 1
while contador <= 5:
    print(contador)
    contador += 1
Palavras-chave úteis:
break: interrompe o laço
continue: pula uma iteração
pass: placeholder (não faz nada)
5. Estruturas de Dados 🗂️
Listas
Listas são mutáveis e ordenadas:

python


1
2
3
numeros = [1, 2, 3]
numeros.append(4)
numeros.remove(2)
Acessar elementos:

python


1
2
print(numeros[0])  # Primeiro item
print(numeros[-1]) # Último item
Tuplas
São imutáveis:

python


1
2
coordenadas = (10, 20)
x, y = coordenadas
Dicionários
Armazenam pares chave-valor:

python


1
2
3
4
5
⌄
pessoa = {
    "nome": "Carlos",
    "idade": 30,
    "cidade": "São Paulo"
}
Acessar valores:

python


1
print(pessoa["nome"])
Conjuntos (set)
Conjuntos não permitem duplicatas:

python


1
2
numeros = {1, 2, 3, 3}
print(numeros)  # Saída: {1, 2, 3}
6. Funções 🛠️
Definindo funções
python


1
2
3
4
⌄
def saudacao(nome):
    return f"Olá, {nome}!"

print(saudacao("Maria"))
Parâmetros e retornos
python


1
2
3
4
5
⌄
def soma(a, b):
    return a + b

resultado = soma(3, 5)
print(resultado)  # Saída: 8
Escopo de variáveis
Variáveis definidas dentro de uma função só existem ali.

python


1
2
3
4
5
6
⌄
def teste():
    x = 10
    print(x)

teste()
# print(x) -> Erro: x não está definido fora da função
Funções anônimas (lambda)
python


1
2
dobro = lambda x: x * 2
print(dobro(5))  # Saída: 10
7. Manipulação de Arquivos 📁
Abrindo e lendo arquivos
python


1
2
3
⌄
with open("exemplo.txt", "r") as arquivo:
    conteudo = arquivo.read()
    print(conteudo)
Escrevendo em arquivos
python


1
2
⌄
with open("exemplo.txt", "w") as arquivo:
    arquivo.write("Este é um texto de exemplo.")
Modos de abertura
MODO
DESCRIÇÃO
r
Leitura (arquivo deve existir)
w
Escrita (cria ou sobrescreve)
a
Anexar (mantém conteúdo existente)

8. Tratamento de Erros 🧪
Usando try e except
python


1
2
3
4
5
⌄
⌄
try:
    numero = int(input("Digite um número: "))
    print("Você digitou:", numero)
except ValueError:
    print("Erro: isso não é um número válido.")
Levantando exceções
python


1
2
3
4
5
6
7
8
9
⌄
⌄
⌄
⌄
def divisao(a, b):
    if b == 0:
        raise ZeroDivisionError("Divisão por zero não é permitida.")
    return a / b

try:
    resultado = divisao(10, 0)
except ZeroDivisionError as e:
    print(e)
Bloco finally
Sempre executa, independentemente de erro:

python


1
2
3
4
5
6
7
⌄
⌄
⌄
try:
    arquivo = open("dados.txt", "r")
    # ... leitura do arquivo ...
except FileNotFoundError:
    print("Arquivo não encontrado.")
finally:
    print("Processo finalizado.")
9. Módulos e Pacotes 📦
Importando módulos
python


1
2
import math
print(math.sqrt(16))  # Saída: 4.0
Importar partes específicas:

python


1
2
from random import randint
print(randint(1, 10))
Criando seus próprios módulos
Crie um arquivo chamado meu_modulo.py:

python


1
2
3
⌄
# meu_modulo.py
def cumprimentar(nome):
    return f"Olá, {nome}!"
Use no outro arquivo:

python


1
2
import meu_modulo
print(meu_modulo.cumprimentar("João"))
Instalando pacotes
Use pip para instalar pacotes externos:

bash


1
pip install requests
Exemplo de uso:

python


1
2
3
import requests
resposta = requests.get("https://jsonplaceholder.typicode.com/posts/1") 
print(resposta.json())
Ambientes virtuais
Crie um ambiente isolado:

bash


1
2
3
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
10. Exercícios Práticos 🧠
Exercício 1: Calculadora Simples
Escreva um programa que peça dois números e mostre a soma, subtração, multiplicação e divisão.

Exercício 2: Verificador de Palíndromo
Crie uma função que verifica se uma palavra é igual quando lida de trás para frente.

Exercício 3: Lista de Compras
Faça um programa que permita adicionar itens a uma lista e mostrá-los.

Exercício 4: Jogo da Adivinhação
Crie um jogo onde o computador sorteia um número e o usuário tenta adivinhar.

Projeto Final: To-do List no Terminal
Desenvolva um programa que permite adicionar, listar e remover tarefas.

11. Recursos Adicionais 📚
Livros Recomendados
Python Crash Course – Eric Matthes
Automate the Boring Stuff – Al Sweigart
Fluent Python – Luciano Ramalho
Canais no YouTube
Hashtag Programação
Dev Aprender
Corey Schafer (em inglês)
Documentação Oficial
docs.python.org/3
Comunidades Online
Stack Overflow
Reddit: r/learnpython
Discord: comunidades de Python Brasil
GitHub: projetos open source
🚀 Continue aprendendo e explorando esse universo incrível da programação com Python!

