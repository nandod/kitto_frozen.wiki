### How to filter data in a reference ###


### filter in dependence of the value of a field of the same model ###
The following example comes from a real project:

```yaml
ModelName: Pagamento
Fields:
....
  Customer: Reference(Cliente) not null
    PhysicalName: FK_PAGAMENTO_CUSTOMER
    Fields:
      Customer_Id:
        PhysicalName: CUSTOMER_ID
  Fattura: Reference(Fattura) not null
    Fields:
      Fattura_Id:
        PhysicalName: FATTURA_ID
    FilterBy:
      Customer: Customer
