# 💜 Finanzas de pibas

App para ordenar tus finanzas: registrás **gastos**, **ingresos** e **inversiones**,
todo queda guardado en **tu propia planilla de Google**, y la app te muestra un
**análisis mensual** (cuánto entró, cuánto salió, en qué gastaste y cuánta plata
hay en cada cuenta).

👉 La app: **https://jpaltuna.github.io/finanzas-de-pibas/**

Cada usuaria tiene su planilla propia: nadie ve los datos de nadie.
La app corre en tu celu/PC y le habla directo a tu planilla.

---

## Cómo empezar a usarla (una sola vez, ~10 minutos)

### 1. Creá tu planilla
1. Entrá a [sheets.google.com](https://sheets.google.com) con tu cuenta de Google.
2. Creá una planilla nueva y ponele de nombre **Finanzas de pibas** (o el que quieras).

### 2. Pegá el conector
1. En la planilla, andá al menú **Extensiones → Apps Script**.
2. Borrá el código de ejemplo que aparece.
3. Abrí el archivo [`apps-script/conector.gs`](apps-script/conector.gs) de este proyecto,
   copiá **todo** el contenido y pegalo ahí.
4. Guardá (ícono del disquete 💾).

### 3. Implementalo como aplicación web
1. Botón azul **Implementar → Nueva implementación**.
2. En el engranaje ⚙️ elegí tipo **Aplicación web**.
3. Configurá:
   - **Ejecutar como:** Yo
   - **Quién tiene acceso:** Cualquier usuario
4. Tocá **Implementar**. Google te va a pedir autorización: es TU propio script
   escribiendo en TU propia planilla, dale permiso con tu cuenta.
   (Si aparece "Google no verificó esta app": **Configuración avanzada → Ir a … (no seguro)**.
   Es normal, pasa con todos los scripts caseros.)
5. Copiá la **URL de la aplicación web** (termina en `/exec`).

### 4. Conectá la app
1. Abrí **https://jpaltuna.github.io/finanzas-de-pibas/** en el celu o la PC.
2. Pegá la URL que copiaste y tocá **Probar conexión y guardar**.
3. ¡Listo! Las pestañas de la planilla (GASTOS, INGRESOS, INVERSIONES, CONFIG)
   se crean solas la primera vez.

### 5. Instalala como app
- **Android (Chrome):** menú ⋮ → **Agregar a la pantalla principal** (o "Instalar app").
- **iPhone (Safari):** botón compartir → **Agregar a inicio**.
- **PC (Chrome/Edge):** ícono de instalar 📥 que aparece en la barra de direcciones.

---

## Personalizar categorías y cuentas

Todo desde la app: en los desplegables, la opción **＋ Nueva…** agrega una
categoría o cuenta; y en la pantalla de configuración (⚙ arriba a la derecha)
podés **sacar con la ✕** las que no uses. También podés editar directamente la
pestaña **CONFIG** de tu planilla (la app las toma al tocar ↻).

## Gastos fijos y variables

Al cargar un gasto elegís si es **Fijo** (aparece todos los meses sí o sí:
alquiler, expensas, suscripciones, monotributo…) o **Variable** (donde vos
decidís cuánto). El análisis mensual te muestra cuánto se va en cada uno.

## Deudas

En la pestaña **Deudas** anotás tanto lo que debés como lo que te deben,
con quién y de cuánto. Tocás una deuda para registrarle pagos: el saldo
baja solo y, cuando llega a cero, pasa a "Saldadas". Ojo: los pagos de
deuda no se anotan solos como gastos del mes (para no contar doble);
si querés que cuenten en el análisis, cargalos también como gasto.

## Análisis por mes o por semana

Arriba de todo en Análisis elegís **Por mes** o **Por semana**
(las semanas van de lunes a domingo).

## Presupuesto mensual

En la configuración (⚙) podés ponerle un **tope mensual** a cada categoría
de gastos. En Análisis, "Gastos por categoría" te compara lo real contra
ese tope (la barra se pone terracota si te pasaste). Abajo de la torta de
fijos vs variables está la **regla 50-30-20**: de tus ingresos, hasta 50%
a fijos, hasta 30% a variables y al menos 20% para ahorrar. Y la tarjeta
"Presupuesto y fondo de seguridad" promedia tus últimos 6 meses para
proyectar (ingreso estimado + fondo de seguridad de 6 meses de fijos).

## Inversiones en pesos o dólares, con seguimiento

Las inversiones se cargan en **US$ o en $** (toggle de moneda). La tarjeta
**"Tus inversiones"** junta las compras y ventas de cada inversión
(plataforma + activo) y, tocándola, le anotás **cuánto vale hoy** cada
tanto: la app te muestra la ganancia o pérdida contra lo invertido y
guarda el historial de valores para ver cómo se fue moviendo.
Si el activo es una cripto conocida (BTC, ETH, USDT…), alcanza con poner
**cuántos tokens tenés**: el precio se busca solo y el valor se calcula.

## Meses: tu cashflow personal

La pestaña **Meses** es un tablero con los meses como columnas (2 atrás,
el actual y 7 adelante, con scroll): lo que ya pasó con **montos reales**
(ingresos, fijos, variables, eventos, ahorro e inversión) y lo que viene
**proyectado** — las columnas teñidas se editan directo en los casilleros
(vienen precargadas con tus promedios). Abajo, **Balance** y **Acumulado**
mes a mes. Además podés anotar **eventos proyectados** (un viaje, un
retiro, turnos médicos): gastos o ingresos extra puntuales que se suman
a la proyección de su mes.

## Gráfico por activo (inversiones)

En Inversiones, elegí un activo y ves su historia en un gráfico:
**compras hacia arriba, ventas hacia abajo**, y una **línea con los
valores** que fuiste anotando. Si el activo está en varias plataformas,
hay filtro (Todas / cada una) y cada plataforma lleva su propia línea.

## Objetivos financieros

En Análisis está la tarjeta **Objetivos**: ahorro con nombre y meta,
en pesos o dólares, clasificado en corto plazo (1-2 años, ej. vacaciones),
mediano (ej. un terreno) y largo (ej. jubilación). Le registrás **aportes**
cuando apartás plata y ves la barra de progreso; con tu ritmo de ahorro
promedio, la app te estima cuándo llegás. El **fondo de seguridad**
(6 meses de gastos fijos) te lo sugiere como primer objetivo con la meta
ya calculada. Y la regla 50-30-20 pasa a medir el ahorro real: lo que
efectivamente aportaste a tus objetivos en el mes.

## Compras en cuotas y tarjeta de crédito

Al cargar un gasto, tocá **"¿Es en cuotas?"**: ponés el monto **total**
(con interés si lo tiene) y cuántas cuotas, y la app genera un gasto fijo
por mes desde la fecha que pusiste, con nota "cuota 1/3", "2/3"… Cada
cuota es un gasto normal (se corrige o borra sola) y las futuras se ven
venir en el cuadro "Categorías mes a mes" de la pestaña Meses.
Para la tarjeta de crédito: creá "Tarjeta" como medio de pago, y cargá
los gastos con la **fecha en que los vas a pagar** (la del resumen).

## ¿Y si cargo algo sin internet?

Queda guardado en el teléfono y se sube solo cuando vuelve la conexión
(o tocando "Reintentar ahora").

## Para actualizar el conector (si sale una versión nueva)

En Apps Script: pegá el código nuevo → guardar → **Implementar →
Administrar implementaciones** → lápiz ✏️ → Versión: **Nueva versión** →
**Implementar**. La URL `/exec` no cambia, no hay que tocar nada en la app.
