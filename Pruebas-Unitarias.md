Esta es la página dedicada a la documentación, diseño, catálogo y ejecución de las **Pruebas Unitarias y de Seguridad** de nuestro proyecto **MotorFlow**.
<br>

## 1. Metodología y Arquitectura de Pruebas

Para garantizar la fiabilidad de la lógica de negocio, los cálculos contables y la seguridad de los distintos roles del taller, hemos implementado una suite completa de **33 pruebas unitarias automatizadas** ubicadas en:
* **Código ejecutable (Maven / JUnit 5):** `backend/src/test/java/com/taller/PruebasUnitariasTest.java`
* **Documentación y código de respaldo en el repositorio:** Carpeta [`Pruebas_unitarias/`](https://github.com/Alvaro1331/Proyecto-IS1/tree/main/Pruebas_unitarias) (`DOCUMENTO_CAMBIOS_Y_PRUEBAS.pdf` y `CODIGO_PRUEBAS_UNITARIAS.txt`).

### 1.1. Herramientas y Aislamiento (JUnit 5 + Mockito)
* **JUnit 5 (Jupiter API):** Framework principal para la estructuración y ejecución de los casos de prueba (`@Test`, `@DisplayName`) y verificación de resultados mediante aserciones.
* **Mockito (`mock`, `when`, `verify`):** Empleado para crear **dobles de prueba (Mocks)** de los repositorios JPA (`UsuarioRepository`, `ClienteRepository`, `ReparacionRepository`, `MaterialRepository`, `VehiculoRepository`, `NotificacionClienteRepository`). Esto permite evaluar cada servicio de forma **100% aislada en memoria RAM**, sin depender de que el servidor MySQL esté encendido ni alterar los datos reales del taller.
* **`ReflectionTestUtils` (Spring Test):** Utilizado para inyectar limpiamente los repositorios simulados en los servicios durante la fase de preparación de cada test.

### 1.2. El Patrón AAA (*Arrange - Act - Assert*)
Todas las pruebas del proyecto siguen de forma estricta el patrón estándar **AAA**:

| Fase del Patrón AAA | ¿Qué se hace en esta fase? | Ejemplo real en MotorFlow |
|---|---|---|
| **1. Arrange (Preparar)** | Se instancian las entidades o servicios, se configuran los *Mocks* de los repositorios y se preparan los datos de entrada o credenciales a evaluar. | `Usuario mecanico = new Usuario(..., Rol.MECANICO);`<br>`when(usuarioRepo.findById(2L)).thenReturn(Optional.of(mecanico));` |
| **2. Act (Actuar / Ejecutar)** | Se invoca el método concreto del modelo o servicio que se desea poner a prueba. | `reparacionService.crearReparacion(dto);` |
| **3. Assert (Afirmar / Verificar)** | Se comprueba con aserciones de JUnit 5 que el resultado devuelto o la excepción lanzada coincide exactamente con el comportamiento esperado. | `assertThrows(IllegalArgumentException.class, ...);`<br>`assertTrue(ex.getMessage().contains("no tiene permisos"));` |

<br>

### 1.3. Catálogo de Aserciones Utilizadas

| Aserción JUnit 5 / Mockito | Propósito en nuestras pruebas | Ejemplo de uso en `PruebasUnitariasTest` |
|---|---|---|
| `assertEquals(esperado, actual, delta)` | Comprueba la exactitud matemática al céntimo (facturas, IVA, presupuestos) o mensajes de error exactos. | `assertEquals(236.56, factura.getTotalFactura(), 0.001);` |
| `assertTrue(condicion)` | Verifica que una condición booleana o validación de negocio se cumple. | `assertTrue(presupuesto.estaCaducado());` |
| `assertFalse(condicion)` | Verifica que una condición booleana es falsa (ej. día no laborable, notificación no leída). | `assertFalse(notificacion.isLeida());` |
| `assertNotNull(objeto)` | Garantiza que un objeto, respuesta DTO o código generado no es nulo. | `assertNotNull(Reparacion.generarLocalizador());` |
| `assertThrows(Excepcion.class, lambda)` | Verifica que ante un dato inválido o acceso no autorizado el sistema bloquea la operación lanzando la excepción esperada. | `assertThrows(IllegalArgumentException.class, () -> materialService.actualizarStock(1L, -3));` |
| `verify(mock, times(n))` | Comprueba que el servicio interactuó con el repositorio el número exacto de veces esperado. | `verify(repoMock, times(1)).save(any(NotificacionCliente.class));` |

<br>

---

## 2. Catálogo Completo de las 33 Pruebas Unitarias Implementadas

Actualmente la suite cuenta con **33 pruebas unitarias (33/33 pasadas con 0 fallos y 0 errores)**, divididas en cuatro grandes bloques funcionales:

### Bloque A: Lógica Contable, Modelos y Validaciones Base (Pruebas 1 – 15)

| Nº | Clase y Método Probado | Objetivo y Comprobación de Negocio | Aserciones Principales |
|:---:|---|---|---|
| **1** | `Factura`<br>`recalcularImportes()` | Calcula con precisión materiales (100 €) y mano de obra (2h × 35 € = 70 €), aplicando margen (15% = 25,50 €), base imponible (195,50 €), IVA (21% = 41,06 €) y total (236,56 €). | `assertEquals(esperado, actual, 0.001)` |
| **2** | `Factura`<br>`recalcularImportes()` | Comprueba que cuando no hay materiales (coste 0 €), se calcula la factura únicamente sobre la mano de obra (1h = 35 € → Total 48,70 €) sin fallos matemáticos. | `assertEquals(0.0, costeMateriales)`<br>`assertEquals(48.70, totalFactura)` |
| **3** | `PresupuestoReparacion`<br>`recalcularTotales()` | Suma correctamente las líneas de un presupuesto desglosado, discriminando el subtotal de piezas (`PIEZA`: 50 €) respecto a la mano de obra (`MANO_OBRA`: 60 €) y calculando el total con margen e IVA (153,07 €). | `assertEquals(50.0, subtotalPiezas)`<br>`assertEquals(60.0, subtotalManoObra)`<br>`assertEquals(153.07, totalPresupuesto)` |
| **4** | `PresupuestoReparacion`<br>`estaCaducado()` | Verifica la lógica de vigencia temporal: fechas futuras (+5 días) devuelven no caducado y fechas pasadas (-1 día) devuelven caducado. | `assertFalse(estaCaducado())`<br>`assertTrue(estaCaducado())` |
| **5** | `Reparacion`<br>`generarLocalizador()` | Comprueba que el código localizador privado de seguimiento no es nulo y tiene una longitud exacta de 8 caracteres alfanuméricos. | `assertNotNull(localizador)`<br>`assertEquals(8, localizador.length())` |
| **6** | `Material`<br>`Constructor y Getters` | Valida la inicialización y consistencia de los datos de un repuesto del inventario (nombre, descripción, stock físico de 15 uds y precio unitario de 18,50 €). | `assertEquals("Filtro de aire", nombre)`<br>`assertEquals(15, stockDisponible)` |
| **7** | `UsuarioService`<br>`login()` | **Login exitoso de empleado:** Verifica que un trabajador con email y contraseña válidos inicia sesión y recibe su nombre, rol (`MECANICO`) y confirmación. | `assertNotNull(response)`<br>`assertEquals("MECANICO", response.getRol())` |
| **8** | `UsuarioService`<br>`login()` | **Contraseña incorrecta:** Verifica que si la contraseña introducida es errónea, se bloquea el acceso lanzando `IllegalArgumentException`. | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("Contraseña incorrecta.", msg)` |
| **9** | `Cliente`<br>`tieneCuenta()` | Distingue correctamente entre un cliente presencial sin cuenta web (solo nombre y teléfono) y un cliente registrado con credenciales (email y contraseña). | `assertFalse(clienteSinCuenta.tieneCuenta())`<br>`assertTrue(clienteConCuenta.tieneCuenta())` |
| **10** | `CitaPrevia`<br>`generarCodigoCita()` | Comprueba que el código identificativo de cita previa se genera con el prefijo oficial `CITA-` y una longitud exacta de 9 caracteres. | `assertNotNull(codigo)`<br>`assertTrue(codigo.startsWith("CITA-"))`<br>`assertEquals(9, codigo.length())` |
| **11** | `MaterialService`<br>`actualizarStock()` | **Protección frente a stock negativo:** Verifica que la lógica de almacén prohíbe fijar existencias negativas (-3) lanzando excepción con el mensaje exacto. | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("El stock no puede ser negativo.", msg)` |
| **12** | `ClienteService`<br>`registrarCliente()` | **Control de emails duplicados:** Rechaza el registro de un nuevo cliente si su correo electrónico ya figura dado de alta en la base de datos. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("Ya existe una cuenta"))` |
| **13** | `Reparacion`<br>`Constructor con estimación` | Verifica que el estado inicial de una orden de trabajo es `PENDIENTE` y calcula automáticamente la fecha estimada de fin sumando los días previstos a la fecha de entrada. | `assertEquals(EstadoReparacion.PENDIENTE, estado)`<br>`assertEquals(LocalDate.now().plusDays(5), fechaFin)` |
| **14** | `Vehiculo`<br>`Constructor y relación` | Verifica la vinculación y la integridad referencial entre un `Vehiculo` (matrícula, marca, modelo, año) y su `Cliente` propietario. | `assertNotNull(vehiculo.getCliente())`<br>`assertEquals("Ana Martínez", nombreCliente)` |
| **15** | `ConfiguracionTaller`<br>`Valores por defecto` | Comprueba la consistencia de los parámetros base del taller: 15% de margen comercial, 35 €/h de mano de obra y 2.000 € de fondo inicial de caja. | `assertEquals(15.0, margen)`<br>`assertEquals(35.0, precioHora)`<br>`assertEquals(2000.0, fondoInicial)` |

<br>

### Bloque B: Pruebas de Seguridad y Control de Acceso Basado en Roles – RBAC (Pruebas 16 – 20)

| Nº | Clase y Método Probado | Objetivo de Seguridad Auditado | Aserciones Principales |
|:---:|---|---|---|
| **16** | `UsuarioService`<br>`login()` | **Seguridad en Autenticación:** Rechazo inmediato de intentos de inicio de sesión con correos inexistentes en el sistema (`atacante@externo.com`). | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("Usuario no encontrado"))` |
| **17** | `ReparacionService`<br>`crearReparacion()` | **Seguridad RBAC (Mínimo Privilegio):** Bloqueo estricto de apertura de órdenes de reparación a usuarios sin rol de recepción (ej. un `MECANICO` intentando abrir una orden). | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("no tiene permisos de recepcionista"))` |
| **18** | `ReparacionService`<br>`asignarMecanico()` | **Seguridad RBAC (Cualificación Técnica):** Impide asignar la reparación técnica de un vehículo a un usuario que no posea el rol de `MECANICO` (ej. un recepcionista). | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("no tiene rol de mecánico"))` |
| **19** | `ClienteService`<br>`loginCliente()` | **Protección de Cuentas Presenciales:** Impide el inicio de sesión web sobre fichas de clientes creadas presencialmente en recepción que aún no han configurado credenciales. | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("Este cliente no tiene cuenta. Regístrate primero.", msg)` |
| **20** | `RecuperacionPasswordService`<br>`verificarCodigo()` | **Flujo Antifraude en Recuperación:** Rechaza la validación de códigos de 6 dígitos si no existe una solicitud activa previa para ese correo, mitigando ataques de fuerza bruta. | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("No hay ninguna solicitud de recuperación activa para este correo.", msg)` |

