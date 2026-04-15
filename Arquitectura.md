# Arquitectura

## Diagrama de Clases

```
Planta --> Carro
        ├── Chasis (contains)
        └── List<Llanta> (contains 4)

Fabrica --> List<Planta>
```

## Flujo de Fabricación

1. `Main` crea una `Planta` con configuración específica
2. `Planta.fabricar(color)` crea:
   - 4 instancias de `Llanta`
   - 1 instancia de `Chasis`
   - 1 instancia de `Carro`
3. Retorna el `Carro` creado

## Configuraciones de Planta

| Planta | Tamaño Llanta | Tipo Llanta | Peso Chasis | Material | Colores |
|--------|---------------|-------------|-------------|----------|---------|
| 1      | 15.5         | ALTO_DESEMPEÑO | 1200     | ACERO    | VERDE, AZUL, BLANCO |
| 2      | 16.0         | NIEVE       | 1100       | ALUMINIO | ROJO, NEGRO, AMARILLO |