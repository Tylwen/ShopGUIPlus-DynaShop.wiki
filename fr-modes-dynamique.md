# Mode DYNAMIC

Le mode DYNAMIC permet de créer des prix évolutifs selon l'offre et la demande, sans gestion de stock.

## Configuration

```yaml
items:
  diamant:
    typeDynaShop: DYNAMIC
    buyPrice: 1000
    buyDynamic:
      min: 800
      max: 1200
      growth: 1.01
      decay: 0.99
    sellPrice: 900
    sellDynamic:
      min: 700
      max: 1100
      growth: 1.01
      decay: 0.99