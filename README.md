# Patrón de Diseño: Decorator (C++)

## 1. Introducción

El **patrón de diseño Decorator** permite **agregar funcionalidades a un objeto de forma dinámica sin modificar su clase original**.

En lugar de crear muchas clases derivadas para cada combinación posible de características, el patrón permite **envolver un objeto dentro de otro objeto que agrega comportamiento adicional**.

Este patrón se basa en el **Principio Abierto/Cerrado (Open/Closed Principle – OCP)**:

- **Abierto a extensión:** se pueden agregar nuevas funcionalidades.
- **Cerrado a modificación:** no se modifica el código existente.

---

## 2. Problema que resuelve el patrón

Supongamos un sistema para vender café donde existen varios ingredientes adicionales:

- Café simple  
- Café con leche  
- Café con chocolate  
- Café con leche y chocolate  
- Café con leche, chocolate y caramelo  
- etc.

Si usamos herencia tradicional tendríamos que crear muchas clases:

```
CafeSimple
CafeConLeche
CafeConChocolate
CafeConLecheYChocolate
CafeConLecheChocolateCaramelo
...
```

Esto genera **explosión de clases**.

El patrón **Decorator** permite construir las combinaciones **dinámicamente**.

---

## 3. Idea principal del patrón

El patrón consiste en **envolver objetos dentro de otros objetos** que agregan funcionalidad.

Ejemplo conceptual:

```
Chocolate
   ↓
Leche
   ↓
CafeSimple
```

Cada capa **agrega comportamiento adicional**.

---

## 4. Estructura del patrón Decorator

El patrón tiene cuatro componentes principales:

1. **Componente (Component)**
2. **Componente Concreto (Concrete Component)**
3. **Decorador Base (Decorator)**
4. **Decoradores Concretos (Concrete Decorators)**

---

# 5. Implementación en C++

## 5.1 Componente base

```cpp
class Bebida {
public:
    virtual string descripcion() const = 0;
    virtual double costo() const = 0;
    virtual ~Bebida() {}
};
```

Define la interfaz común para todas las bebidas.

---

## 5.2 Componente concreto

```cpp
class CafeSimple : public Bebida {
public:
    string descripcion() const override {
        return "Cafe simple";
    }

    double costo() const override {
        return 2.0;
    }
};
```

Este es el objeto base que se va a decorar.

---

## 5.3 Decorador base

```cpp
class DecoradorBebida : public Bebida {
protected:
    Bebida* bebida;

public:
    DecoradorBebida(Bebida* b) : bebida(b) {}

    virtual ~DecoradorBebida() {
        delete bebida;
    }
};
```

El decorador contiene una referencia a otra bebida.

---

## 5.4 Decorador concreto: Leche

```cpp
class Leche : public DecoradorBebida {
public:
    Leche(Bebida* b) : DecoradorBebida(b) {}

    string descripcion() const override {
        return bebida->descripcion() + " + leche";
    }

    double costo() const override {
        return bebida->costo() + 0.5;
    }
};
```

Agrega descripción y costo adicional.

---

## 5.5 Decorador concreto: Chocolate

```cpp
class Chocolate : public DecoradorBebida {
public:
    Chocolate(Bebida* b) : DecoradorBebida(b) {}

    string descripcion() const override {
        return bebida->descripcion() + " + chocolate";
    }

    double costo() const override {
        return bebida->costo() + 0.7;
    }
};
```

---

# 6. Uso del patrón en el programa principal

## Caso 1: Café simple

```cpp
Bebida* bebida1 = new CafeSimple();

cout << bebida1->descripcion() << endl;
cout << bebida1->costo() << endl;
```

Resultado esperado:

```
Cafe simple
2.0
```

---

## Caso 2: Café con leche

```cpp
Bebida* bebida2 = new Leche(new CafeSimple());
```

Estructura:

```
Leche
  ↓
CafeSimple
```

Resultado:

```
Cafe simple + leche
2.5
```

---

## Caso 3: Café con leche y chocolate

```cpp
Bebida* bebida3 = new Chocolate(new Leche(new CafeSimple()));
```

Estructura:

```
Chocolate
   ↓
Leche
   ↓
CafeSimple
```

Resultado:

```
Cafe simple + leche + chocolate
3.2
```

---

# 7. Encadenamiento de decoradores

Esta línea:

```cpp
Bebida* bebida3 = new Chocolate(new Leche(new CafeSimple()));
```

Se llama **encadenamiento de decoradores**.

Cada decorador envuelve el objeto anterior.

---

# 8. Ventajas del patrón

- Permite agregar funcionalidades sin modificar clases existentes  
- Cumple el **Principio Abierto/Cerrado**  
- Reduce la cantidad de clases  
- Permite combinaciones dinámicas  
- Favorece la composición sobre la herencia  

---

# 9. Desventajas

- Puede generar muchas clases pequeñas  
- La estructura del código puede volverse más compleja  

---

# 10. Resumen

El patrón **Decorator** permite añadir responsabilidades a objetos de manera dinámica mediante objetos que envuelven otros objetos.

Ejemplo conceptual:

```
Chocolate
   ↓
Leche
   ↓
CafeSimple
```

Cada capa agrega comportamiento al objeto original.

---

# 11. Idea clave

El patrón Decorator se basa en:

1. Implementar la misma interfaz  
2. Contener un objeto del mismo tipo  
3. Agregar comportamiento adicional  

---

# 12. Pregunta típica de examen

Explique cómo funciona el **patrón Decorator** utilizando el ejemplo de un sistema de bebidas donde se pueden agregar ingredientes como **leche y chocolate** a un **café simple**.

Incluya:

- La estructura del patrón  
- El rol del componente base  
- El rol de los decoradores  
- Un ejemplo de encadenamiento  