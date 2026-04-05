
>[!note] Description
>Given an array of integers `nums` and an integer `target`, return _indices of the two numbers such that they add up to `target`_.
>You may assume that each input would have **_exactly_ one solution**, and you may not use the _same_ element twice.
>You can return the answer in any order.

>[!note] Rascunho da Solução
>Algoritmo: Dictionary
>
> `[1, 2, 3, 5] == {2, 3} 1, 2 indices = 5 soma (target)`
> 1. Cria um dicionário vazio.
> 2. Faz um loop para cada valor.
> 3. Faz um calculo para encontrar o complemento da soma: `sub = target - valorAtualLoop `
> 4. Verifica se o valor do complemento está dentro do dicionário (use `ContainsKey`). Se sim, retorna o indice do complemento (usando o complemento como chave), e o valor do índice do número atual do loop. Se não, adicione o valor atual do loop ao dicionário como chave e atribua o índice como valor.
> 5. Ao fim, caso não tenha nenhuma soma, apenas retorne um array vazio: `new int[] {};`

### Código da Solução:

```csharp
public class Solution 
{
    public int[] TwoSum(int[] nums, int target) 
    {
        Dictionary<int, int> map = new();

        for (int i = 0; i < nums.Length; i++) 
        {
            int sub = target - nums[i];
            if (map.ContainsKey(sub)) {
                return new int[] {map[sub], i};
            }
            map[nums[i]] = i;
        }

        return new int[] {};
    }
} 
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Linear O(N)**
