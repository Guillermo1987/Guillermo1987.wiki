# Cómo trabajo

Antes de dedicarme a esto dirigí las operaciones que ahora automatizo: cuatro años
y medio al frente de Revenue Operations en El Mercurio y una cartera de más de 400
cuentas B2B en Procter & Gamble, coordinando un equipo de más de 100 personas.

Por eso entiendo una facturación, una previsión de tesorería o un informe de
rotación como **procesos de negocio con responsables y excepciones**, no como
tablas que hay que rellenar. Es lo que separa una automatización que se usa de una
que se abandona a los tres meses.

---

## El stack

```mermaid
flowchart LR
    A((Guillermo Ubeda)) --> B[Datos y BI]
    A --> C[Visualización]
    A --> D[Cloud y DevOps]
    A --> E[IA y automatización]
    B --> B1[Python · SQL · Pandas · scikit-learn]
    C --> C1[Power BI · Tableau · React + Recharts]
    D --> D1[Firebase · GCP · VPS propio · Git]
    E --> E1[n8n · API de Claude · agentes a medida]
```

---

## Qué significa «terminado» en estos repositorios

No es que compile. Estas cuatro cosas se cumplen en los proyectos publicados, y
donde no se cumplen se dice en su ficha.

**1. Se descarga y funciona.** Es el criterio que ordena todo lo demás. Las tres
bibliotecas de Python tienen un trabajo de integración continua que instala la
*rueda* construida y la ejecuta **desde otro directorio, sin el código fuente al
lado**. Es el único que detecta un `py.typed` que falta o un punto de entrada roto,
y es exactamente la situación en la que se encuentra quien acaba de instalarla.

**2. Se comprueba contra un dato de fuera, no contra mi idea de lo que debería
salir.** En `pyverifactu-huella` son los tres vectores de prueba que publica la
AEAT, con sus cadenas de entrada de 199, 263 y 232 caracteres. En
`calendario-fiscal-es`, el art. 30.5 de la Ley 39/2015 y el calendario oficial. Una
prueba que solo compara el código consigo mismo no prueba nada.

**3. Falla ruidosamente antes que acertar casi siempre.** `calendario-fiscal-es` se
niega a extrapolar a un ejercicio cuyas reglas no se han verificado: lanza
`AnioNoVerificado` en vez de devolver una fecha verosímil. Una fecha equivocada con
aire de certeza cuesta un recargo; una excepción molesta hasta que se arregla.

**4. Lo que no hace, está dicho.** `facturae-es` genera el XML y **no firma**:
manejar una clave privada le corresponde al modelo de seguridad de quien lo use, y
una biblioteca de firma acabaría con la garantía de cero dependencias. Cada wiki
tiene una sección de alcance honesto que empieza por lo que el proyecto *no* hace.

---

## Cero dependencias, cuando se puede

Las tres bibliotecas de Python no importan nada fuera de la biblioteca estándar, y
el simulador de ingresos es JavaScript sin dependencias.

No es minimalismo por deporte: son componentes pensados para caer dentro del
software contable de otra persona, que ya tiene su ORM, su pila de XML y sus
opiniones sobre las versiones. Un componente que llega imponiendo restricciones de
versión no se adopta.

---

## Dónde está el detalle

Cada proyecto tiene su propia wiki con la arquitectura y las decisiones de diseño,
enlazadas desde el [[Home]] de esta. El código está abierto, con su historial y sus
fechas, en [github.com/mindset-code](https://github.com/mindset-code).
