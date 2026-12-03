# Alquiler de Autos

Programa de consola en Java que modela una agencia de alquiler de autos con programación orientada a objetos.

## Qué hace

Desde un menú se puede:

1. Crear la agencia.
2. Crear un garaje.
3. Crear clientes, cada uno con un cliente que lo avala.
4. Crear automóviles y asignarlos al garaje.
5. Hacer una reserva con fechas de inicio y fin, precio total y litros de combustible.
6. Mostrar toda la información cargada.

## Clases

| Clase | Representa |
| --- | --- |
| `Agencia` | La agencia, con nombre y dirección |
| `Garaje` | Un garaje, con código y capacidad máxima de autos |
| `Automovil` | Un auto: matrícula, marca, modelo, color y garaje |
| `Cliente` | Un cliente: código, DNI, nombre, dirección, teléfono y avalador |
| `Reserva` | Una reserva: código, cliente, auto y precio total |
| `ReservaDetalle` | Fechas de la reserva y litros de combustible |
| `TrabajoProgramacion` | El menú principal |

## Cómo ejecutarlo

Requiere Java 17 o superior.

```bash
javac -encoding UTF-8 -d out trabajoprogramacion/*.java
java -cp out com.mycompany.trabajoprogramacion.TrabajoProgramacion
```

## Autor

Laureano Barnes · [Portfolio](https://laureanobarnes.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/laureano-barnes-592698253/)
