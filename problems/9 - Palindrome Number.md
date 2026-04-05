>[!note] Description
> Given an integer `x`, return `true` _if_ `x` _is a_ _, and_ `false` _otherwise_.

>[!note] Rascunho da Solução
>1. Adicionar o número original a outra variável e criar novas variáveis, uma para ter o número reverso e o outro para operação.
>2. Antes do loop, verifique se o número é negativo, se sim, retorne falso.
>3. Crie um loop que só irá percorrer, enquanto o número da operação for diferente de 0.
>4. Dentro do loop, primeiro tire o resto do número para obter o último dígito com `mod 10`.
>5. Depois, remova o último dígito com uma divisão inteira com 10, para realizar a próxima operação.
>6. Por fim, passe o dígito para a última posição na variável do número reverso, onde deve ser feito primeiro a multiplicação do número reverso com 10 e depois somar com o dígito que deve entrar. `rev = (rev * 10) + op`
>7. Com o loop encerrado, verifique se o número reverso é igual ao número original, se sim, retorne true.
>8. Casa nada seja retornado, o retorno padrão deve ser false.

### Código da Solução:

```csharp
public class Solution 
{
    public bool IsPalindrome(int x) 
    {
        int num = x, rev = 0, op = 0;

        if (x < 0) return false;

        while (num != 0)
        {
            op = num % 10;
            num = num / 10;
            rev = (rev * 10) + op;
        }
        
        if (rev == x) return true;

        return false;
    }
}
```

- Complexidade de Tempo: **Constante O(1)**
- Complexidade de Espaço: **Logarítmica O(log10​(x))**

---

### Dúvidas:
- Como adiciono um dígito a um valor sem somar? Basta pegar o próprio valor e multiplicar por 10 e depois somar com o dígito que deve ser adicionado. 
```csharp
int id = 20;
int sufixo = 5;

// (20 * 10) + 5 = 205
int novoId = (id * 10) + sufixo;
```