<br>

### Bloque C: Sistema de Notificaciones a Clientes (Pruebas 21 – 22)

| Nº | Clase y Método Probado | Objetivo y Comprobación Funcional | Aserciones Principales |
|:---:|---|---|---|
| **21** | `NotificacionCliente`<br>`Constructor y setLeida()` | Verifica que toda notificación nace con su tipo (`LISTO_PARA_RECOGER`), título, mensaje y en estado **no leída** (`false`), cambiando a `true` al marcarla como leída. | `assertFalse(notificacion.isLeida())`<br>`assertTrue(notificacion.isLeida())` |
| **22** | `NotificacionService`<br>`crearYProcesarNotificacion()` | Comprueba mediante *Mocks* que el servicio construye y persiste correctamente la notificación en `NotificacionClienteRepository` invocando `save()` exactamente una vez. | `assertEquals(101L, resultado.getId())`<br>`verify(repoMock, times(1)).save(...)` |

<br>

### Bloque D: Vehículos, Calendario de Citas, Stock y Máquina de Estados (Pruebas 23 – 33)

| Nº | Clase y Método Probado | Objetivo y Regla de Negocio Verificada | Aserciones Principales |
|:---:|---|---|---|
| **23** | `VehiculoService`<br>`registrarVehiculo()` | **Validación de matrícula vacía:** Verifica que el alta de un vehículo se bloquea si la matrícula está vacía o compuesta solo por espacios en blanco. | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("La matrícula no puede estar vacía.", msg)` |
| **24** | `VehiculoService`<br>`registrarVehiculo()` | **Control de matrícula duplicada:** Verifica que el sistema rechaza dar de alta un vehículo cuya matrícula (`1234ABC`) ya existe en la base de datos. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("Ya existe un vehículo con la matrícula"))` |
| **25** | `VehiculoService`<br>`registrarVehiculo()` | **Validación de año del vehículo:** Rechaza el registro de vehículos con años ilógicos o anteriores a 1900 (ej. año `1850`). | `assertThrows(IllegalArgumentException.class)`<br>`assertEquals("El año del vehículo debe ser válido y posterior a 1900.", msg)` |
| **26** | `CitaPreviaService`<br>`esFinDeSemana()` | **Detección de fines de semana:** Comprueba que el calendario identifica correctamente sábados y domingos como inhábiles y el lunes como día entre semana. | `assertTrue(esFinDeSemana(sabado))`<br>`assertTrue(esFinDeSemana(domingo))`<br>`assertFalse(esFinDeSemana(lunes))` |
| **27** | `CitaPreviaService`<br>`esFestivo()` | **Detección de festivos nacionales:** Verifica que fechas festivas oficiales (1 de enero, 6 de diciembre, 25 de diciembre) se reconocen como festivos frente a días laborables ordinarios. | `assertTrue(esFestivo(anoNuevo))`<br>`assertTrue(esFestivo(navidad))`<br>`assertFalse(esFestivo(diaLaboral))` |
| **28** | `CitaPreviaService`<br>`esDiaLaborable()` | **Validación combinada de día laborable:** Comprueba que `esDiaLaborable()` solo devuelve `true` cuando la fecha no es ni fin de semana ni festivo nacional. | `assertTrue(esDiaLaborable(martes))`<br>`assertFalse(esDiaLaborable(navidad))`<br>`assertFalse(esDiaLaborable(domingo))` |
| **29** | `MaterialService`<br>`usarMaterialEnReparacion()` | **Rechazo por stock insuficiente:** Verifica que si un mecánico intenta gastar más piezas (5 uds) de las que quedan en almacén (2 uds), se bloquea el descuento lanzando excepción. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("Stock insuficiente"))` |
| **30** | `MaterialService`<br>`usarMaterialEnReparacion()` | **Bloqueo sin presupuesto aceptado:** Verifica que el mecánico no puede consumir repuestos del almacén mientras el presupuesto de la avería no haya sido `ACEPTADO` por el cliente. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("Operación bloqueada"))` |
| **31** | `ReparacionService`<br>`actualizarEstado()` | **Máquina de estados (Salto ilegal):** Impide pasar una reparación directamente de `EN_PROCESO` a `ENTREGADA` sin pasar antes por `FINALIZADA` y `CONFIRMADA`. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("No se puede entregar el vehículo directamente desde EN_PROCESO"))` |
| **32** | `ReparacionService`<br>`actualizarEstado()` | **Máquina de estados (Cierre inmutable):** Verifica que una reparación ya `ENTREGADA` queda bloqueada y no permite reabrirse ni cambiar a ningún otro estado. | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("ya está ENTREGADA"))` |
| **33** | `ReparacionService`<br>`actualizarEstado()` | **Máquina de estados (Flujo unidireccional):** Impide retroceder en el flujo de estados (ej. intentar volver de `FINALIZADA` a `PENDIENTE`). | `assertThrows(IllegalArgumentException.class)`<br>`assertTrue(msg.contains("No se puede cambiar de"))` |

