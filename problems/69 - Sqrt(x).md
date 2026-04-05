>[!note] Description
> Given a non-negative integer `x`, return _the square root of_ `x` _rounded down to the nearest integer_. The returned integer should be **non-negative** as well.
>
> You **must not use** any built-in exponent function or operator.
>
>- For example, do not use `pow(x, 0.5)` in c++ or `x ** 0.5` in python.

>[!note] Rascunho da Solução
>Algoritmo: Busca Binária
>1. Crie 3 variáveis, left com 1 (início), right recebe o valor x (todo o tamanho) e ans como 0 para armazenar o valor mais baixo, caso a raiz seja imperfeita.
>2. Crie um loop, enquanto o left não for maior ou igual a right, continua.
>3. Dentro do loop, faça o cálculo do meio: left + (right - left) / 2 (evita Integer Overflow) e tire o quadrado do mid, como long.
>4. Faça a verificação para cada situação: se quad for o valor de x, retorna o mid (raiz), se quad for maior que x, diminui o right, caso contrário, então o quad é menor que o valor x, então, adiciona o valor baixo para ans, e aumenta o left.
>5. Por fim, caso o loop se encerre, então a raiz é imperfeita, retorne o ans.


### Código da Solução:

```csharp
public class Solution 
{
    public int MySqrt(int x) 
    {
        int left = 1, right = x, ans = 0;

        while (left <= right)
        {
            int mid = left + (right - left) / 2;
            long quad = (long) mid * mid;

            if (quad == x)
            {
                return mid;
            }
            else if (quad > x)
            {
                right = mid - 1;
            }
            else
            {
                ans = mid;
                left = mid + 1;
            }
        }
        
        return ans;      
    }
}
```

- Complexidade de Tempo: **Logarítmico O(log n)**
- Complexidade de Espaço: **Constante O(1)**

---
### Dúvidas
- Porque o uso do ans? Para pegar o valor de baixo (a raiz imperfeita), caso o próximo cálculo gere uma raiz maior do que o número alvo. 