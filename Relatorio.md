# Relatório – Laboratório de Uso Consciente de Assistentes de IA

Aluno: Rodrigo Heisler Hoher 
Cartão UFRGS: 00615637 
Disciplina: INF01087  
Data: 01/12/2026

---

1. Assistente de IA utilizado
- versão gratuita: DeepSeek V4.1-Flash-1017
- Data de acesso: 01/12/2026

2. Tarefa 1 
2.1 Prompt inicial
> "Explique complexidade de tempo."

 2.2 Resposta obtida
O assistente apresentou uma definição genérica: "Complexidade de tempo é uma medida de quanto tempo um algoritmo leva para executar em função do tamanho da entrada. É geralmente expressa usando notação Big O, como O(n), O(log n), O(n²)." A resposta incluiu exemplos breves, mas não contextualizou para um público específico, não mencionou limitações práticas (constantes, caso médio vs. pior caso) e não indicou como aplicar o conceito.

 2.3 Análise crítica
- O que funcionou bem? A definição geral, a menção à notação Big O é correta.
- O que poderia melhorar? A resposta é superficial e genérica. Não distingue complexidade de tempo de complexidade de espaço, não explica o que é "entrada".
 2.4 Prompt refinado
> "Explique complexidade de tempo para um estudante de primeiro semestre de Ciência da Computação que já sabe o que é um algoritmo, mas nunca estudou análise assintótica. Inclua: (1) uma definição intuitiva com analogia do cotidiano; (2) a diferença entre O(1), O(n) e O(n²) com exemplos de código simples em pseudocódigo; (3) por que constantes são ignoradas na notação Big O; (4) uma limitação prática da análise de complexidade de tempo."

 2.5 Comparação entre versões
O prompt refinado produziu uma resposta mais longa e estruturada, com exemplos concretos e uma seção explícita sobre limitações. A diferença principal não foi o "conhecimento" do modelo, mas a delimitação do escopo e do público-alvo no prompt.

Prompt utilizado:

"Escreva um pequeno programa que calcule a média de uma lista de notas de um aluno."

Código gerado (resposta do assistente):

python
def calcular_media(notas):
    return sum(notas) / len(notas)

notas = [7.5, 8.0, 6.5, 9.0]
media = calcular_media(notas)
print("A média é:", media)
Explicação do código (feita por mim):

O programa define uma função calcular_media que recebe uma lista notas. Dentro dela, sum(notas) soma todos os elementos da lista e len(notas) conta quantos elementos existem. A divisão da soma pela quantidade resulta na média aritmética. Depois, cria-se uma lista de exemplo com quatro notas, chama-se a função e imprime-se o resultado com print. É um código curto, direto e sem nenhuma verificação.

Análise crítica da solução produzida:

Simples demais: resolve apenas o caso "feliz" (lista não vazia, com números válidos). Não trata lista vazia (geraria ZeroDivisionError), nem entradas não numéricas.

Sem validação: não verifica se as notas estão no intervalo esperado (ex.: 0 a 10).

Sem interação com o usuário: as notas estão fixas no código, o que limita a utilidade prática.

Lógica correta e clara: para o objetivo mínimo, a lógica está adequada e é fácil de entender.

Construções: usa apenas recursos básicos (função, sum, len, print), sem construções avançadas.

3.2 Segundo prompt (modificado, com elementos adicionais)
Prompt modificado utilizado:

"Escreva um programa em Python voltado para um programador iniciante. O programa deve ler notas digitadas pelo usuário (uma por linha), calcular a média e exibir o resultado. Inclua comentários explicando cada parte, exemplos de entrada e saída no topo do arquivo, tratamento de erros (entrada não numérica e lista vazia) e uma observação sobre possíveis vulnerabilidades de segurança."

Código gerado (resposta do assistente):

