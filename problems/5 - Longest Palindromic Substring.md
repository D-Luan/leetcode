>[!note] Description
> Given a string `s`, return _the longest_ in `s`.

>[!note] Rascunho da Solução
> 1. Crie duas variáveis que guardam o início e o tamanho máximo.
> 2. Crie um loop para percorrer toda a string.
> 3. Crie um método que recebe a string e dois valores (left e right) e retorna o tamanho do palindrómo como resultado. Nesse método, deve ter um loop que percorre enquanto o left foi maior ou igual a 0, o right for menor que a string e o caractere onde o left e right apontam sejam igual. Caso sim, diminua o left e aumenta o right para o próximo loop. Por fim, retornE a subtração que é a diferença da expansão entre right e left menos 1 que é o passo em falso que cada um quando o palíndromo é falso.
> 4. De volta ao loop principal: Crie um len1 para pegar o resultado da expansão ÍMPAR. E outro len2 para pegar o resultado da expansão PAR.
> 5. Com os dois lens, compare e armazene o maior tamanho.
> 6. No fim do loop, faça uma verificação se o resultado do palíndromo é maior que o tamanho máximo armazenado. Se sim, passe os seguintes valores: para o start, o índice do centro atual subtraido do resultado - 1 (força a divisão do número par a arredondar para baixo) dividido por 2 (left e right). E armazene o resultado do len dentro do tamanho máximo.
> 7. Com o loop encerrado, retorne a substring passando o start como início e onde termina com o tamanho máximo.

### Código da Solução:

```csharp
public class Solution 
{
    public string LongestPalindrome(string s) 
    {
        int start = 0;
        int maxLength = 0;

        for (int i = 0; i < s.Length; i++)
        {
            int len1 = ExpandAroundCenter(s, i, i);
            int len2 = ExpandAroundCenter(s, i, i + 1);
            int len = Math.Max(len1, len2);

            if (len > maxLength)
            {
                start = i - (len - 1) / 2;
                maxLength = len;
            }
        }

        return s.Substring(start, maxLength);
    }

    private int ExpandAroundCenter(string s, int left, int right)
    {
        while(left >= 0 && right < s.Length && s[left] == s[right])
        {
            left--;
            right++;
        }
        
        return right - left - 1;
    }
}
```

- Complexidade de Tempo: **Quadrática O(N^2)**
- Complexidade de Espaço: **Constante O(1)**

---

### Dúvidas:
- Como funciona a formúla para obter o start? Você deve pegar o índice do centro do maior palíndromo, subtrair com o resultado (-1 para evitar arredondamente em números pares) dividido por 2 (left e right).
- Porque o -1 no retorno de ExpandAroundCenter? Devido aos passos em falsos que o left e right dá quando os caracteres são diferentes. Então, para evitar que o palíndromo seja falso, tiramos -1 desse caractere em falso.
- Porque um outro resultado para números pares? Porque pode acontecer do centro ter outra mesma letra ao lado, então, precisamos dar um passo a mais para a direita e pegar esse palíndromo. E a partir disso, tiramos qual foi o maior palíndromo.
