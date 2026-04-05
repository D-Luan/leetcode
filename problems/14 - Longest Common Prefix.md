>[!note] Description
> Write a function to find the longest common prefix string amongst an array of strings.
> 
> If there is no common prefix, return an empty string `""`.

>[!note] Rascunho da Solução
>1. Pega a primeira palavra como o prefixo.
>2. Cria o loop para percorrer toda a string.
>3. Cria outro loop onde a condição é: enquanto a palavra atual do array não começar com o prefixo.
>4. Se não começar, corta a última letra do prefixo e testa de novo. Faz isso até o prefixo encaixar.
>5. Passa para a proxima palavra do array e repete o processo.
>6. Se em algum momento o prefixo ficar "", significa que não há letra em comum e o código encerra. 
>7. Retorne o prefixo.

### Código da Solução:

```csharp
public class Solution 
{
    public string LongestCommonPrefix(string[] strs) 
    {
        string prefix = strs[0];

        for (int i = 0; i < strs.Length; i++) 
        {
            while (!strs[i].StartsWith(prefix)) 
            {
                prefix = prefix.Substring(0, prefix.Length - 1);
            }
        }

        return prefix;        
    }
}
```

- Complexidade de Tempo: **Linear O(S)**
- Complexidade de Espaço: **Constante O(1)**

---

### Dúvidas:
- Porque o StartsWith para essa solução é melhor? Porque ele pega o prefixo e verifica se a string atual começa com esse prefixo. É uma forma mais legível, fácil e performático para verificação.
- Como o prefixo é cortado para verificar se a palavra contém o mesmo? Basta chamar Substring, fazer ele cortar o prefixo, do começo (0) e retirar o último elemento, usando Length - 1.