>[!note] Description
> Given an integer `n`, return _a string array_ `answer` _(**1-indexed**) where_:
>
> - `answer[i] == "FizzBuzz"` if `i` is divisible by `3` and `5`.
> - `answer[i] == "Fizz"` if `i` is divisible by `3`.
> - `answer[i] == "Buzz"` if `i` is divisible by `5`.
> - `answer[i] == i` (as a string) if none of the above conditions are true.

>[!note] Rascunho da Solução
>1. Crie uma instância do tipo IList para receber uma coleção com uma quantidade definida por n.
>2. Crie o loop for, iniciando de 1.
>3. Dentro do loop, crie um switch expression, onde a condição é verificação de duas condições: se i é divisível por 3 e 5. A partir dessa verificação temos que passar as palavras para a string item: Se as duas forem true, FizzBuzz, se 3 for true e 5 false, Fizz, Se 3 for false e 5 true, Buzz, caso nenhuma, i. Adicione o item a lista ao final do loop.
>4. Por fim, apenas retorne a lista.

### Código da Solução:

```csharp
public class Solution 
{
    public IList<string> FizzBuzz(int n) 
    {
        IList<string> ans = new List<string>(n);

        for (int i = 1; i <= n; i++)
        {
            string item = (i % 3 == 0, i % 5 == 0) switch
            {
                (true, true) => "FizzBuzz",
                (true, false) => "Fizz",
                (false, true) => "Buzz",
                (false, false) => i.ToString()
            };

            ans.Add(item);
        }

        return ans;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Linear O(N)**

---
### Dúvidas
- É possível passar uma condição booleana para uma switch expression? Sim, basta acrescentar a condição, e atribuir os valores a partir de true ou false. Também é possível fazer isso por meio de tuplas.