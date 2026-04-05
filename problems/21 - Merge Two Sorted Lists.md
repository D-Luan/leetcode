>[!note] Description
> Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.
>
>An input string is valid if:
>
>1. Open brackets must be closed by the same type of brackets.
>2. Open brackets must be closed in the correct order.
>3. Every close bracket has a corresponding open bracket of the same type.

>[!note] Rascunho da Solução
>Algoritmo: Linked List
>1. Criar instância para uma nova lista encadeada (dummy) e passe para uma outra instância (atualList).
>2. Criar um loop enquanto a lista 1 e 2 não forem nulas.
>3. fazer uma verificação se a lista 1 é menor ou igual. Se sim, adiciona ao atualList e passe para o próximo next.
>4. Verificar caso a primeira verificação da lista 1 falhe. Quando a lista 2 é menor, adiciona ao atualList e passe para o próximo next.
>5. No fim do loop, avance o atualList para o próximo next.
>6. Com o loop terminado, verificar qual lista não é nula e ligar ao atualList os restos dos valores. Faça isso para lista 1 e 2.
>7. Por fim, retorne o next do dummy, removendo o nó falso.

### Código da Solução:

```csharp
public class Solution 
{
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) 
    {
        ListNode dummy = new(0);
        ListNode actual = dummy;

        while (list1 is not null && list2 is not null)
        {
            if (list1.val <= list2.val)
            {
                actual.next = list1;
                list1 = list1.next;
            }
            else 
            {
                actual.next = list2;
                list2 = list2.next;
            }
            
            actual = actual.next;
        }

        if (list1 is not null)
        {
            actual.next = list1;
        } else if (list2 is not null)
        {
            actual.next = list2;
        }

        return dummy.next;
    }
}
```

- Complexidade de Tempo: **Linear O(N + M)**
- Complexidade de Espaço: **Constante O(1)**

---

### Dúvidas:
- Deve trabalhar com o primeiro nó do dummy? Não, o primeiro nó é falso. Sempre trabalhe para o próximo nó. 
- Porque verificar se cada lista ainda não é nula após o loop? Porque uma lista pode conter menos valores que a outra, e isso faz sobrar valores. Portanto, deve-se adicionar esses valores ao dummy.