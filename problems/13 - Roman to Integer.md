>[!note] Description
> Roman numerals are represented by seven different symbols: `I`, `V`, `X`, `L`, `C`, `D` and `M`.
> ```text
> Symbol      Value
> I             1
> V             5
> X             10
> L             50
> C             100
> D             500
> M             1000
> ```
> For example, `2` is written as `II` in Roman numeral, just two ones added together. `12` is written as `XII`, which is simply `X + II`. The number `27` is written as `XXVII`, which is `XX + V + II`.
> 
> Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not `IIII`. Instead, the number four is written as `IV`. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as `IX`. There are six instances where subtraction is used:
> - `I` can be placed before `V` (5) and `X` (10) to make 4 and 9. 
> - `X` can be placed before `L` (50) and `C` (100) to make 40 and 90. 
> - `C` can be placed before `D` (500) and `M` (1000) to make 400 and 900.
> 
> Given a roman numeral, convert it to an integer.

>[!note] Rascunho da Solução
>1. Adicione dois valores: um para total e outro para armazenar o valorAnterior que foi calculado (começa com 0).
>2. Crie o `loop for` voltando, começando da última posição da string e vai até 0. Isso para evitar o `IndexOutOfRangeException`.
>3. Dentro do loop, crie um switch case para pegar o valor do caractere atual da string. Verifique qual é o valor e adicione em valorAtual.
>4. Verifique se o valorAtual é menor que o valorAnterior, se sim, subtrai. Caso contrário, soma.
>5. Adicione o valorAtual ao valorAnterior para o próximo loop. 
>6. Ao encerrar o loop, retorne o total.

### Código da Solução:

```csharp
public class Solution
{
    public int RomanToInt(string s)
    {
        int previousValue = 0;
        int total = 0;
        
        for (int i = s.Length - 1; i >= 0; i--)
        {
            int actualValue = s[i] switch
            {
                'I' => 1,
                'V' => 5,
                'X' => 10,
                'L' => 50,
                'C' => 100,
                'D' => 500,
                'M' => 1000,
                _ => 0
            };

            if (actualValue < previousValue)
            {
                total -= actualValue;
            }
            else
            {
                total += actualValue;
            }
            
            previousValue = actualValue;
        }
        
        return total;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Constante O(1)**

---

### Dúvidas:
- É necessário mapear todos os valores romanos? Não, pois basta pegar cada letra e seu valor, e realizar uma comparação entre a letra atual e a próxima na string. Se for menor, subtrai, se for maior, soma.
- Qual o problema principal que pode gerar erro no cálculo? Pode ocorrer o `IndexOutOfRangeException`, devido ao acesso inexistente ao tentar acessar a última posição. Portanto, deve ser necessário evitar uma volta nessa última posição, seja prevendo o futuro com short circuit, ou fazendo o loop rodar de trás para frente.