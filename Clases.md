# Clases

## Carro

```java
public class Carro {
    private String color;
    private Chasis chassis;
    private List<Llanta> llantas;
}
```

**Responsabilidad**: Representa un carro fabricado con sus componentes.

---

## Planta

```java
public class Planta {
    private float tamañoLlanta;
    private TipoLlanta tipoLlanta;
    private float pesoChasis;
    private MaterialChasis materialChasis;
    private ArrayList<String> colores;

    public Carro fabricar(String color);
}
```

**Responsabilidad**: Fabrica carros con configuración específica.

---

## Fabrica

```java
public class Fabrica {
    private List<Planta> plantas;
}
```

**Responsabilidad**:Gestiona múltiples plantas de fabricación.

---

## Chasis

```java
public class Chasis {
    private float peso;
    private MaterialChasis material;
}
```

**Responsabilidad**: Representa el chassis del carro.

---

## Llanta

```java
public class Llanta {
    private float tamaño;
    private TipoLlanta tipoLlanta;
}
```

**Responsabilidad**: Representa una llanta del carro.

---

## Enums

### TipoLlanta
- RADIAL
- ALTO_DESEMPEÑO
- NIEVE

### MaterialChasis
- ALUMINIO
- ACERO