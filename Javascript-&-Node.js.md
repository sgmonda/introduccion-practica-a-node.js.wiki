# Javascript

bla bla bla 

# Node.js

Node.js es un entorno de ejecución de Javascript **asíncrono y basado en eventos**, diseñado para construir aplicaciones en red escalables.

Rompe con el modelo tradicional de *threads* del sistema operativo, que es más complejo y no resulta eficiente para aplicaciones de red. En Node.js no existe el concepto de *dead-locking*, ya que no hay *locks*. Casi ninguna función en Node.js realiza directamente una labor de entrada/salida, por lo que un proceso de Node.js no se bloquea.

## Arquitectura de una aplicación Node.js

### Módulos simples

### Módulos complejos

```
- mymodule/
  - index.js
  - function1.js
  - function2.js
  - ...
  - modules/
    - index.js
    - subfunction1.js
    - subfunction2.js
    - ...
```

***

Enlaces de interés:

* [Tutoriales de MDN sobre Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)