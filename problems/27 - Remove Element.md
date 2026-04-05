>[!note] Description
> Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in `nums` [**in-place**](https://en.wikipedia.org/wiki/In-place_algorithm). The order of the elements may be changed. Then return _the number of elements in_ `nums` _which are not equal to_ `val`.
>
> Consider the number of elements in `nums` which are not equal to `val` be `k`, to get accepted, you need to do the following things:
>
> - Change the array `nums` such that the first `k` elements of `nums` contain the elements which are not equal to `val`. The remaining elements of `nums` are not important as well as the size of `nums`.
> - Return `k`.

>[!note] Rascunho da Solução
>1. Crie o ponteiro k que recebe 0 para contar os valores que não sejam igual ao valor específico.
> 2. Crie um for loop para percorrer todo o array.
> 3. Dentro do loop, faça uma verificação sempre que o número atual não for igual ao valor específico. Se não for igual, nós atribuimos esse número na posição do k, que sobreescreve a posição do valor específico. Depois apenas incremente k.
> 4. Por fim, retorne a quantidade dos elementos com o k.

### Código da Solução:

```csharp
public class Solution 
{
    public int RemoveElement(int[] nums, int val) 
    {
        int k = 0;

        for (int i = 0; i < nums.Length; i++)
        {
            if (nums[i] != val)
            {
                nums[k] = nums[i];
                k++;
            }
        }
  
        return k;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Constante O(1)**

---
### Dúvidas
- O array é alterado para contar as ocorrências do valor? Sim, apenas sobreescrevendo as posições onde o valor específico está com números que sejam diferentes. Fazemos isso para contar os números que não sejam igual ao valor específico e evitar a ocorrência desse valor no array novamente. Como não é criado um novo espaço, é aceitável para o desafio.