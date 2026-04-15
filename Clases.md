# Clases

## Carro

```java
public class Carro {
    private String color;
    private Chasis chasis;
    private List<Llanta> llantas;
}
```

**Responsabilidad**: representar carro fabricado con color, chasis y llantas.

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

**Responsabilidad**: fabricar carros segun parametros de planta.

---

## Fabrica

```java
public class Fabrica {
    private List<Planta> plantas;
}
```

**Responsabilidad**: agrupar y gestionar plantas.

---

## Chasis

```java
public class Chasis {
    private float peso;
    private MaterialChasis material;
}
```

**Responsabilidad**: representar chasis del carro.

---

## Llanta

```java
public class Llanta {
    private float tamaño;
    private TipoLlanta tipoLlanta;
}
```

**Responsabilidad**: representar llanta del carro.

---

## Enums

### TipoLlanta
- RADIAL
- ALTO_DESEMPEÑO
- NIEVE

### MaterialChasis
- ALUMINIO
- ACERO
