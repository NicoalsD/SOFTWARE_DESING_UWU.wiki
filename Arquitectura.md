# Arquitectura

## Diagrama de clases (PlantUML)

Fuente: `docs/diagrams/class-diagram.puml`

![Diagrama de clases PlantUML](https://www.plantuml.com/plantuml/svg/ZLHRJy8m57xVhsZsD6GZclYq6CA2Craom8ZwQWwZOCEsBcqnKUD_T_Gow2pg4-lvBlrspc4JBe29VLLwhsID4QuQyOugNAqmunxVaRe11XKgIk0y4OAHrLxWhA3radnWTEbv3HGxs69q1oj62fW2OvIZJmyfZQdB2a8HQage1V0OvOIBctjv6ajiQBY1apFGf2qMgiA3WTE57mbkenYzKR9ksLzU5rDXNKe15TGqbyKORKeAmY2awUgFtRDvESpfz1KuuRQe0e4PWT9WC-kiIGKjASCjcZ06xpBnicrulJKlfZ86ZcpXcLZXpqJX7s72NtAO4MpKd5WWgJ5ISDjNENsxiRBKzTKIc9hEOJMZj2QNMmEMblRTOSybT1iCUjaazxYQRQ_SStDERAZrmOakF2lfNPsxzktVcpRK-i3IdTk2xcfSxwjUB9qWoPzcsJnRgCCqVLXOcgENvZyajrcIQ-dZukKsNQQp-tIk3EPP-fnAWzR2V03yAn_HA4B-XQytsTD_kWCIHME9g7M9pOfvwdnWN1oqxQ-UG0-uzdLBZEbeD3xjsacrDqhT1mUIEvqck5uVlfVV)

## Flujo de fabricacion

1. `Main` crea plantas con configuracion inicial.
2. `Planta.fabricar(color)` crea 4 llantas y 1 chasis.
3. `Planta.fabricar(color)` ensambla y retorna instancia `Carro`.

## Configuracion actual de ejemplo

| Planta | Tamano llanta | Tipo llanta | Peso chasis | Material | Colores |
|--------|----------------|-------------|-------------|----------|---------|
| 1      | 15.5           | ALTO_DESEMPEÑO | 1200.0  | ACERO    | VERDE, AZUL, BLANCO |
| 2      | 16.0           | NIEVE       | 1100.0      | ALUMINIO | ROJO, NEGRO, AMARILLO |