<br>

---

## 3. Cómo Ejecutar las Pruebas Unitarias

### Opción A: Desde IntelliJ IDEA
1. En el árbol lateral del proyecto, desplegar la ruta: `backend > src > test > java > com.taller`.
2. Hacer clic derecho sobre el archivo **`PruebasUnitariasTest.java`**.
3. Seleccionar **Run 'PruebasUnitariasTest'** (o pulsar `Mayús + F10`).
4. En el panel inferior aparecerán las **33 pruebas en verde** (100% pasadas).

### Opción B: Por consola con Maven
Situándose en la carpeta `backend/`, ejecutar el siguiente comando en PowerShell:

```powershell
.\apache-maven-3.9.6\bin\mvn.cmd test -Dtest=PruebasUnitariasTest
```

Resultado de la ejecución:
```text
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.taller.PruebasUnitariasTest
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0 -- in com.taller.PruebasUnitariasTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

<br>

---

## 4. Código Fuente Completo (`PruebasUnitariasTest.java`)

<details>
<summary><strong>📂 Haz clic aquí para desplegar el código fuente completo de las 33 pruebas unitarias (JUnit 5 + Mockito)</strong></summary>

```java
package com.taller;

import com.taller.dtos.ReparacionRequestDTO;
import com.taller.dtos.UsuarioResponseDTO;
import com.taller.dtos.VehiculoRequestDTO;
import com.taller.models.*;
import com.taller.repositories.ClienteRepository;
import com.taller.repositories.MaterialRepository;
import com.taller.repositories.NotificacionClienteRepository;
import com.taller.repositories.ReparacionRepository;
import com.taller.repositories.ReparacionMaterialRepository;
import com.taller.repositories.UsuarioRepository;
import com.taller.repositories.VehiculoRepository;
import com.taller.services.*;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.test.util.ReflectionTestUtils;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/**
 * ============================================================================
 * PRUEBAS UNITARIAS DEL SISTEMA MOTORFLOW
 * ============================================================================
 * Este archivo contiene pruebas unitarias implementadas con JUnit 5 para
 * verificar el comportamiento de los métodos y clases clave del sistema.
 */
public class PruebasUnitariasTest {

    /**
     * PRUEBA 1:
     * Verifica que el método recalcularImportes() de la clase Factura calcula
     * correctamente el desglose económico (mano de obra, margen de taller,
     * base imponible, IVA y total final).
     */
    @Test
    @DisplayName("Prueba 1: Cálculo del desglose e importe total de una Factura")
    void test1_CalcularTotalFacturaConMaterialesYManoDeObra() {
        // 1. Inicializar
        Factura factura = new Factura();
        double costeMateriales = 100.00;
        double horasManoObra = 2.0;
        double precioHora = 35.00;       // 2h * 35€ = 70.00 €
        double porcentajeMargen = 15.0;  // 15% de (100 + 70) = 25.50 €
        double porcentajeIva = 21.0;     // 21% de 195.50 = 41.06 €

        // 2. Ejecutar método
        factura.recalcularImportes(costeMateriales, horasManoObra, precioHora, porcentajeMargen, porcentajeIva);

        // 3. Verificar resultados
        assertEquals(70.00, factura.getSubtotalManoObra(), 0.001, "Mano de obra debe ser 70.00 €");
        assertEquals(170.00, factura.getSubtotalBase(), 0.001, "Subtotal base debe ser 170.00 €");
        assertEquals(25.50, factura.getImporteMargen(), 0.001, "Margen (15%) debe ser 25.50 €");
        assertEquals(195.50, factura.getBaseImponible(), 0.001, "Base imponible debe ser 195.50 €");
        assertEquals(41.06, factura.getImporteIva(), 0.001, "IVA (21%) debe ser 41.06 €");
        assertEquals(236.56, factura.getTotalFactura(), 0.001, "Total factura debe ser 236.56 €");
    }

    /**
     * PRUEBA 2:
     * Verifica el cálculo de una factura cuando el coste de materiales es 0.0 €
     * (solo mano de obra), asegurando que los cálculos no fallen y reflejen el importe correcto.
     */
    @Test
    @DisplayName("Prueba 2: Cálculo de Factura únicamente con Mano de Obra (sin materiales)")
    void test2_CalcularFacturaSinMateriales() {
        Factura factura = new Factura();

        // 1 hora de mano de obra a 35€/h, sin piezas gastadas
        factura.recalcularImportes(0.0, 1.0, 35.0, 15.0, 21.0);

        assertEquals(0.0, factura.getCosteMateriales(), 0.001);
        assertEquals(35.0, factura.getSubtotalBase(), 0.001);
        assertEquals(5.25, factura.getImporteMargen(), 0.001);
        assertEquals(40.25, factura.getBaseImponible(), 0.001);
        assertEquals(8.45, factura.getImporteIva(), 0.001);
        assertEquals(48.70, factura.getTotalFactura(), 0.001);
    }

    /**
     * PRUEBA 3:
     * Verifica que el método recalcularTotales() de la clase PresupuestoReparacion
     * suma correctamente las líneas agregadas (piezas y mano de obra) y calcula el total.
     */
    @Test
    @DisplayName("Prueba 3: Cálculo y suma de subtotales en un Presupuesto de Reparación")
    void test3_RecalcularTotalesPresupuesto() {
        PresupuestoReparacion presupuesto = new PresupuestoReparacion(
                "PRE-2026-001", null, "Cambio de pastillas y líquido",
                LocalDate.now().plusDays(15), 15.0, 21.0
        );

        // Añadimos línea de pieza: 2 unidades a 25.00 € = 50.00 €
        LineaPresupuesto lPieza = new LineaPresupuesto(presupuesto, "PIEZA", "Pastillas de freno", 2.0, 25.0, 1L);
        // Añadimos línea de mano de obra: 1.5 horas a 40.00 € = 60.00 €
        LineaPresupuesto lManoObra = new LineaPresupuesto(presupuesto, "MANO_OBRA", "Mano de obra", 1.5, 40.0, null);

        presupuesto.getLineas().add(lPieza);
        presupuesto.getLineas().add(lManoObra);

        presupuesto.recalcularTotales();

        assertEquals(50.00, presupuesto.getSubtotalPiezas(), 0.001);
        assertEquals(60.00, presupuesto.getSubtotalManoObra(), 0.001);
        assertEquals(110.00, presupuesto.getSubtotalBase(), 0.001);
        assertEquals(153.07, presupuesto.getTotalPresupuesto(), 0.001);
    }

