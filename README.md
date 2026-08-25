**## 📚 Dicionário de Dados

| 🗂️ Entidade | 🔑 Atribuição | 🔤 Tipo | 📏 Tamanho | 📝 Descrição |
|:---|:---|:---|:---:|:---|
| **Cliente** | `id_cliente` | Inteiro | 11 | Identificador, PK, auto incrementável |
| **Cliente** | `nome` | Texto | 100 | Nome completo do cliente |
| **Cliente** | `cpf` | Texto | 14 | CPF do cliente |
| **Cliente** | `email` | Texto | 100 | E-mail do cliente |
| **Cliente** | `telefone` | Texto | 15 | Telefone do cliente |
| **Autor** | `id_autor` | Inteiro | 11 | Identificador, PK, auto incrementável |
| **Autor** | `nome` | Texto | 100 | Nome completo do autor |
| **Livro** | `id_livro` | Inteiro | 11 | Identificador, PK, auto incrementável |
| **Livro** | `id_autor` | Inteiro | 11 | Identificador do autor, FK |
| **Livro** | `titulo` | Texto | 150 | Título do livro |
| **Livro** | `isbn` | Texto | 20 | Código ISBN do livro |
| **Livro** | `ano_publicacao` | Inteiro | 4 | Ano de publicação do livro |
| **Livro** | `preco` | Decimal | 10,2 | Preço do livro |
| **Livro** | `estoque` | Inteiro | 11 | Quantidade disponível em estoque |
| **Venda** | `id_venda` | Inteiro | 11 | Identificador, PK, auto incrementável |
| **Venda** | `id_cliente` | Inteiro | 11 | Identificador do cliente, FK |
| **Venda** | `data_venda` | Data | 10 | Data em que a venda foi realizada |
| **Venda** | `forma_pagamento` | Texto | 30 | Forma de pagamento utilizada |
| **Venda** | `valor_total` | Decimal | 10,2 | Valor total da venda |
| **Item_Venda** | `id_item_venda` | Inteiro | 11 | Identificador, PK, auto incrementável |
| **Item_Venda** | `id_venda` | Inteiro | 11 | Identificador da venda, FK |
| **Item_Venda** | `id_livro` | Inteiro | 11 | Identificador do livro, FK |
| **Item_Venda** | `quantidade` | Inteiro | 11 | Quantidade de livros vendidos |
| **Item_Venda** | `preco_unitario` | Decimal | 10,2 | Preço unitário do livro |
| **Item_Venda** | `subtotal` | Decimal | 10,2 | Valor total dos itens |**
