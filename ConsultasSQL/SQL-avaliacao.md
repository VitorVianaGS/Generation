# SQL-12 --- Avaliação de Conclusão de Módulo

## Tarefa 1

**Enunciado:** Obtenha todos os pedidos de produtos que custam mais de
R\$ 25, exibindo id_pedido, id_produto, quantidade e total.

**Resposta:**

``` sql
SELECT pedidos.id_pedido, pedidos.id_produto,
       pedidos.quantidade, pedidos.total
FROM pedidos
INNER JOIN produtos
    ON pedidos.id_produto = produtos.id_produto
WHERE produtos.preco > 25;
```

## Tarefa 2

**Enunciado:** Liste cada cliente e a quantidade total de produtos
solicitados, ordenados pela maior quantidade total.

**Resposta:**

``` sql
SELECT clientes.nome_cliente,
       SUM(pedidos.quantidade)
FROM clientes
INNER JOIN pedidos
    ON clientes.id_cliente = pedidos.id_cliente
GROUP BY clientes.nome_cliente
ORDER BY SUM(pedidos.quantidade) DESC;
```

## Tarefa 3

**Enunciado:** Exiba o nome de cada produto, seu total de vendas e
classifique-o como "Receita Alta" se o total de vendas exceder R\$ 300,
caso contrário, "Receita Baixa".

**Resposta:**

``` sql
SELECT produtos.nome_produto,
       SUM(pedidos.total),
       CASE
           WHEN SUM(pedidos.total) > 300 THEN 'Receita Alta'
           ELSE 'Receita Baixa'
       END
FROM produtos
INNER JOIN pedidos
    ON produtos.id_produto = pedidos.id_produto
GROUP BY produtos.id_produto, produtos.nome_produto;
```

## Tarefa 4

**Enunciado:** Encontre clientes que fizeram pelo menos dois pedidos em
dezembro de 2023, com cada pedido totalizando mais de R\$ 100. Exiba
seus nomes e o número de pedidos qualificados.

**Resposta:**

``` sql
SELECT clientes.nome_cliente,
       COUNT(pedidos.id_pedido)
FROM clientes
INNER JOIN pedidos
    ON clientes.id_cliente = pedidos.id_cliente
WHERE pedidos.data_pedido BETWEEN '2023-12-01' AND '2023-12-31'
  AND pedidos.total > 100
GROUP BY clientes.id_cliente, clientes.nome_cliente
HAVING COUNT(pedidos.id_pedido) >= 2;
```

## Tarefa 5

**Enunciado:** Liste cada pedido com os três primeiros caracteres do
nome do cliente, o nome do produto e o valor total do pedido.

**Resposta:**

``` sql
SELECT pedidos.id_pedido,
       SUBSTRING(clientes.nome_cliente, 1, 3),
       produtos.nome_produto,
       pedidos.total
FROM pedidos
INNER JOIN clientes
    ON pedidos.id_cliente = clientes.id_cliente
INNER JOIN produtos
    ON pedidos.id_produto = produtos.id_produto
ORDER BY produtos.id_produto, pedidos.id_pedido;
```

## Tarefa 6

**Enunciado:** Agrupe os pedidos pelo nome do produto, converta os nomes
dos produtos para minúsculas e mostre a quantidade total pedida para
cada produto, ordenando pelo nome do produto.

**Resposta:**

``` sql
SELECT LOWER(produtos.nome_produto),
       SUM(pedidos.quantidade)
FROM produtos
INNER JOIN pedidos
    ON produtos.id_produto = pedidos.id_produto
GROUP BY produtos.id_produto, produtos.nome_produto
ORDER BY LOWER(produtos.nome_produto);
```
