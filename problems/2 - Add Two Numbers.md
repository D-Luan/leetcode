>[!note] Description
> You are given two **non-empty** linked lists representing two non-negative integers. The digits are stored in **reverse order**, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.
> 
> You may assume the two numbers do not contain any leading zero, except the number 0 itself.

>[!note] Rascunho da Solução
>Algoritmo: Linked List
>
>1. Cria a sentinela inicializada com 0.
>2. Adicione as NodeLists separando em variáveis, p (first pointer) recebe a primeira, q (second pointer) recebe a segunda e curr (current) recebe o sentinel.
>3. Pega o carry, inicializado como 0. 
>4. Faça um loop while, enquanto p e q não forem nulos, rode o loop.
>5. Crie novas variáveis x e y para p e q, respectivamente. Eles devem realizar uma verificação, se não forem nulos, recebem o valor de cada p e q, caso contrário, recebe 0. Exemplo: Valores do nó atual, `x = 2, y = 5.`
>6. A variável sum, recebe a soma do `carry com x e y = 0 + 2 + 5 = 7
>7. O carry recebe a divisão inteira de sum por 10. `carry = 7 / 10 = 0.`
>8. O próximo valor de curr.next, recebe um novo nó com sum mod 10. `curr = sum % 10 = 7.`
>9. O curr atual recebe o próximo nó de curr. `curr = curr.next`
>10. Se nó atual de p e q não forem nulos, recebem o próximo nó. `p = p.next e q = q.next.`
>11. Ao terminar o Loop, verifique se o carry ainda armazena valor, se sim, então curr.next recebe um próximo nó contendo o valor do carry.
>12. Retorne a lista eliminando o sentinela 0 com o próximo nó, `sentinel.next.`

### Código da Solução:

```csharp
public class Solution 
{
    public ListNode AddTwoNumbers(ListNode l1, ListNode l2) 
    {
        ListNode sentinel = new(0);

        ListNode p = l1, q = l2, curr = sentinel;
        int carry = 0;

        while (p is not null || q is not null) 
        {
            int x = (p is not null) ? p.val : 0;
            int y = (q is not null) ? q.val : 0;
            int sum = carry + x + y;
            carry = sum / 10;

            curr.next = new(sum % 10);
            curr = curr.next;

            if (p is not null) p = p.next;
            if (q is not null) q = q.next;
        }

        if (carry > 0) curr.next = new(carry);

        return sentinel.next;
    }
}
```

- Complexidade de Tempo: **Linear O(N)**
- Complexidade de Espaço: **Linear O(N)**
---

### Dúvidas:
- Porque o uso do next? Todos os nós são passados por referência, ou seja, todos os nós de uma linkedlist é um ponteiro que referencia a posição do valor na memória.
- O que é o carry ("vai um")? Como cada nó só pode calcular valores de 0 a 9, o carry é usado para deixar a unidade e jogar a dezena para o próximo cálculo (vai um).
- Porque inicializar o sentinel com 0? Para ter uma valor para se trabalhar sem ter que verificar se é nulo e evitar inconsistência disso, é apenas para facilitar o trabalho, ele será descartado no final.
- Porque os valores são invertidos ao invés de começar pelo maior valor? Para facilitar o trabalho do computador, pois trabalhar com unidades é mais rápido para o processamento e possibilita o uso do carry (vai um). É a mesma abordagem usada por Little Endian.
