>[!note] Description
> Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.
>
>An input string is valid if:
>
>1. Open brackets must be closed by the same type of brackets.
>2. Open brackets must be closed in the correct order.
>3. Every close bracket has a corresponding open bracket of the same type.

>[!note] Rascunho da Solução
>Algoritmo: Stack
>4. Crie uma instância vaiza do stack para pegar caracteres.
>5. Crie um loop foreach, onde pegará cada caractere da string.
>6. Verifique se o caractere atual para pegar apenas a abertura e colocar na stack (push). Cada caractere que for adicionado vai ficar no topo e outros que já estavam, vai sendo empurrado para baixo. 
>7. Se não for a abertura, conte a stack para verificar se há alguma abertura. Se a contagem for 0, significa que não tem abertura e retorne falso. 
>8. Caso tenha uma abertura, tira o elemento do topo, e verifica se cada fechamento é diferente da abertura do topo. Se for diferente, retorna falso. 
>9. Por fim, retorna true apenas se a stack estiver vazia, ou seja, for igual a 0.

### Código da Solução:

```csharp
public class Solution 
{
    public bool IsValid(string s) 
    {
        Stack<char> stack = new();

        foreach (char c in s)
        {
            if (c is '(' || c is '[' || c is '{')
            {
                stack.Push(c);
            }
            else
            {
                if (stack.Count == 0) return false;

                char top = stack.Pop();

                switch (c)
                {
                    case ')' when top != '(': return false;
                    case ']' when top != '[': return false;
                    case '}' when top != '{': return false;
                };
            }
        }
        
        return stack.Count == 0;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Linear O(N)**

---

### Dúvidas:
- Porque usar o Stack? Porque cada abertura é colocada no topo da stack, e empurra as outras aberturas para baixo, garantindo ordem e consistência na análise do fechamento. Portanto, a abertura atual (que está no topo) deve ser fechada com o par correspondente, antes de colocar um fechamento diferente. Qualquer fechamento diferente resulta em falso. 
- Porque ao retornar true, verificamos se a stack ta zerada? Porque como a abertura é adicionada no topo para verificar o fechamento, a abertura é removida se o fechamento estiver correto, e faz com que outra abertura abaixo fique no topo. Cada abertura removida, faz a stack ficar vazia no final, o que resulta em verdadeiro.