    /**
     * PRUEBA 4:
     * Verifica el método estaCaducado() de la clase PresupuestoReparacion
     * para asegurar que detecta cuándo un presupuesto ha superado su fecha de validez.
     */
    @Test
    @DisplayName("Prueba 4: Verificación del estado de caducidad de un Presupuesto")
    void test4_VerificarCaducidadPresupuesto() {
        PresupuestoReparacion presupuesto = new PresupuestoReparacion();
        presupuesto.setEstado("PENDIENTE_ACEPTACION");

        // Caso 1: Fecha de validez dentro de 5 días -> No debe estar caducado
        presupuesto.setFechaValidez(LocalDate.now().plusDays(5));
        assertFalse(presupuesto.estaCaducado(), "Un presupuesto con fecha futura no debe estar caducado");

        // Caso 2: Fecha de validez de ayer -> Sí debe estar caducado
        presupuesto.setFechaValidez(LocalDate.now().minusDays(1));
        assertTrue(presupuesto.estaCaducado(), "Un presupuesto cuya fecha ya pasó debe estar caducado");
    }

    /**
     * PRUEBA 5:
     * Verifica que el método estático generarLocalizador() de la clase Reparacion
     * genera un código no nulo y con una longitud exacta de 8 caracteres.
     */
    @Test
    @DisplayName("Prueba 5: Generación del código localizador de una Reparación")
    void test5_GenerarLocalizadorReparacion() {
        String localizador = Reparacion.generarLocalizador();

        assertNotNull(localizador, "El localizador no debe ser nulo");
        assertEquals(8, localizador.length(), "El localizador debe tener exactamente 8 caracteres");
    }

    /**
     * PRUEBA 6:
     * Verifica la correcta inicialización de los atributos de un Material del inventario
     * (nombre, descripción, stock disponible y precio unitario).
     */
    @Test
    @DisplayName("Prueba 6: Inicialización y consistencia de datos de un Material")
    void test6_InicializacionMaterialInventario() {
        Material material = new Material("Filtro de aire", "Filtro para motor 1.6", 15, 18.50);

        assertEquals("Filtro de aire", material.getNombre());
        assertEquals("Filtro para motor 1.6", material.getDescripcion());
        assertEquals(15, material.getStockDisponible());
        assertEquals(18.50, material.getPrecioUnitario(), 0.001);
    }

    /**
     * PRUEBA 7:
     * Verifica que el inicio de sesión de un empleado (UsuarioService.login)
     * autentica con éxito cuando el email y la contraseña coinciden.
     */
    @Test
    @DisplayName("Prueba 7: Inicio de sesión exitoso de un empleado con credenciales válidas")
    void test7_LoginExitosoEmpleado() {
        UsuarioRepository usuarioRepository = mock(UsuarioRepository.class);
        UsuarioService usuarioService = new UsuarioService();
        ReflectionTestUtils.setField(usuarioService, "usuarioRepository", usuarioRepository);

        Usuario empleado = new Usuario("Pedro Ruiz", "pedro@taller.com", "pedro123", "600000003", Rol.MECANICO);
        when(usuarioRepository.findByEmail("pedro@taller.com")).thenReturn(Optional.of(empleado));

        UsuarioResponseDTO response = usuarioService.login("pedro@taller.com", "pedro123");

        assertNotNull(response, "La respuesta de login no debe ser nula");
        assertEquals("Pedro Ruiz", response.getNombre());
        assertEquals("MECANICO", response.getRol());
        assertTrue(response.getMensaje().contains("Login correcto"), "El mensaje debe confirmar el login correcto");
    }

