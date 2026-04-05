>[!note] Description
> Given a string `s`, find the length of the **longest** without duplicate characters.

>[!note] Rascunho da Solução
>Algoritmo: Sliding Window
>1. Crie um HashSet para armazenar os caracteres e dois valores que representam esquerda, onde está o elemento, e tamanhoMáximo para representar o tamanho da substring.
>2. Crie um loop onde o valor da direita servirá para percorrer todo o tamanho da string.
>3. Dentro do loop for, crie um while, onde a condição é verificar se dentro do HashSet tem o caractere onde a direita está apontando na string. Se sim, a esquerda remove tudo até remover esse caractere, sempre passando para a proxima posição (incremento).
>4. Após o while, adicionar o valor do caractere dentro do HashSet e guardar o tamanhoMaximo, comparando o tamanhoMaximo atual com o valor do cálculo entre direita - esquerda + 1, que é o tamanho da operação da Sliding Window atual de forma inclusiva.

### Código da Solução:

```csharp
public class Solution 
{
    public int LengthOfLongestSubstring(string s) 
    {
        HashSet<char> sub = new();
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.Length; right++) 
        {
            while (sub.Contains(s[right])) 
            {
                sub.Remove(s[left]);
                left++;
            }

            sub.Add(s[right]);
            maxLength = Math.Max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Constante O(1)**

---

### Dúvidas:
- Porque usar Math.Max? Como existe a possibilidade da esquerda eliminar todos os elementos da substring, o Math.Max serve para tirar recorte do maior tamanho anterior e comparar com os valores futuros.
- A ordem da substring importa? Não, como o desafio pede um valor inteiro para obter o tamanho da substring, método devolve um inteiro, logo o uso do algoritmo Sliding Window é útil para realizar essa contagem em conjunto do Math.Max.
- Existe a possibilidade da esquerda remover todos os valores da substring? Sim, pois como ele está sempre parado em uma posição, se for um valor diferente do que a direita aponta, ele removerá tudo até chegar onde está o valor da direita. Por isso se faz necessário o uso do Math.Max.
- Porque usar +1 no cálculo do tamanho do Sliding Window? Porque os valores são inclusivos. Se você está lendo 3 valores, a direita e esquerda consideram 2, logo o +1 serve para acrescentar o valor inclusivo. 
	- Exemplo: `s = "abc"`. `a` está no índice **0** (`esquerda = 0`), `b` está no índice **1** e  `c` está no índice **2** (`direita = 2`).
