```mermaid
    classDiagram
        class produto{
            -nome: String
            -codigo: int
 }
        class venda{
            -numeroVenda: int
            -itens: ArrayList~Produto~
            -pagamento: Pagamento
            -situacao: Situacao
            
        }
        class situacao<<enumeration>>{
            AGUARDANDO_PAGAMENTO
            EM_ANALISE
            EFETIVADA
            EM_TRANSPORTE
            ENTREGUE
 }
        class prazos{
            -prazoRecebimento: int
 }
        class metodoPagamento<<enumeration>>{
            PIX
            BOLETO
            CREDITO
            DEBITO
            BITCOIN
 }
        class pagamento{
            -metodo: metodoPagamento
            +pagamento(v Venda, p MetodoPagamento) boolean
            
 }
    venda "1" *-- pagamento
    pagamento "1...*" *-- metodoPagamento
    venda "1"*-- situacao
    venda "1...*"*-- produto
    pagamento "1"*-- prazos
```
```mermaid
classDiagram
    class Memoria{
        -tipo: String
    }
    class Arquivos {
        -localArquivo
    }
    class Database{
        -tipoBanco: String
    }
    class Agenda{
        -numero: int
    }
    class acoes{
        
    }













```