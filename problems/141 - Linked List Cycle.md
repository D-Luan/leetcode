>[!note] Description
> Given `head`, the head of a linked list, determine if the linked list has a cycle in it.
>
> There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the `next` pointer. Internally, `pos` is used to denote the index of the node that tail's `next` pointer is connected to. **Note that `pos` is not passed as a parameter**.
>
> Return `true` _if there is a cycle in the linked list_. Otherwise, return `false`.

>[!note] Rascunho da Solução
>1. Crie dois ponteiros. Ambos recebem o head.
>2. Crie um loop, enquanto o nó atual do fast não for nulo e o próximo nó do fast também não for nulo, continua.
> 3. Faça o slow andar uma vez, e o fast andar duas vezes.
> 4. Faça uma verificação: se ambos, forem iguais, então é true.
> 5. Se o fast encontrar um nó nulo, então o loop se quebra e retorna false.


### Código da Solução:

```csharp
public class Solution 
{
    public bool HasCycle(ListNode head) 
    {
        ListNode slow = head;
        ListNode fast = head;

        while (fast is not null && fast.next is not null)
        {
            slow = slow.next;
            fast = fast.next.next;
  
            if (slow == fast) return true;
        }
        
        return false;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Constante O(1)**

---
### Dúvidas
- Porque o fast tem que andar duas vezes? Porque ele precisa encontrar o nó que cria o cyclo para verificar se é o mesmo do slow. Se não for, ele vai encontrar um nó nulo e encerrar o loop.
- Porque esse ciclo é criado? Porque há um nó que está apontando para a mesma posição de um nó mais a frente, então, isso irá fazer a lista entrar em um loop, sempre voltando.