    /**
     * PRUEBA 8:
     * Verifica que el inicio de sesión falla y lanza IllegalArgumentException
     * cuando la contraseña introducida por el usuario es incorrecta.
     */
    @Test
    @DisplayName("Prueba 8: Rechazo de inicio de sesión ante contraseña incorrecta")
    void test8_LoginContrasenaIncorrecta() {
        UsuarioRepository usuarioRepository = mock(UsuarioRepository.class);
        UsuarioService usuarioService = new UsuarioService();
        ReflectionTestUtils.setField(usuarioService, "usuarioRepository", usuarioRepository);

        Usuario empleado = new Usuario("Antonio", "admin@taller.com", "admin123", "600000001", Rol.ADMIN);
        when(usuarioRepository.findByEmail("admin@taller.com")).thenReturn(Optional.of(empleado));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            usuarioService.login("admin@taller.com", "passwordErronea");
        });

        assertEquals("Contraseña incorrecta.", ex.getMessage());
    }

    /**
     * PRUEBA 9:
     * Verifica que el método tieneCuenta() de la clase Cliente distingue correctamente
     * entre un cliente con credenciales de login (email y password) y uno sin cuenta registrada.
     */
    @Test
    @DisplayName("Prueba 9: Validación de clientes con cuenta de acceso vs clientes sin cuenta")
    void test9_ClienteTieneCuentaOno() {
        // Caso 1: Cliente sin cuenta (solo registrado al dejar el vehículo en recepción)
        Cliente clienteSinCuenta = new Cliente("Marta Gómez", "655555555");
        assertFalse(clienteSinCuenta.tieneCuenta(), "Un cliente sin email ni contraseña no debe tener cuenta de acceso");

        // Caso 2: Cliente con cuenta completa para iniciar sesión
        Cliente clienteConCuenta = new Cliente("Juan Pérez", "611111111", "juan@email.com", "juan123");
        assertTrue(clienteConCuenta.tieneCuenta(), "Un cliente con email y contraseña debe tener cuenta de acceso válida");
    }

    /**
     * PRUEBA 10:
     * Verifica que el método estático generarCodigoCita() de la clase CitaPrevia
     * genera un código no nulo con el prefijo "CITA-" y una longitud total de 9 caracteres.
     */
    @Test
    @DisplayName("Prueba 10: Generación del código identificativo de Cita Previa")
    void test10_GenerarCodigoCitaPrevia() {
        String codigo = CitaPrevia.generarCodigoCita();

        assertNotNull(codigo, "El código de cita no debe ser nulo");
        assertTrue(codigo.startsWith("CITA-"), "El código debe comenzar con el prefijo 'CITA-'");
        assertEquals(9, codigo.length(), "El código de cita debe tener exactamente 9 caracteres (CITA- + 4 alfanuméricos)");
    }

    /**
     * PRUEBA 11:
     * Verifica que el método actualizarStock de MaterialService valida que el stock no sea
     * negativo, lanzando IllegalArgumentException si se introduce un valor menor que cero.
     */
    @Test
    @DisplayName("Prueba 11: Rechazo de actualización con stock negativo en MaterialService")
    void test11_ActualizarStockNegativoLanzaExcepcion() {
        MaterialRepository materialRepo = mock(MaterialRepository.class);
        MaterialService materialService = new MaterialService();
        ReflectionTestUtils.setField(materialService, "materialRepository", materialRepo);

        Material material = new Material("Batería 12V 70Ah", "Batería de arranque", 5, 85.0);
        when(materialRepo.findById(1L)).thenReturn(Optional.of(material));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            materialService.actualizarStock(1L, -3);
        });

        assertEquals("El stock no puede ser negativo.", ex.getMessage());
    }

    /**
     * PRUEBA 12:
     * Verifica que el registro de un nuevo cliente en ClienteService falla
     * si el correo electrónico ya se encuentra registrado en el sistema.
     */
    @Test
    @DisplayName("Prueba 12: Rechazo de registro de cliente con email duplicado")
    void test12_RegistroClienteEmailDuplicado() {
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        ClienteService clienteService = new ClienteService();
        ReflectionTestUtils.setField(clienteService, "clienteRepository", clienteRepo);

        Cliente clienteExistente = new Cliente("Carlos López", "622222222", "carlos@email.com", "pass123");
        when(clienteRepo.findByEmail("carlos@email.com")).thenReturn(Optional.of(clienteExistente));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            clienteService.registrarCliente("Carlos López", "622222222", "carlos@email.com", "nuevaPass");
        });

        assertTrue(ex.getMessage().contains("Ya existe una cuenta con el correo"), "Debe indicar que el email ya está en uso");
    }

    /**
     * PRUEBA 13:
     * Verifica que al crear una Reparación con días estimados definidos,
     * el estado inicial es PENDIENTE y la fecha estimada de fin se calcula
     * automáticamente sumando dichos días a la fecha de entrada actual.
     */
    @Test
    @DisplayName("Prueba 13: Inicialización y cálculo de fecha estimada en Reparación")
    void test13_InicializacionReparacionYFechaEstimadaFin() {
        Vehiculo vehiculo = new Vehiculo("1234-XYZ", "Toyota", "Corolla", 2020, null);
        Usuario recepcionista = new Usuario("Laura", "laura@taller.com", "laura123", "600000002", Rol.RECEPCIONISTA);

        Reparacion reparacion = new Reparacion(vehiculo, recepcionista, "Revisión 50.000 km", 250.0, 5);

        assertEquals(EstadoReparacion.PENDIENTE, reparacion.getEstado(), "El estado inicial debe ser PENDIENTE");
        assertEquals(250.0, reparacion.getPresupuesto(), 0.001, "El presupuesto estimado inicial debe ser 250.0 €");
        assertEquals(5, reparacion.getDiasEstimados(), "Los días estimados deben ser 5");
        assertEquals(LocalDate.now().plusDays(5), reparacion.getFechaEstimadaFin(), "La fecha estimada de fin debe ser hoy + 5 días");
    }

    /**
     * PRUEBA 14:
     * Verifica la correcta vinculación e integridad de datos entre un Vehículo
     * y su Cliente propietario registrado en el sistema.
     */
    @Test
    @DisplayName("Prueba 14: Vinculación e integridad de Vehículo con su Cliente propietario")
    void test14_VinculacionVehiculoCliente() {
        Cliente cliente = new Cliente("Ana Martínez", "644444444", "ana@email.com", "ana123");
        Vehiculo vehiculo = new Vehiculo("5678-BBB", "Ford", "Focus", 2018, cliente);

        assertNotNull(vehiculo.getCliente(), "El vehículo debe tener un cliente asignado");
        assertEquals("Ana Martínez", vehiculo.getCliente().getNombre());
        assertEquals("5678-BBB", vehiculo.getMatricula());
        assertEquals("Ford", vehiculo.getMarca());
        assertEquals("Focus", vehiculo.getModelo());
        assertEquals(2018, vehiculo.getAno());
    }

    /**
     * PRUEBA 15:
     * Verifica los valores de configuración por defecto del Singleton de Configuración del Taller
     * (margen de beneficio 15%, tarifa de mano de obra 35€/h y fondo inicial de tesorería de 2000€).
     */
    @Test
    @DisplayName("Prueba 15: Verificación de valores por defecto de la Configuración del Taller")
    void test15_ValoresPorDefectoConfiguracionTaller() {
        ConfiguracionTaller config = new ConfiguracionTaller();

        assertEquals(15.0, config.getMargenBeneficioPorcentaje(), 0.001, "El margen por defecto debe ser 15%");
        assertEquals(35.0, config.getPrecioHoraManoObra(), 0.001, "El precio de mano de obra debe ser 35.0 €/h");
        assertEquals(2000.0, config.getFondoInicial(), 0.001, "El fondo inicial de tesorería debe ser 2000.0 €");
    }

    /**
     * PRUEBA 16 (SEGURIDAD - AUTENTICACIÓN):
     * Verifica que el intento de inicio de sesión con un usuario que no existe en el sistema
     * es rechazado inmediatamente con una excepción de seguridad (IllegalArgumentException),
     * impidiendo el acceso a cuentas inexistentes.
     */
    @Test
    @DisplayName("Prueba 16: Seguridad - Rechazo de autenticación para usuario inexistente")
    void test16_Seguridad_LoginUsuarioInexistenteRechazado() {
        UsuarioRepository usuarioRepo = mock(UsuarioRepository.class);
        UsuarioService usuarioService = new UsuarioService();
        ReflectionTestUtils.setField(usuarioService, "usuarioRepository", usuarioRepo);

        when(usuarioRepo.findByEmail("atacante@externo.com")).thenReturn(Optional.empty());

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            usuarioService.login("atacante@externo.com", "clave1234");
        });

        assertTrue(ex.getMessage().contains("Usuario no encontrado"), "El sistema debe rechazar el login de emails inexistentes");
    }

    /**
     * PRUEBA 17 (SEGURIDAD - CONTROL DE ACCESO BASADO EN ROLES / RBAC):
     * Verifica que un usuario sin rol de RECEPCIONISTA ni ADMIN (por ejemplo, un MECANICO)
     * no puede crear ni abrir órdenes de reparación en el sistema, haciendo cumplir el principio
     * de mínimo privilegio.
     */
    @Test
    @DisplayName("Prueba 17: Seguridad (RBAC) - Bloqueo de creación de reparación a roles no autorizados")
    void test17_Seguridad_CrearReparacionDenegadaParaRolesSinPermiso() {
        VehiculoRepository vehiculoRepo = mock(VehiculoRepository.class);
        UsuarioRepository usuarioRepo = mock(UsuarioRepository.class);
        ReparacionService reparacionService = new ReparacionService();
        ReflectionTestUtils.setField(reparacionService, "vehiculoRepository", vehiculoRepo);
        ReflectionTestUtils.setField(reparacionService, "usuarioRepository", usuarioRepo);

        Vehiculo vehiculo = new Vehiculo("9999-ZZZ", "Seat", "León", 2021, null);
        when(vehiculoRepo.findById(1L)).thenReturn(Optional.of(vehiculo));

        // Un mecánico intenta ejecutar la acción administrativa de recepción
        Usuario mecanico = new Usuario("Pedro Mecanico", "pedro@taller.com", "pass", "600000003", Rol.MECANICO);
        when(usuarioRepo.findById(2L)).thenReturn(Optional.of(mecanico));

        ReparacionRequestDTO dto = new ReparacionRequestDTO();
        dto.setVehiculoId(1L);
        dto.setRecepcionistaId(2L);

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            reparacionService.crearReparacion(dto);
        });

        assertTrue(ex.getMessage().contains("no tiene permisos de recepcionista"), "Debe impedir que roles ajenos a recepción creen reparaciones");
    }

    /**
     * PRUEBA 18 (SEGURIDAD - CONTROL DE ACCESO BASADO EN ROLES / RBAC):
     * Verifica que el sistema impide asignar tareas de taller a un usuario que no tiene
     * el rol de MECANICO o ADMIN (por ejemplo, asignar el coche a un recepcionista).
     */
    @Test
    @DisplayName("Prueba 18: Seguridad (RBAC) - Bloqueo de asignación técnica a usuarios sin rol mecánico")
    void test18_Seguridad_AsignacionMecanicoDenegadaARolesInadecuados() {
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        UsuarioRepository usuarioRepo = mock(UsuarioRepository.class);
        ReparacionService reparacionService = new ReparacionService();
        ReflectionTestUtils.setField(reparacionService, "reparacionRepository", reparacionRepo);
        ReflectionTestUtils.setField(reparacionService, "usuarioRepository", usuarioRepo);

        Reparacion reparacion = new Reparacion();
        when(reparacionRepo.findById(5L)).thenReturn(Optional.of(reparacion));

        // Recepcionista intentando ser asignado como operario técnico
        Usuario recepcionista = new Usuario("Laura Recepcion", "laura@taller.com", "pass", "600000002", Rol.RECEPCIONISTA);
        when(usuarioRepo.findById(8L)).thenReturn(Optional.of(recepcionista));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            reparacionService.asignarMecanico(5L, 8L);
        });

        assertTrue(ex.getMessage().contains("no tiene rol de mecánico"), "Debe impedir que empleados sin cualificación técnica asuman reparaciones");
    }

    /**
     * PRUEBA 19 (SEGURIDAD - PROTECCIÓN DE CUENTAS):
     * Verifica que un cliente registrado de forma presencial en el taller físico (que solo tiene
     * nombre y teléfono, pero carece de credenciales de acceso) no puede iniciar sesión por la web,
     * protegiendo el sistema contra accesos no autorizados a fichas sin cuenta.
     */
    @Test
    @DisplayName("Prueba 19: Seguridad - Bloqueo de inicio de sesión a clientes sin credenciales registradas")
    void test19_Seguridad_LoginDenegadoAClientesSinCuentaWeb() {
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        ClienteService clienteService = new ClienteService();
        ReflectionTestUtils.setField(clienteService, "clienteRepository", clienteRepo);

        // Cliente presencial que no se ha registrado en la plataforma
        Cliente clienteSinCuenta = new Cliente("Cliente Presencial", "688112233");
        when(clienteRepo.findByTelefono("688112233")).thenReturn(Optional.of(clienteSinCuenta));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            clienteService.loginCliente("688112233", "passwordIntento");
        });

        assertEquals("Este cliente no tiene cuenta. Regístrate primero.", ex.getMessage());
    }

    /**
     * PRUEBA 20 (SEGURIDAD - FLUJO ANTIFRAUDE EN RECUPERACIÓN DE CONTRASEÑA):
     * Verifica que el servicio de recuperación de credenciales rechaza intentos de verificación
     * de códigos si no existe una solicitud legítima previa en memoria para dicho correo,
     * impidiendo ataques de fuerza bruta o inyecciones de código.
     */
    @Test
    @DisplayName("Prueba 20: Seguridad - Rechazo de verificación de código sin solicitud previa activa")
    void test20_Seguridad_RechazoCodigoRecuperacionSinSolicitudPrevia() {
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        RecuperacionPasswordService recService = new RecuperacionPasswordService();
        ReflectionTestUtils.setField(recService, "clienteRepository", clienteRepo);

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            recService.verificarCodigo("victima@email.com", "123456");
        });

        assertEquals("No hay ninguna solicitud de recuperación activa para este correo.", ex.getMessage());
    }

    /**
     * PRUEBA 21:
     * Verifica la creación de una NotificacionCliente: que el objeto se inicializa
     * con el tipo correcto, el título y mensaje asignados, y que nace en estado no leída.
     * También verifica que el método setLeida(true) la marca como leída correctamente.
     */
    @Test
    @DisplayName("Prueba 21: Creación y marcado de lectura de NotificacionCliente")
    void test21_CreacionYLecturaNotificacionCliente() {
        Cliente cliente = new Cliente("Juan Pérez", "611111111", "juan@email.com", "juan123");
        NotificacionCliente notificacion = new NotificacionCliente(
                cliente,
                null,
                TipoNotificacion.LISTO_PARA_RECOGER,
                "¡Tu coche está listo!",
                "La reparación ha finalizado y ya puedes pasar a recogerlo."
        );

        assertNotNull(notificacion, "La notificación no debe ser nula");
        assertEquals(TipoNotificacion.LISTO_PARA_RECOGER, notificacion.getTipo(), "El tipo debe coincidir con LISTO_PARA_RECOGER");
        assertEquals("¡Tu coche está listo!", notificacion.getTitulo(), "El título debe coincidir");
        assertFalse(notificacion.isLeida(), "La notificación debe nacer como no leída");

        notificacion.setLeida(true);
        assertTrue(notificacion.isLeida(), "Tras marcarla, la notificación debe quedar leída");
    }

    /**
     * PRUEBA 22:
     * Verifica que NotificacionService persiste correctamente una notificación
     * en el repositorio mediante un mock, y que el objeto devuelto contiene
     * el ID, el tipo y el cliente esperados.
     */
    @Test
    @DisplayName("Prueba 22: Persistencia de NotificacionCliente a través de NotificacionService")
    void test22_PersistenciaNotificacionEnServicio() {
        NotificacionClienteRepository repoMock = mock(NotificacionClienteRepository.class);
        NotificacionService notifService = new NotificacionService();
        ReflectionTestUtils.setField(notifService, "notificacionRepository", repoMock);

        Cliente cliente = new Cliente("María Sánchez", "622222222", "maria@email.com", "maria123");
        NotificacionCliente guardadaMock = new NotificacionCliente(
                cliente, null, TipoNotificacion.EN_PROCESO, "En proceso", "Tu vehículo ha empezado a repararse"
        );
        guardadaMock.setId(101L);

        when(repoMock.save(any(NotificacionCliente.class))).thenReturn(guardadaMock);

        NotificacionCliente resultado = notifService.crearYProcesarNotificacion(
                cliente, null, TipoNotificacion.EN_PROCESO, "En proceso", "Tu vehículo ha empezado a repararse"
        );

        assertNotNull(resultado, "El resultado no debe ser nulo");
        assertEquals(101L, resultado.getId(), "El ID debe ser 101");
        assertEquals(TipoNotificacion.EN_PROCESO, resultado.getTipo(), "El tipo debe ser EN_PROCESO");
        verify(repoMock, times(1)).save(any(NotificacionCliente.class));
    }

    // =========================================================================
    //  NUEVAS PRUEBAS UNITARIAS (23 – 33) — NOVIEMBRE 2026
    //  Cobertura extendida: VehiculoService, CitaPreviaService, MaterialService,
    //  ReparacionService (máquina de estados) y ClienteService.
    // =========================================================================

    /**
     * PRUEBA 23 (VehiculoService - Validación de matrícula vacía):
     * Verifica que el registro de un vehículo falla con IllegalArgumentException
     * cuando la matrícula proporcionada está vacía o es nula, protegiendo la integridad
     * de los datos del inventario de vehículos.
     */
    @Test
    @DisplayName("Prueba 23: Rechazo de registro de vehículo con matrícula vacía")
    void test23_RegistroVehiculoConMatriculaVacia() {
        VehiculoRepository vehiculoRepo = mock(VehiculoRepository.class);
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        VehiculoService vehiculoService = new VehiculoService();
        ReflectionTestUtils.setField(vehiculoService, "vehiculoRepository", vehiculoRepo);
        ReflectionTestUtils.setField(vehiculoService, "clienteRepository", clienteRepo);

        // Caso 1: Matrícula vacía (cadena en blanco)
        VehiculoRequestDTO dto = new VehiculoRequestDTO();
        dto.setMatricula("   ");
        dto.setMarca("Toyota");
        dto.setModelo("Corolla");
        dto.setAno(2020);
        dto.setClienteNombre("Juan García");
        dto.setClienteTelefono("600123456");

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            vehiculoService.registrarVehiculo(dto);
        });

        assertEquals("La matrícula no puede estar vacía.", ex.getMessage());
    }

    /**
     * PRUEBA 24 (VehiculoService - Validación de matrícula duplicada):
     * Verifica que el sistema rechaza el registro de un vehículo cuando ya existe
     * otro vehículo con la misma matrícula en la base de datos, evitando duplicados.
     */
    @Test
    @DisplayName("Prueba 24: Rechazo de registro de vehículo con matrícula duplicada")
    void test24_RegistroVehiculoConMatriculaDuplicada() {
        VehiculoRepository vehiculoRepo = mock(VehiculoRepository.class);
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        VehiculoService vehiculoService = new VehiculoService();
        ReflectionTestUtils.setField(vehiculoService, "vehiculoRepository", vehiculoRepo);
        ReflectionTestUtils.setField(vehiculoService, "clienteRepository", clienteRepo);

        // Simulamos que la matrícula ya existe en la base de datos
        when(vehiculoRepo.existsByMatricula("1234ABC")).thenReturn(true);

        VehiculoRequestDTO dto = new VehiculoRequestDTO();
        dto.setMatricula("1234ABC");
        dto.setMarca("Toyota");
        dto.setModelo("Corolla");
        dto.setAno(2020);
        dto.setClienteNombre("Juan García");
        dto.setClienteTelefono("600123456");

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            vehiculoService.registrarVehiculo(dto);
        });

        assertTrue(ex.getMessage().contains("Ya existe un vehículo con la matrícula"),
                "Debe indicar que la matrícula ya está registrada");
    }

    /**
     * PRUEBA 25 (VehiculoService - Validación de año inválido):
     * Verifica que el registro de un vehículo falla cuando el año proporcionado
     * es anterior a 1900 o nulo, garantizando que solo se registran fechas lógicas.
     */
    @Test
    @DisplayName("Prueba 25: Rechazo de registro de vehículo con año anterior a 1900")
    void test25_RegistroVehiculoConAnoInvalido() {
        VehiculoRepository vehiculoRepo = mock(VehiculoRepository.class);
        ClienteRepository clienteRepo = mock(ClienteRepository.class);
        VehiculoService vehiculoService = new VehiculoService();
        ReflectionTestUtils.setField(vehiculoService, "vehiculoRepository", vehiculoRepo);
        ReflectionTestUtils.setField(vehiculoService, "clienteRepository", clienteRepo);

        when(vehiculoRepo.existsByMatricula("9999ZZZ")).thenReturn(false);

        VehiculoRequestDTO dto = new VehiculoRequestDTO();
        dto.setMatricula("9999ZZZ");
        dto.setMarca("Seat");
        dto.setModelo("Ibiza");
        dto.setAno(1850);  // Año anterior a 1900 (inválido)
        dto.setClienteNombre("Pedro López");
        dto.setClienteTelefono("611222333");

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            vehiculoService.registrarVehiculo(dto);
        });

        assertEquals("El año del vehículo debe ser válido y posterior a 1900.", ex.getMessage());
    }

    /**
     * PRUEBA 26 (CitaPreviaService - Detección de fines de semana):
     * Verifica que el método esFinDeSemana() reconoce correctamente un sábado
     * y un domingo como fin de semana, y un día laborable como día entre semana.
     */
    @Test
    @DisplayName("Prueba 26: Detección correcta de fines de semana en CitaPreviaService")
    void test26_DeteccionFinDeSemana() {
        CitaPreviaService citaService = new CitaPreviaService();

        // Buscamos el próximo sábado y domingo a partir de hoy
        LocalDate hoy = LocalDate.now();
        LocalDate proximoSabado = hoy.with(java.time.temporal.TemporalAdjusters.next(DayOfWeek.SATURDAY));
        LocalDate proximoDomingo = proximoSabado.plusDays(1);
        LocalDate proximoLunes = proximoDomingo.plusDays(1);

        assertTrue(citaService.esFinDeSemana(proximoSabado),
                "Un sábado debe ser detectado como fin de semana");
        assertTrue(citaService.esFinDeSemana(proximoDomingo),
                "Un domingo debe ser detectado como fin de semana");
        assertFalse(citaService.esFinDeSemana(proximoLunes),
                "Un lunes NO debe ser detectado como fin de semana");
    }

    /**
     * PRUEBA 27 (CitaPreviaService - Detección de festivos nacionales):
     * Verifica que el método esFestivo() identifica correctamente las fechas
     * festivas oficiales (1 de enero, 25 de diciembre) y rechaza días laborables.
     */
    @Test
    @DisplayName("Prueba 27: Detección correcta de festivos nacionales en CitaPreviaService")
    void test27_DeteccionFestivosNacionales() {
        CitaPreviaService citaService = new CitaPreviaService();

        // Festivos conocidos (año futuro para evitar problemas con fechas pasadas)
        LocalDate anoNuevo = LocalDate.of(2027, 1, 1);
        LocalDate navidad = LocalDate.of(2027, 12, 25);
        LocalDate diaConstitucion = LocalDate.of(2027, 12, 6);

        // Día laborable normal (15 de marzo de 2027)
        LocalDate diaLaboral = LocalDate.of(2027, 3, 15);

        assertTrue(citaService.esFestivo(anoNuevo), "El 1 de enero debe ser festivo");
        assertTrue(citaService.esFestivo(navidad), "El 25 de diciembre debe ser festivo");
        assertTrue(citaService.esFestivo(diaConstitucion), "El 6 de diciembre debe ser festivo");
        assertFalse(citaService.esFestivo(diaLaboral), "El 15 de marzo no es festivo");
    }

    /**
     * PRUEBA 28 (CitaPreviaService - Validación de día laborable):
     * Verifica que el método esDiaLaborable() combina correctamente las comprobaciones
     * de fin de semana y festivo, devolviendo true solo para días hábiles.
     */
    @Test
    @DisplayName("Prueba 28: Validación combinada de día laborable en CitaPreviaService")
    void test28_ValidacionDiaLaborable() {
        CitaPreviaService citaService = new CitaPreviaService();

        // Un martes 15 de marzo de 2027 (ni festivo ni fin de semana) → laborable
        LocalDate martes = LocalDate.of(2027, 3, 16); // 16 marzo 2027 es martes
        assertTrue(citaService.esDiaLaborable(martes),
                "Un martes que no es festivo debe ser día laborable");

        // Navidad 2027 (25 de diciembre, sábado) → no laborable por festivo
        LocalDate navidad2027 = LocalDate.of(2027, 12, 25);
        assertFalse(citaService.esDiaLaborable(navidad2027),
                "Navidad no es día laborable aunque caiga en día entre semana");

        // Un domingo cualquiera → no laborable
        LocalDate hoy = LocalDate.now();
        LocalDate proximoDomingo = hoy.with(java.time.temporal.TemporalAdjusters.next(DayOfWeek.SUNDAY));
        assertFalse(citaService.esDiaLaborable(proximoDomingo),
                "Un domingo no debe ser día laborable");
    }

    /**
     * PRUEBA 29 (MaterialService - Rechazo por stock insuficiente):
     * Verifica que al intentar usar más unidades de un material de las que hay
     * en stock, el sistema lanza IllegalArgumentException indicando la falta de stock.
     */
    @Test
    @DisplayName("Prueba 29: Rechazo de uso de material cuando el stock es insuficiente")
    void test29_UsarMaterialConStockInsuficiente() {
        MaterialRepository materialRepo = mock(MaterialRepository.class);
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        ReparacionMaterialRepository reparacionMaterialRepo = mock(ReparacionMaterialRepository.class);
        ReparacionService reparacionServiceMock = mock(ReparacionService.class);

        MaterialService materialService = new MaterialService();
        ReflectionTestUtils.setField(materialService, "materialRepository", materialRepo);
        ReflectionTestUtils.setField(materialService, "reparacionRepository", reparacionRepo);
        ReflectionTestUtils.setField(materialService, "reparacionMaterialRepository", reparacionMaterialRepo);
        ReflectionTestUtils.setField(materialService, "reparacionService", reparacionServiceMock);

        // Mock de la reparación y del presupuesto aceptado
        Reparacion reparacion = new Reparacion();
        when(reparacionRepo.findById(1L)).thenReturn(Optional.of(reparacion));
        when(reparacionServiceMock.tienePresupuestoAceptado(1L)).thenReturn(true);

        // Material con solo 2 unidades de stock
        Material material = new Material("Pastillas de freno", "Pastillas delanteras", 2, 35.00);
        when(materialRepo.findById(10L)).thenReturn(Optional.of(material));

        // Intentar usar 5 unidades (más de las disponibles)
        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            materialService.usarMaterialEnReparacion(1L, 10L, 5);
        });

        assertTrue(ex.getMessage().contains("Stock insuficiente"),
                "Debe indicar que no hay stock suficiente");
    }

    /**
     * PRUEBA 30 (MaterialService - Bloqueo sin presupuesto aceptado):
     * Verifica que el sistema impide consumir materiales del almacén si el presupuesto
     * de la reparación aún no ha sido ACEPTADO por el cliente.
     */
    @Test
    @DisplayName("Prueba 30: Bloqueo de uso de material sin presupuesto aceptado por el cliente")
    void test30_UsarMaterialSinPresupuestoAceptado() {
        MaterialRepository materialRepo = mock(MaterialRepository.class);
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        ReparacionMaterialRepository reparacionMaterialRepo = mock(ReparacionMaterialRepository.class);
        ReparacionService reparacionServiceMock = mock(ReparacionService.class);

        MaterialService materialService = new MaterialService();
        ReflectionTestUtils.setField(materialService, "materialRepository", materialRepo);
        ReflectionTestUtils.setField(materialService, "reparacionRepository", reparacionRepo);
        ReflectionTestUtils.setField(materialService, "reparacionMaterialRepository", reparacionMaterialRepo);
        ReflectionTestUtils.setField(materialService, "reparacionService", reparacionServiceMock);

        // Mock de la reparación existente
        Reparacion reparacion = new Reparacion();
        when(reparacionRepo.findById(1L)).thenReturn(Optional.of(reparacion));

        // El presupuesto NO está aceptado
        when(reparacionServiceMock.tienePresupuestoAceptado(1L)).thenReturn(false);

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            materialService.usarMaterialEnReparacion(1L, 10L, 2);
        });

        assertTrue(ex.getMessage().contains("Operación bloqueada"),
                "Debe indicar que la operación está bloqueada hasta que el presupuesto sea aceptado");
    }

    /**
     * PRUEBA 31 (ReparacionService - Máquina de estados: Rechazo de entrega directa desde EN_PROCESO):
     * Verifica que la transición directa de EN_PROCESO a ENTREGADA es rechazada, ya que primero
     * el mecánico debe finalizar la reparación y el administrador debe confirmarla.
     */
    @Test
    @DisplayName("Prueba 31: Rechazo de transición directa de EN_PROCESO a ENTREGADA")
    void test31_RechazoTransicionDirectaEnProcesoAEntregada() {
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        ReparacionService reparacionService = new ReparacionService();
        ReflectionTestUtils.setField(reparacionService, "reparacionRepository", reparacionRepo);

        // Reparación actualmente EN_PROCESO
        Reparacion reparacion = new Reparacion();
        reparacion.setEstado(EstadoReparacion.EN_PROCESO);
        reparacion.setMecanico(new Usuario("Mec", "mec@t.com", "pass", "600", Rol.MECANICO));
        when(reparacionRepo.findById(1L)).thenReturn(Optional.of(reparacion));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            reparacionService.actualizarEstado(1L, "ENTREGADA");
        });

        assertTrue(ex.getMessage().contains("No se puede entregar el vehículo directamente desde EN_PROCESO"),
                "Debe prohibir saltar de EN_PROCESO directamente a ENTREGADA");
    }

    /**
     * PRUEBA 32 (ReparacionService - Máquina de estados: Rechazo de modificación tras ENTREGADA):
     * Verifica que una vez que la reparación está en estado ENTREGADA, no se puede
     * modificar su estado a ningún otro valor, protegiendo la integridad de reparaciones cerradas.
     */
    @Test
    @DisplayName("Prueba 32: Rechazo de cambio de estado en reparación ya ENTREGADA")
    void test32_RechazoModificacionEstadoEntregada() {
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        ReparacionService reparacionService = new ReparacionService();
        ReflectionTestUtils.setField(reparacionService, "reparacionRepository", reparacionRepo);

        // Reparación ya ENTREGADA (operación cerrada)
        Reparacion reparacion = new Reparacion();
        reparacion.setEstado(EstadoReparacion.ENTREGADA);
        reparacion.setMecanico(new Usuario("Mec", "mec@t.com", "pass", "600", Rol.MECANICO));
        when(reparacionRepo.findById(1L)).thenReturn(Optional.of(reparacion));

        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            reparacionService.actualizarEstado(1L, "EN_PROCESO");
        });

        assertTrue(ex.getMessage().contains("ya está ENTREGADA"),
                "Debe indicar que una reparación entregada no se puede modificar");
    }

    /**
     * PRUEBA 33 (ReparacionService - Máquina de estados: Rechazo de retroceso en el flujo):
     * Verifica que no se permite retroceder en la cadena de estados (por ejemplo, de FINALIZADA
     * a PENDIENTE), garantizando el flujo unidireccional de la reparación.
     */
    @Test
    @DisplayName("Prueba 33: Rechazo de retroceso en el flujo de estados de reparación")
    void test33_RechazoRetrocesoEstadoReparacion() {
        ReparacionRepository reparacionRepo = mock(ReparacionRepository.class);
        ReparacionService reparacionService = new ReparacionService();
        ReflectionTestUtils.setField(reparacionService, "reparacionRepository", reparacionRepo);

        // Reparación actualmente FINALIZADA
        Reparacion reparacion = new Reparacion();
        reparacion.setEstado(EstadoReparacion.FINALIZADA);
        reparacion.setMecanico(new Usuario("Mec", "mec@t.com", "pass", "600", Rol.MECANICO));
        when(reparacionRepo.findById(1L)).thenReturn(Optional.of(reparacion));

        // Intentar retroceder a PENDIENTE (ordinal 0 < ordinal 2 de FINALIZADA)
        IllegalArgumentException ex = assertThrows(IllegalArgumentException.class, () -> {
            reparacionService.actualizarEstado(1L, "PENDIENTE");
        });

        assertTrue(ex.getMessage().contains("No se puede cambiar de"),
                "Debe indicar que no se puede retroceder en el flujo de estados");
    }
}

```

</details>