python
"""
Programa: Calcula a média de notas digitadas pelo usuário.

Exemplo de entrada:
    7.5
    8.0
    6.5
    fim

Exemplo de saída:
    Média das notas: 7.33

Observação de segurança:
    - O programa não executa o que o usuário digita (não usa eval/exec),
      evitando execução de código malicioso.
    - Entradas são convertidas com float() dentro de try/except.
    - Para uso real, limitar o tamanho da entrada e validar faixa (0 a 10).
"""

def ler_notas():
    """Lê notas até o usuário digitar 'fim'. Retorna lista de floats."""
    notas = []
    while True:
        entrada = input("Digite uma nota (ou 'fim' para encerrar): ").strip()
        if entrada.lower() == "fim":
            break
        try:
            nota = float(entrada)          # converte para número
            if nota < 0 or nota > 10:      # valida faixa
                print("Nota inválida: deve estar entre 0 e 10.")
                continue
            notas.append(nota)
        except ValueError:
            print("Entrada inválida: digite um número ou 'fim'.")
    return notas

def calcular_media(notas):
    """Calcula a média; lança ValueError se a lista estiver vazia."""
    if not notas:
        raise ValueError("Não é possível calcular a média de uma lista vazia.")
    return sum(notas) / len(notas)

def main():
    notas = ler_notas()
    try:
        media = calcular_media(notas)
        print(f"Média das notas: {media:.2f}")
    except ValueError as e:
        print(f"Erro: {e}")

if __name__ == "__main__":
    main()
Explicação do código (feita por mim):

O programa foi dividido em três funções. ler_notas() fica em loop pedindo uma nota por vez; se o usuário digitar fim, o loop para.. Também há validação de faixa (0 a 10). calcular_media() recebe a lista e lança uma exceção se ela estiver vazia, evitando divisão por zero. main() orquestra tudo e formata a saída com duas casas decimais.
Análise crítica da solução produzida:

Mais robusta: trata entradas inválidas, lista vazia e faixa de valores.

Didática: os comentários e o docstring com exemplos de entrada/saída atendem ao público iniciante.

Organização: a separação em funções facilita leitura e manutenção.

Segurança: evita eval/exec, converte entradas com float() e valida faixa — pontos importantes e mencionados no docstring.

Limitações: o loop while True pode rodar indefinidamente se o usuário não digitar fim; não há limite de quantidade de notas (para uso real, poderia haver um teto). Ainda assim, é adequado ao nível iniciante.

3.3 Comparação e reflexão (respondendo aos itens pedidos)
1 Como as respostas diferem?

A primeira resposta é mínima: uma função de duas linhas e um exemplo fixo. A segunda é bem mais extensa: lê entradas do usuário, separa responsabilidades em funções, inclui comentários, docstring com exemplos, tratamento de erros, validação de faixa e nota sobre segurança. A diferença principal é que o segundo prompt "forçou" o assistente a considerar casos de borda e o contexto do usuário (iniciante).

2 O assistente de IA foi fiel ao seu comando?

No primeiro prompt: sim, entregou um programa que calcula a média, mas de forma genérica e sem linguagem especificada (escolheu Python por conta própria).

No segundo prompt: sim, atendeu a todos os elementos solicitados — linguagem Python, nível iniciante, comentários, exemplos de entrada/saída, tratamento de erros e observação de segurança. Não houve elemento pedido que tenha sido ignorado.

3 Você compreendeu a solução proposta pela IA?

A primeira solução é totalmente compreensível: sum/len é lógica básica.

A segunda solução  é dificil de entedender primeira e facil

4 Como você verificou se os programas estavam corretos e adequados?

conferi se a fórmula da média estava correta (soma / quantidade), se o tratamento de lista vazia evitava divisão por zero e se o try/except cobria a conversão de entrada.


 checei item a item se linguagem, comentários, exemplos, tratamento de erros e nota de segurança estavam presentes.


Declaro que utilizei o assistente Deepseek como ferramenta de apoio,
tendo revisado todas as respostas e assumo total
responsabilidade pelo conteúdo final apresentado.
