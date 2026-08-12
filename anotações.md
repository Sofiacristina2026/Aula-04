Anotações importantes (não esquece bichinha) 
 senha do root:
 senha dentro do root: 

 Comando para apagar 
 ```sql
 DROP DATABASE lojamax
 ```



### Ensinamentos
O objetivo é criar uma loja para aprender os principais comandos do SQL.


---
```mermaid
erDiagram
   PRODUTOS{
      int id PK
      "Gerado automaticamente"
      varchar nome
      "Nome do produto"
      numeric 
      preço
      "Preço em reai"
      int estoque
      "Unidades disponíveis"
   }

---

obs: Colocar a loja aqui no vs code
```sql
-- CREATE TABLE produtos(
--     id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
--  nome VACHAr (50) NOT NULL,
--   preco NUMERIC(10,2) NOT NULL, 
--   estoque INT NOT NULL DEFAULT 0 
);

INSERT INTO produtos(nome, preço e estoques)
VALUES('Iphone 17',1000.00','15');

SELECT * From
produtos;


-- -- -- INSERT INTO cidades (nome,populacao)
-- -- -- VALUES ('Daca','36500000'),
-- -- --        ('Toquio','33400000'),
-- -- --        ('Nova Deli', '30200000'),
-- -- --        ('Xangai' , '29500000');

-- SELECT * FROM cidades ;