# CLAUDE.md — Sistema de Turnos y Fichaje para Hostelería (V1)

Documento de referencia para Claude Code. Léelo entero antes de escribir código.
Si algo de este documento entra en conflicto con una instrucción puntual del usuario,
gana la instrucción del usuario, pero avísale del conflicto.

---

## 1. Qué estamos construyendo

Una aplicación web para bares y restaurantes pequeños (5–25 empleados) en España que
resuelve dos problemas concretos:

1. **Generar el horario mensual** de la plantilla, respetando la ley y repartiendo los
   turnos malos de forma equitativa entre quienes rotan.
2. **Registrar la jornada real** (entrada, pausas, salida) con un historial íntegro y
   auditable, sustituyendo el cuaderno de papel.

El objetivo del V1 es **validar el proyecto con 3–5 bares reales**, no construir el
producto final. Todo lo que no sirva para eso está fuera de alcance (ver §14).

### Criterio de éxito del V1

Un encargado de bar debe poder, sin formación previa:
- Dar de alta su plantilla en menos de 20 minutos.
- Generar un horario mensual que sea legal y que él considere razonable.
- Publicarlo y que los empleados lo vean en el móvil.
- Que sus empleados fichen durante un mes sin que los datos se corrompan.
- Descargar al final del mes un informe de horas que su gestoría acepte.

### Regla de oro del alcance

**La aplicación tiene que ser útil aunque el encargado nunca pulse el botón de generar.**
Si monta los horarios a mano pero usa el validador, el fichaje y el informe de horas,
sigue siendo un producto que vale lo que cuesta. Construye en ese orden de prioridad.

---

## 2. Principios no negociables

Estos principios condicionan decisiones de arquitectura. No los rompas sin consultar.

### 2.1. El generador es determinista. Nunca uses un LLM para generar horarios.

Mismo input + misma semilla + misma versión de parámetros → **mismo output, bit a bit**.
Un horario tiene consecuencias legales y laborales. Tiene que ser reproducible dentro de
dos años ante una inspección o una demanda. Un LLM no puede dar esa garantía ni explicar
sus asignaciones de forma auditable.

Los LLM sí son válidos para: redactar textos de la interfaz, generar datos de prueba,
ayudar en el desarrollo. Nunca para decidir quién trabaja cuándo.

### 2.2. El generador nunca falla.

Un bar de hostelería está infradotado de personal casi siempre. Si el algoritmo lanza
`NoFeasibleSolutionException`, el producto no sirve.

**Siempre devuelve un horario.** Las posiciones que no se pueden cubrir se marcan como
`SIN_CUBRIR` y se muestran como incidencias. Decide el encargado, no el algoritmo.

### 2.3. Modelo copiloto: el motor propone, el encargado dispone.

Nunca hay publicación automática. El horario generado nace en estado `BORRADOR`. El
encargado lo revisa, lo edita, y lo publica explícitamente. Si publica con incidencias
legales, debe aceptarlas de forma expresa y queda registrado quién y cuándo.

### 2.4. El registro de fichajes es inmutable y solo se añade.

La tabla `fichaje` es **INSERT-only**, garantizado por trigger de base de datos. No se
actualiza, no se borra. Las correcciones se hacen insertando registros nuevos que
referencian al original. Cada fichaje encadena el hash del anterior del mismo empleado.

### 2.5. Multi-tenant desde el primer commit.

Todas las tablas de negocio llevan `tenant_id`. El filtro se aplica a nivel de
repositorio de forma obligatoria, no confiando en que cada query lo incluya. Un despliegue
por cliente parece más simple y deja de serlo en el tercer cliente.

### 2.6. Los datos derivados se calculan, no se duplican.

Los fichajes son el libro mayor. Las jornadas trabajadas son una vista materializada que
se puede recalcular desde cero en cualquier momento. Si hay discrepancia, gana el fichaje.

### 2.7. Borrado lógico para empleados y datos laborales.

Retención legal de 4 años. `deleted_at` nunca `DELETE`.

---

## 3. Stack técnico

| Capa | Tecnología | Versión |
|---|---|---|
| Lenguaje | Java | 21 (LTS) |
| Framework | Spring Boot | 3.3.x |
| Persistencia | Spring Data JPA + Hibernate | — |
| Base de datos | MySQL | 8.0 |
| Migraciones | Flyway | — |
| Seguridad | Spring Security + JWT | — |
| Tests | JUnit 5, Mockito, Testcontainers | — |
| Frontend | JavaScript vanilla (ES modules), sin build step | — |
| CSS | CSS plano con variables, sin framework | — |
| Build | Maven | — |
| Despliegue | Docker Compose + Caddy en un VPS | — |

### Nota sobre el frontend

**Decisión revisada respecto a fases anteriores del proyecto: no usamos React/TypeScript
en el V1.** Razón: tres desarrolladores a tiempo parcial no deberían mantener dos stacks
y un pipeline de build para una interfaz que son cinco pantallas. JavaScript vanilla con
módulos ES, servido como estático desde Spring Boot, cubre el caso de uso sin build step.

Si en V2 el panel del encargado crece, se migra ese panel aislado. La API REST ya estará
lista para ello.

### Dependencias que NO se añaden en V1

- Ningún solver externo (Timefold, OptaPlanner, OR-Tools). El problema es de ~600
  variables; una búsqueda local escrita a mano converge en menos de un segundo.
- Ninguna librería de gráficos. Tablas y números.
- Ningún ORM adicional, ningún framework CSS, ningún gestor de estado.
- Nada de Kubernetes, colas de mensajes, ni caché distribuida.

---

## 4. Arquitectura

### 4.1. Organización: paquete por funcionalidad

```
com.turnos
├── config/              # Spring config, seguridad, CORS, Flyway
├── shared/
│   ├── tenant/          # TenantContext, filtro, resolución desde JWT
│   ├── audit/           # AuditLog, aspecto de auditoría
│   ├── error/           # Manejo global de excepciones, ProblemDetail
│   └── util/            # Fechas, hashing
├── auth/                # Login, JWT, usuarios, roles
├── empleados/           # Empleado, Contrato, Competencia, Disponibilidad
├── locales/             # Local, TipoTurno, RequisitoCobertura
├── convenio/            # ReglaConvenio, ParametrosGeneracion
├── ausencias/           # Ausencia
├── planificacion/
│   ├── dominio/         # PeriodoPlanificacion, Asignacion, Incidencia
│   ├── motor/           # ⭐ El generador. Ver §6.
│   │   ├── modelo/      # Problema, Solucion, Posicion, Puntuacion
│   │   ├── validador/   # ValidadorRestricciones y las reglas duras
│   │   ├── evaluador/   # Evaluador y las reglas blandas
│   │   ├── construccion/# Fase A (greedy)
│   │   └── mejora/      # Fase B (LAHC)
│   └── api/             # Controllers
├── fichaje/             # ⭐ Fichajes, cadena de hash, correcciones. Ver §7.
└── jornadas/            # Cálculo de jornadas, informes de horas
```

Cada paquete de funcionalidad contiene su `dominio`, `repositorio`, `servicio` y `api`.
No hay paquetes globales `controllers/`, `services/`, `repositories/`.

### 4.2. Regla de capas

- Los controllers no ven entidades JPA. Solo DTOs (records).
- Los servicios no ven `HttpServletRequest`.
- **El motor de generación no ve entidades JPA en absoluto.** Ver §6.2.

---

## 5. Modelo de datos

Migraciones Flyway en `src/main/resources/db/migration/`, numeradas `V1__`, `V2__`...

Todas las tablas de negocio: `tenant_id BIGINT NOT NULL` con índice, y
`created_at`, `updated_at`.

### 5.1. Tenancy y acceso

```sql
CREATE TABLE tenant (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(200) NOT NULL,
  cif VARCHAR(20),
  activo BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE local (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  nombre VARCHAR(200) NOT NULL,
  direccion VARCHAR(300),
  zona_horaria VARCHAR(50) NOT NULL DEFAULT 'Europe/Madrid',
  provincia VARCHAR(50),          -- para el convenio provincial de hostelería
  activo BOOLEAN NOT NULL DEFAULT TRUE,
  CONSTRAINT fk_local_tenant FOREIGN KEY (tenant_id) REFERENCES tenant(id)
);

CREATE TABLE usuario (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  email VARCHAR(200) NOT NULL,
  password_hash VARCHAR(200) NOT NULL,
  rol ENUM('DUENO','ENCARGADO','EMPLEADO') NOT NULL,
  empleado_id BIGINT NULL,        -- NULL para dueño/encargado sin ficha de empleado
  activo BOOLEAN NOT NULL DEFAULT TRUE,
  ultimo_acceso TIMESTAMP NULL,
  UNIQUE KEY uk_usuario_email (email)
);
```

Roles:
- `DUENO`: todo sobre su tenant, incluidos varios locales y configuración.
- `ENCARGADO`: gestiona planificación, fichajes e incidencias de sus locales asignados.
- `EMPLEADO`: solo sus propios datos.

### 5.2. Plantilla

```sql
CREATE TABLE empleado (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  nombre VARCHAR(100) NOT NULL,
  apellidos VARCHAR(200) NOT NULL,
  nif VARCHAR(20),
  email VARCHAR(200),
  telefono VARCHAR(20),
  fecha_alta DATE NOT NULL,
  fecha_baja DATE NULL,
  tipo_contrato ENUM('COMPLETA','PARCIAL') NOT NULL,
  horas_semana_contrato DECIMAL(5,2) NOT NULL,
  tipo_asignacion ENUM('FIJO','ROTATIVO') NOT NULL,
  pin_hash VARCHAR(200) NULL,     -- para fichaje en tablet compartida
  deleted_at TIMESTAMP NULL
);

CREATE TABLE competencia (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  codigo VARCHAR(30) NOT NULL,    -- BARRA, SALA, COCINA, OFFICE
  nombre VARCHAR(100) NOT NULL
);

CREATE TABLE empleado_competencia (
  empleado_id BIGINT NOT NULL,
  competencia_id BIGINT NOT NULL,
  PRIMARY KEY (empleado_id, competencia_id)
);

-- Franjas en las que el empleado PUEDE trabajar. Si no hay filas, disponible siempre.
CREATE TABLE disponibilidad (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  empleado_id BIGINT NOT NULL,
  dia_semana TINYINT NOT NULL,    -- 1=lunes ... 7=domingo (ISO-8601)
  hora_inicio TIME NOT NULL,
  hora_fin TIME NOT NULL
);

-- Patrón semanal para empleados FIJO. Se respeta como restricción dura.
CREATE TABLE patron_fijo (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  empleado_id BIGINT NOT NULL,
  dia_semana TINYINT NOT NULL,
  tipo_turno_id BIGINT NULL,      -- NULL = día libre fijo
  competencia_id BIGINT NULL
);

-- Preferencias blandas. No vinculantes.
CREATE TABLE preferencia (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  empleado_id BIGINT NOT NULL,
  tipo ENUM('PREFIERE_TURNO','EVITA_TURNO','PREFIERE_DIA_LIBRE') NOT NULL,
  valor VARCHAR(50) NOT NULL,
  peso TINYINT NOT NULL DEFAULT 1 -- 1..3
);
```

### 5.3. Configuración del local

```sql
CREATE TABLE tipo_turno (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  codigo VARCHAR(20) NOT NULL,    -- M, T, N, P
  nombre VARCHAR(100) NOT NULL,
  hora_inicio TIME NOT NULL,
  hora_fin TIME NOT NULL,
  cruza_medianoche BOOLEAN NOT NULL DEFAULT FALSE,
  es_partido BOOLEAN NOT NULL DEFAULT FALSE,
  -- Para turnos partidos, el segundo tramo:
  hora_inicio_2 TIME NULL,
  hora_fin_2 TIME NULL,
  es_cierre BOOLEAN NOT NULL DEFAULT FALSE,
  peso_penosidad_base DECIMAL(5,2) NOT NULL DEFAULT 0,
  activo BOOLEAN NOT NULL DEFAULT TRUE
);

-- Cuánta gente hace falta. Plantilla SEMANAL, no por fecha concreta.
CREATE TABLE requisito_cobertura (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  dia_semana TINYINT NOT NULL,
  tipo_turno_id BIGINT NOT NULL,
  competencia_id BIGINT NOT NULL,
  num_personas TINYINT NOT NULL,
  UNIQUE KEY uk_cobertura (local_id, dia_semana, tipo_turno_id, competencia_id)
);

-- Excepciones puntuales: festivos, eventos, cierres por vacaciones
CREATE TABLE excepcion_cobertura (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  local_id BIGINT NOT NULL,
  fecha DATE NOT NULL,
  tipo_turno_id BIGINT NULL,      -- NULL = todo el día
  competencia_id BIGINT NULL,
  num_personas TINYINT NOT NULL,  -- 0 = cerrado
  motivo VARCHAR(200)
);

CREATE TABLE dia_festivo (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  local_id BIGINT NOT NULL,
  fecha DATE NOT NULL,
  nombre VARCHAR(100),
  UNIQUE KEY uk_festivo (local_id, fecha)
);
```

### 5.4. Reglas y parámetros

```sql
-- Restricciones DURAS configurables. El conjunto de códigos es fijo en V1;
-- lo configurable es el valor y si está activa.
CREATE TABLE regla_convenio (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  codigo VARCHAR(50) NOT NULL,
  valor DECIMAL(10,2) NOT NULL,
  activa BOOLEAN NOT NULL DEFAULT TRUE,
  referencia_legal VARCHAR(200),  -- "Art. 34.3 ET" — se muestra al usuario
  UNIQUE KEY uk_regla (local_id, codigo)
);

-- Pesos de la función objetivo y de la penosidad. VERSIONADO.
CREATE TABLE parametros_generacion (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  version INT NOT NULL,
  pesos_json JSON NOT NULL,
  creado_por BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_params_version (local_id, version)
);
```

Los parámetros **nunca se actualizan in situ**: cambiarlos crea una versión nueva. Un
horario generado guarda la versión que usó, de modo que se puede regenerar idéntico años
después. Esto es lo que hace posible el determinismo del §2.1.

### 5.5. Ausencias

```sql
CREATE TABLE ausencia (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  empleado_id BIGINT NOT NULL,
  fecha_inicio DATE NOT NULL,
  fecha_fin DATE NOT NULL,
  tipo ENUM('VACACIONES','BAJA','PERMISO','LIBRANZA','OTRO') NOT NULL,
  motivo VARCHAR(300),
  creado_por BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

En V1 solo las crea el encargado. El flujo de solicitud por parte del empleado es V2.

### 5.6. Planificación

```sql
CREATE TABLE periodo_planificacion (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  fecha_inicio DATE NOT NULL,
  fecha_fin DATE NOT NULL,
  estado ENUM('BORRADOR','PUBLICADO','CERRADO') NOT NULL DEFAULT 'BORRADOR',
  -- Reproducibilidad:
  semilla BIGINT NULL,
  iteraciones_lahc BIGINT NULL,
  parametros_version INT NULL,
  hash_entrada CHAR(64) NULL,     -- SHA-256 del Problema serializado
  puntuacion_dura INT NULL,
  puntuacion_blanda INT NULL,
  generado_por BIGINT NULL,
  generado_at TIMESTAMP NULL,
  publicado_por BIGINT NULL,
  publicado_at TIMESTAMP NULL,
  advertencia_legal_aceptada BOOLEAN NOT NULL DEFAULT FALSE,
  UNIQUE KEY uk_periodo (local_id, fecha_inicio, fecha_fin)
);

CREATE TABLE asignacion (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  periodo_id BIGINT NOT NULL,
  empleado_id BIGINT NOT NULL,
  fecha DATE NOT NULL,
  tipo_turno_id BIGINT NOT NULL,
  competencia_id BIGINT NOT NULL,
  origen ENUM('GENERADO','MANUAL','PATRON_FIJO') NOT NULL,
  penosidad DECIMAL(6,2) NOT NULL,
  INDEX idx_asig_empleado_fecha (empleado_id, fecha)
);

CREATE TABLE posicion_sin_cubrir (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  periodo_id BIGINT NOT NULL,
  fecha DATE NOT NULL,
  tipo_turno_id BIGINT NOT NULL,
  competencia_id BIGINT NOT NULL,
  motivo VARCHAR(300)             -- "Sin candidatos con competencia COCINA disponibles"
);

CREATE TABLE incidencia_planificacion (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  periodo_id BIGINT NOT NULL,
  codigo_regla VARCHAR(50) NOT NULL,
  empleado_id BIGINT NULL,
  fecha DATE NULL,
  severidad ENUM('BLOQUEANTE','ADVERTENCIA','INFO') NOT NULL,
  mensaje VARCHAR(500) NOT NULL,
  referencia_legal VARCHAR(200)
);

-- Snapshot del saldo de penosidad al cerrar cada periodo.
CREATE TABLE saldo_penosidad (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  empleado_id BIGINT NOT NULL,
  periodo_id BIGINT NOT NULL,
  puntos_periodo DECIMAL(8,2) NOT NULL,
  puntos_acumulados DECIMAL(8,2) NOT NULL,
  UNIQUE KEY uk_saldo (empleado_id, periodo_id)
);
```

**Importante sobre `saldo_penosidad`:** nunca recalcules el acumulado recorriendo todo el
histórico. Se guarda el snapshot al cerrar el periodo. Si no, cambiar un peso hoy
reescribiría retroactivamente la "deuda" de todos los empleados desde el principio, y el
encargado no entendería por qué a alguien le tocan de repente cuatro nocturnos seguidos.

El acumulado usa **ventana móvil de 8 semanas**, configurable. Un empleado nuevo entra con
el saldo medio del equipo, no con cero: si no, arrastra una desventaja permanente.

### 5.7. Fichaje

```sql
CREATE TABLE fichaje (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  empleado_id BIGINT NOT NULL,
  local_id BIGINT NOT NULL,
  tipo ENUM('ENTRADA','INICIO_PAUSA','FIN_PAUSA','SALIDA') NOT NULL,
  instante_utc TIMESTAMP(3) NOT NULL,
  instante_local DATETIME(3) NOT NULL,
  zona_horaria VARCHAR(50) NOT NULL,
  metodo ENUM('QR_LOCAL','PIN_TABLET','APP_WEB','CORRECCION') NOT NULL,
  origen_ip VARCHAR(45),
  user_agent VARCHAR(300),
  -- Cadena de integridad, por empleado:
  secuencia BIGINT NOT NULL,
  hash_anterior CHAR(64) NOT NULL, -- '0'*64 para el primero
  hash_actual CHAR(64) NOT NULL,
  -- Correcciones:
  sustituye_a_id BIGINT NULL,
  correccion_solicitud_id BIGINT NULL,
  registrado_por BIGINT NOT NULL,  -- usuario que ejecuta (normalmente el propio empleado)
  created_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uk_fichaje_secuencia (empleado_id, secuencia),
  INDEX idx_fichaje_emp_instante (empleado_id, instante_utc)
);

CREATE TABLE solicitud_correccion (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  empleado_id BIGINT NOT NULL,
  fichaje_original_id BIGINT NULL,   -- NULL si es un fichaje OLVIDADO por completo
  tipo ENUM('MODIFICAR_HORA','ANADIR_FICHAJE','ANULAR_FICHAJE') NOT NULL,
  tipo_fichaje_propuesto ENUM('ENTRADA','INICIO_PAUSA','FIN_PAUSA','SALIDA') NULL,
  instante_propuesto DATETIME(3) NULL,
  motivo VARCHAR(500) NOT NULL,
  estado ENUM('PENDIENTE','APROBADA','RECHAZADA') NOT NULL DEFAULT 'PENDIENTE',
  resuelto_por BIGINT NULL,
  resuelto_at TIMESTAMP NULL,
  comentario_resolucion VARCHAR(500),
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Triggers obligatorios** (migración Flyway):

```sql
DELIMITER $$
CREATE TRIGGER trg_fichaje_no_update BEFORE UPDATE ON fichaje
FOR EACH ROW BEGIN
  SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'El registro de fichajes es inmutable. Use una correccion.';
END$$

CREATE TRIGGER trg_fichaje_no_delete BEFORE DELETE ON fichaje
FOR EACH ROW BEGIN
  SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'El registro de fichajes no se puede borrar.';
END$$
DELIMITER ;
```

Sí, esto significa que ni siquiera la aplicación puede modificar un fichaje. Es
intencionado. Es la diferencia entre un registro defendible ante una inspección y un
Excel con más pasos.

### 5.8. Jornadas (derivadas) y auditoría

```sql
-- Vista materializada, recalculable desde cero.
CREATE TABLE jornada (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  empleado_id BIGINT NOT NULL,
  fecha DATE NOT NULL,
  minutos_trabajados INT NOT NULL DEFAULT 0,
  minutos_pausa INT NOT NULL DEFAULT 0,
  primer_fichaje_id BIGINT NULL,
  ultimo_fichaje_id BIGINT NULL,
  estado ENUM('COMPLETA','INCOMPLETA','SIN_FICHAJES') NOT NULL,
  minutos_planificados INT NOT NULL DEFAULT 0,
  desviacion_minutos INT NOT NULL DEFAULT 0,
  recalculado_at TIMESTAMP NOT NULL,
  UNIQUE KEY uk_jornada (empleado_id, fecha)
);

CREATE TABLE audit_log (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id BIGINT NOT NULL,
  usuario_id BIGINT NULL,
  entidad VARCHAR(60) NOT NULL,
  entidad_id BIGINT NULL,
  accion VARCHAR(60) NOT NULL,
  datos_antes JSON NULL,
  datos_despues JSON NULL,
  origen_ip VARCHAR(45),
  created_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  INDEX idx_audit_entidad (entidad, entidad_id),
  INDEX idx_audit_fecha (created_at)
);
```

Acciones que **siempre** se auditan: generar horario, editar asignación, publicar periodo,
aceptar advertencia legal, aprobar/rechazar corrección, alta/baja de empleado, cambio de
regla de convenio o de parámetros.

---

## 6. ⭐ El motor de generación

Esta es la parte crítica del proyecto. Léela dos veces.

### 6.1. Interfaz pública

```java
public interface GeneradorHorario {
    ResultadoGeneracion generar(Problema problema, ParametrosGeneracion params);
}
```

Dos implementaciones en V1: `GeneradorGreedy` (Fase A) y `GeneradorGreedyLahc`
(Fase A + Fase B). La segunda envuelve a la primera.

### 6.2. El motor no toca JPA

Carga el `Problema` una vez desde la base de datos, trabaja con estructuras planas, y
persiste al final. Ni entidades, ni repositorios, ni sesión de Hibernate dentro del bucle.

```java
public record Problema(
    long localId,
    LocalDate fechaInicio,
    LocalDate fechaFin,
    int numDias,
    // Empleados, indexados 0..n-1
    String[] empleadoNombres,
    long[] empleadoIds,
    int[] minutosContratoSemana,
    boolean[] esContratoParcial,
    boolean[] esFijo,
    long[] competenciasEmpleado,      // bitmask
    boolean[][] disponible,           // [empleadoIdx][slotDiaTurno]
    boolean[][] ausente,              // [empleadoIdx][diaIdx]
    double[] penosidadAcumuladaPrevia,
    int[][] patronFijo,               // [empleadoIdx][diaSemana] = tipoTurnoIdx | -1
    int[][] asignacionSemanaPrevia,   // para la regla de regularidad
    // Turnos, indexados 0..t-1
    long[] tipoTurnoIds,
    int[] turnoInicioMin,             // minutos desde medianoche
    int[] turnoFinMin,                // puede ser > 1440 si cruza medianoche
    int[] turnoDuracionMin,
    boolean[] turnoEsPartido,
    boolean[] turnoEsCierre,
    double[] turnoPenosidadBase,
    // Posiciones a cubrir (ya expandidas)
    Posicion[] posiciones,
    // Reglas
    ReglasDuras reglas,
    boolean[] esFestivo               // [diaIdx]
) {}

public record Posicion(
    int idx,
    int diaIdx,
    LocalDate fecha,
    int turnoIdx,
    int competenciaIdx,
    double penosidad
) {}
```

La solución completa cabe en un array:

```java
public final class Solucion {
    final int[] asignacion;              // asignacion[posIdx] = empleadoIdx, o -1
    // Índices incrementales para evaluación delta rápida:
    final int[][] minutosPorEmpleadoDia; // [emp][dia]
    final int[] minutosPorEmpleadoTotal;
    final long[] finUltimoTurnoMin;      // [emp], minutos absolutos desde fechaInicio
    final double[] penosidadPorEmpleado;
    final boolean[][] trabajaDia;        // [emp][dia]

    public Solucion copia() { /* System.arraycopy de todo */ }
}
```

Con arrays primitivos, copiar una solución es un `arraycopy` y evaluar un movimiento
cuesta nanosegundos. Con entidades JPA cuesta microsegundos y encima Hibernate puede
hacer flush en mitad del bucle.

### 6.3. Puntuación en dos niveles

```java
public record Puntuacion(int duro, int blando) implements Comparable<Puntuacion> {

    /** Orden lexicográfico: primero duro, y solo si empata, blando. Menor es mejor. */
    @Override public int compareTo(Puntuacion o) {
        int c = Integer.compare(this.duro, o.duro);
        return c != 0 ? c : Integer.compare(this.blando, o.blando);
    }

    /** Empaquetado en long para el historial de LAHC. */
    public long aLong() { return ((long) duro << 32) | (blando & 0xFFFFFFFFL); }

    public boolean esFactible() { return duro == 0; }
}
```

- `duro` = número de posiciones sin cubrir × 1000. **Solo eso.** Las violaciones legales
  no se puntúan porque no se permiten: se filtran en la generación de candidatos y de
  movimientos.
- `blando` = suma de penalizaciones de calidad.

Una solución con menos violaciones duras siempre gana, por muy mala que sea su parte
blanda. Esto es lo que permite el §2.2.

### 6.4. Restricciones duras (V1)

Todas viven en `motor/validador/`, cada una en su clase, implementando:

```java
public interface RestriccionDura {
    String codigo();
    String referenciaLegal();
    /** ¿Puede este empleado ocupar esta posición dado el estado actual? */
    boolean permite(Solucion s, Problema p, int posIdx, int empIdx);
    String mensajeViolacion(Problema p, int posIdx, int empIdx);
}
```

| Código | Regla | Valor por defecto | Referencia |
|---|---|---|---|
| `DESCANSO_ENTRE_JORNADAS` | Mínimo entre fin de un turno e inicio del siguiente | 720 min (12 h) | Art. 34.3 ET |
| `JORNADA_MAXIMA_DIARIA` | Máximo de trabajo efectivo al día | 540 min (9 h) | Art. 34.3 ET |
| `DESCANSO_SEMANAL` | Días consecutivos de descanso por semana | 1,5 días (acumulable a 14 días) | Art. 37.1 ET |
| `MAX_DIAS_CONSECUTIVOS` | Días seguidos trabajando | 6 | Derivada |
| `SIN_SOLAPAMIENTO` | Dos turnos que se pisan | — | Lógica |
| `COMPETENCIA_REQUERIDA` | El empleado sabe hacer el puesto | — | Operativa |
| `DISPONIBILIDAD` | El turno cae en su franja declarada | — | Contractual |
| `AUSENCIA` | No asignar durante vacaciones/baja | — | Lógica |
| `PATRON_FIJO` | Empleado FIJO solo en su patrón | — | Contractual |
| `MAX_HORAS_PARCIAL` | Contratos parciales no admiten horas extra | horas contrato | Art. 12.4.c ET |

Nota sobre `MAX_HORAS_PARCIAL`: es dura **solo** para `tipo_contrato = PARCIAL`. Para
jornada completa, exceder las horas de contrato es hora extra: legal pero penalizada como
restricción blanda.

Todas leen su valor de `regla_convenio` y se pueden desactivar. Si se desactiva una,
la interfaz muestra un aviso explícito con la referencia legal.

```java
public List<Integer> candidatosViables(Solucion s, Problema p, int posIdx) {
    List<Integer> out = new ArrayList<>();
    for (int emp = 0; emp < p.empleadoIds().length; emp++) {
        boolean ok = true;
        for (RestriccionDura r : restriccionesActivas) {
            if (!r.permite(s, p, posIdx, emp)) { ok = false; break; }
        }
        if (ok) out.add(emp);
    }
    return out;   // ya ordenado ascendente por índice → determinista
}
```

### 6.5. Restricciones blandas y penosidad

**Cálculo de penosidad de una posición** (se hace una vez, al construir el `Problema`):

```
penosidad = peso_base_del_turno
          + w_nocturnidad     × (minutos entre 22:00 y 06:00) / 60
          + w_sabado          × (es sábado ? 1 : 0)
          + w_domingo         × (es domingo ? 1 : 0)
          + w_festivo         × (es festivo ? 1 : 0)
          + w_vispera_festivo × (el día siguiente es festivo ? 1 : 0)
          + w_partido         × (turno partido ? 1 : 0)
          + w_cierre          × (turno de cierre ? 1 : 0)
```

Todos los pesos vienen de `parametros_generacion.pesos_json`. Configurables por local,
porque lo que es "malo" depende de la plantilla: a un estudiante el cierre del sábado le
puede venir bien.

**Función objetivo blanda:**

| Código | Penaliza | Peso por defecto |
|---|---|---|
| `EQUIDAD_PENOSIDAD` | Desviación del saldo de cada empleado respecto a la media | 100 |
| `CUMPLIMIENTO_HORAS` | Diferencia entre horas asignadas y horas de contrato | 80 |
| `HORAS_EXTRA` | Minutos por encima del contrato (jornada completa) | 60 |
| `REGULARIDAD_SEMANAL` | Cambios de patrón respecto a la semana anterior | 30 |
| `DIAS_LIBRES_SUELTOS` | Días libres no consecutivos | 25 |
| `EXCESO_PARTIDOS` | Turnos partidos por encima del límite semanal | 40 |
| `SENTIDO_ROTACION` | Rotación hacia atrás (N→T→M) en vez de hacia adelante | 20 |
| `PREFERENCIAS` | Preferencias declaradas no respetadas | 15 |
| `CIERRE_APERTURA` | Cierre seguido de apertura, aunque sea legal | 35 |

`SENTIDO_ROTACION` no es una manía estética: rotar hacia adelante (mañana → tarde → noche)
respeta mejor el ritmo circadiano y está documentado en la literatura de ergonomía de
turnos. Cuesta veinte líneas y mejora la percepción del horario.

**El evaluador devuelve un desglose, no un número:**

```java
public record Desglose(
    Puntuacion total,
    Map<String, Integer> porRestriccion,           // "EQUIDAD_PENOSIDAD" -> 120
    Map<Integer, List<Justificacion>> porEmpleado
) {}

public record Justificacion(String codigo, String mensaje, int puntos) {}
```

Esto no es un extra. Es lo que permite que el panel diga *"este horario puntúa 340; lo que
más penaliza es que a Marta le faltan 6 h de contrato (−80) y hay dos turnos partidos el
viernes (−40)"*. La explicabilidad es la mitad del valor del producto en el modelo copiloto.

### 6.6. Fase A — Construcción greedy con orden por escasez

El orden en el que rellenas los huecos importa **más** que el criterio de selección del
candidato. No vayas de lunes a domingo: rellena primero la posición con menos candidatos
viables (heurística MRV de problemas de restricciones). Es la lógica de hacer la maleta:
primero las botas, los calcetines se meten en los huecos.

```java
public Solucion construir(Problema p, Pesos w) {
    Solucion s = Solucion.vacia(p);

    // Paso 0: fijar a los empleados FIJO según su patrón. No entran en el reparto.
    aplicarPatronesFijos(s, p);

    List<Integer> pendientes = posicionesNoCubiertas(s, p);   // orden estable

    while (!pendientes.isEmpty()) {
        // 1. Candidatos viables por posición, con el estado parcial actual
        Map<Integer, List<Integer>> cands = new LinkedHashMap<>();
        for (int pos : pendientes) {
            cands.put(pos, validador.candidatosViables(s, p, pos));
        }

        // 2. La posición MÁS DIFÍCIL primero
        int elegida = pendientes.stream()
            .min(Comparator
                .comparingInt((Integer x) -> cands.get(x).size())        // menos candidatos
                .thenComparing(x -> -p.posiciones()[x].penosidad())      // más penosa
                .thenComparing(x -> p.posiciones()[x].diaIdx())          // desempate
                .thenComparing(x -> x))                                  // desempate final
            .orElseThrow();

        List<Integer> viables = cands.get(elegida);

        if (viables.isEmpty()) {
            s.marcarSinCubrir(elegida);          // NUNCA abortar
        } else {
            int mejor = viables.stream()
                .min(Comparator
                    .comparingDouble((Integer e) -> costeDeAsignar(s, p, elegida, e, w))
                    .thenComparing(e -> e))      // desempate SIEMPRE por índice
                .orElseThrow();
            s.asignar(elegida, mejor);
        }
        pendientes.remove(Integer.valueOf(elegida));
    }
    return s;
}
```

`costeDeAsignar` es la suma ponderada del §6.5 aplicada de forma incremental: cuánto
empeoraría la puntuación blanda si asignáramos ese empleado a esa posición.

Recalcular todos los candidatos en cada vuelta es O(n²). Con 600 posiciones son
milisegundos. Si algún día molesta, basta con recalcular solo las posiciones que comparten
empleado o día adyacente con la recién asignada.

### 6.7. Fase B — Late Acceptance Hill Climbing

**Usa LAHC, no recocido simulado.** El recocido tiene tres parámetros (temperatura inicial,
factor de enfriamiento, criterio de parada) y hay que ajustarlos por tipo de problema. Un
bar de 5 personas y uno de 25 no quieren la misma temperatura, y no vamos a estar
tuneando por cliente. LAHC tiene **un parámetro**, la longitud del historial, y es robusto
entre 200 y 5000. Pon 500 y olvídate.

La idea: en vez de comparar el candidato con la solución actual, se compara con la
solución que había hace `L` iteraciones. Eso permite empeoramientos temporales de forma
automática, sin esquema de enfriamiento.

```java
public Solucion mejorar(Solucion inicial, Problema p, Pesos w,
                        long presupuestoMs, long semilla, Long iteracionesFijas) {
    Random rng = new Random(semilla);
    Solucion actual = inicial.copia();
    Solucion mejor  = inicial.copia();
    Puntuacion pActual = evaluador.evaluar(actual, p, w);
    Puntuacion pMejor  = pActual;

    long[] historial = new long[500];
    Arrays.fill(historial, pActual.aLong());

    long fin = System.nanoTime() + presupuestoMs * 1_000_000L;
    long i = 0;
    while (iteracionesFijas != null ? i < iteracionesFijas : System.nanoTime() < fin) {
        Movimiento m = selector.siguiente(actual, p, rng);
        if (m == null || !validador.movimientoEsLegal(actual, p, m)) { i++; continue; }

        Puntuacion pNueva = evaluador.evaluarDelta(actual, p, w, m);  // CLAVE: delta

        int v = (int)(i % historial.length);
        if (pNueva.aLong() <= historial[v] || pNueva.aLong() <= pActual.aLong()) {
            m.aplicar(actual);
            pActual = pNueva;
            if (pActual.compareTo(pMejor) < 0) {
                mejor = actual.copia();
                pMejor = pActual;
            }
        }
        historial[v] = pActual.aLong();
        i++;
    }
    resultado.iteracionesAlcanzadas = i;
    return mejor;
}
```

`evaluarDelta` es lo que separa 1.000 iteraciones/segundo de 200.000: al mover una
posición de Ana a Luis, solo cambian las restricciones de Ana y de Luis en los días
afectados. **No recorras el horario entero.** Escribe un test que compare
`evaluarDelta` contra `evaluar` completo tras 10.000 movimientos aleatorios: tienen que
coincidir exactamente. Si divergen, hay un bug de mantenimiento de índices.

**Movimientos:**

| Movimiento | Qué hace | Peso |
|---|---|---|
| `Cambio` | Reasigna una posición a otro empleado | 40 % |
| `Intercambio` | Dos empleados intercambian sus posiciones | 40 % |
| `BloqueSemanal` | Dos empleados intercambian una semana entera | 15 % |
| `Relleno` | Intenta cubrir una posición marcada sin cubrir | 5 % |

`BloqueSemanal` es el que de verdad arregla la equidad: mueve varios puntos de penosidad
de golpe, algo que los movimientos pequeños tardarían miles de iteraciones en lograr.

Los movimientos **nunca** afectan a asignaciones con `origen = PATRON_FIJO`.

Presupuesto por defecto: 3000 ms.

### 6.8. Determinismo — lista de comprobación

Esto va como test de integración en CI, no como buena intención:

- [ ] `new Random(semilla)` siempre con semilla explícita. Nunca `new Random()`.
- [ ] Cero llamadas a `LocalDate.now()` / `Instant.now()` dentro de `motor/`. La fecha
      de referencia entra como parámetro del `Problema`.
- [ ] Nada de iterar `HashMap` / `HashSet`. Usa `LinkedHashMap`, `TreeMap` o listas
      ordenadas. Un test de arquitectura (ArchUnit o un grep en CI) que lo verifique.
- [ ] Todos los `Comparator` terminan en un desempate por índice o `id`.
- [ ] Cero paralelismo dentro del motor. Nada de `parallelStream()`.
- [ ] Aritmética de penosidad con `double` pero comparaciones con epsilon fijo, o mejor:
      trabaja en enteros multiplicando por 100. Preferido esto último.
- [ ] La parada por tiempo rompe el determinismo. En producción se para por reloj y se
      **guarda `iteraciones_alcanzadas`**; para regenerar, se para por iteraciones.

Se persiste junto al periodo: `semilla`, `iteraciones_lahc`, `parametros_version`,
`hash_entrada`. Con eso se regenera bit a bit el horario que se aprobó en marzo.

### 6.9. Regenerar y verificar

```
POST /api/periodos/{id}/verificar-reproducibilidad
```

Recarga el `Problema` desde la versión de parámetros guardada, regenera con la semilla e
iteraciones guardadas, y compara con el horario almacenado. Devuelve `IDENTICO` o el
diff. Este endpoint es tu prueba de que el §2.1 se cumple, y es demostrable ante un
cliente o un inspector.

---

## 7. ⭐ Sistema de fichaje

### 7.1. Métodos permitidos en V1

| `APP_WEB` | Desde su móvil, con sesión iniciada. |

**Prohibido implementar biometría** (huella, reconocimiento facial). Está vetada como
método de registro de jornada en España salvo casos excepcionales que no aplican a un bar.
No la añadas ni como opción desactivada.

**Nada de geolocalización continua.** Si en V2 hace falta control anti-fraude, la vía es
validar que la petición viene de la IP pública del local o que el token QR es rotativo.
Rastrear la posición de un trabajador tiene implicaciones de RGPD que no queremos en V1.

### 7.2. Máquina de estados

Estados posibles del empleado en un momento dado:

```
FUERA ──ENTRADA──▶ TRABAJANDO ──INICIO_PAUSA──▶ EN_PAUSA
                        │                            │
                        │◀────────FIN_PAUSA──────────┘
                        │
                     SALIDA
                        ▼
                     FUERA
```

Transiciones inválidas (ENTRADA estando TRABAJANDO, SALIDA estando FUERA...) se rechazan
con HTTP 409 y un mensaje claro: *"Ya tienes una entrada registrada a las 16:02. ¿Querías
fichar la salida?"* No las guardes como fichajes erróneos.

El estado se deriva del último fichaje válido del empleado. No se guarda en una columna.

### 7.3. Cadena de hash

```java
public static String calcularHash(String hashAnterior, long empleadoId, String tipo,
                                  Instant instanteUtc, String metodo, long secuencia) {
    String payload = String.join("|",
        hashAnterior,
        Long.toString(empleadoId),
        tipo,
        Long.toString(instanteUtc.toEpochMilli()),
        metodo,
        Long.toString(secuencia)
    );
    return HexFormat.of().formatHex(
        MessageDigest.getInstance("SHA-256").digest(payload.getBytes(UTF_8)));
}
```

- Una cadena **por empleado**. `secuencia` empieza en 1.
- El primer fichaje de un empleado usa `hash_anterior = "0".repeat(64)`.
- La inserción va dentro de una transacción con bloqueo sobre la última fila del empleado
  (`SELECT ... FOR UPDATE`) para evitar carreras en la secuencia.
- El payload no incluye campos mutables. La tabla es INSERT-only de todos modos, pero
  esto lo hace robusto ante cambios futuros de esquema.

**Endpoint de verificación de integridad:**

```
GET /api/fichajes/integridad?empleadoId={id}&desde={fecha}&hasta={fecha}
```

Recorre la cadena y devuelve `INTEGRA` o el primer punto de ruptura. Ejecútalo también en
una tarea programada nocturna y registra el resultado. Es tu prueba documental.

### 7.4. Correcciones

Se van a olvidar de fichar la salida el segundo día. Sin flujo de corrección los datos son
basura en una semana y el informe de horas no vale nada — que es justo lo que vendemos.

Flujo:

1. El empleado (o el encargado) crea una `solicitud_correccion` con motivo obligatorio.
2. El encargado la aprueba o la rechaza.
3. Si se aprueba, se **inserta un fichaje nuevo** con `metodo = CORRECCION`,
   `sustituye_a_id` apuntando al original (si lo hay) y
   `correccion_solicitud_id` apuntando a la solicitud. El original **no se toca**.
4. Se recalcula la jornada afectada.
5. Se registra en `audit_log`.

El fichaje original sigue existiendo y sigue siendo visible en el historial detallado,
marcado como sustituido. La derivación de "sustituido" se hace por la existencia de una
fila que lo referencia, no por una columna de estado — así la tabla sigue siendo
estrictamente INSERT-only.

Un empleado nunca puede aprobar su propia corrección, aunque sea encargado.

### 7.5. Cálculo de jornadas

Servicio `CalculadorJornada`. Recalculable desde cero para cualquier rango.

Algoritmo:
1. Cargar los fichajes válidos del empleado ordenados por `instante_utc`, del día D menos
   un margen de 12 h hasta D más 12 h (para capturar turnos que cruzan medianoche).
2. Excluir los que tengan una corrección que los sustituya; incluir las correcciones.
3. Emparejar ENTRADA→SALIDA y INICIO_PAUSA→FIN_PAUSA.
4. `minutos_trabajados` = tiempo entre entrada y salida menos pausas.
5. La jornada se imputa **al día de la ENTRADA**, aunque la salida sea del día siguiente.
   Es la convención habitual en hostelería y es la que espera la gestoría.
6. Si hay una ENTRADA sin SALIDA y han pasado más de 16 h: `estado = INCOMPLETA` y se
   genera una alerta. **No autocierres nunca.** Inventar una hora de salida es
   exactamente el tipo de dato que invalida un registro ante una inspección.
7. `minutos_planificados` sale de las asignaciones publicadas de ese día;
   `desviacion_minutos` es la diferencia.

Se recalcula: al insertar un fichaje, al aprobar una corrección, y en un job nocturno de
seguridad que recalcula los últimos 7 días.

---

## 8. API REST

Prefijo `/api`. JSON. Errores con `application/problem+json` (RFC 7807).

### Autenticación
```
POST   /api/auth/login                    → {token, refreshToken, rol, empleadoId}
POST   /api/auth/refresh
POST   /api/auth/logout
GET    /api/auth/yo                       → perfil del usuario actual
```

### Empleados y configuración (ENCARGADO, DUENO)
```
GET    /api/empleados                     ?localId=&activo=
POST   /api/empleados
GET    /api/empleados/{id}
PUT    /api/empleados/{id}
DELETE /api/empleados/{id}                → borrado lógico
PUT    /api/empleados/{id}/competencias
PUT    /api/empleados/{id}/disponibilidad
PUT    /api/empleados/{id}/patron-fijo
PUT    /api/empleados/{id}/pin

GET    /api/locales/{id}/tipos-turno
POST   /api/locales/{id}/tipos-turno
GET    /api/locales/{id}/cobertura         → la rejilla semanal
PUT    /api/locales/{id}/cobertura
GET    /api/locales/{id}/festivos
PUT    /api/locales/{id}/festivos
GET    /api/locales/{id}/reglas
PUT    /api/locales/{id}/reglas            → crea nueva versión de parámetros
```

### Ausencias
```
GET    /api/ausencias                     ?empleadoId=&desde=&hasta=
POST   /api/ausencias
DELETE /api/ausencias/{id}
```

### Planificación
```
GET    /api/periodos                      ?localId=&estado=
POST   /api/periodos                      → crea BORRADOR vacío
GET    /api/periodos/{id}                 → periodo + asignaciones + incidencias
POST   /api/periodos/{id}/generar         → {semilla?, usarLahc?, presupuestoMs?}
POST   /api/periodos/{id}/optimizar       → solo Fase B sobre lo que ya hay
GET    /api/periodos/{id}/desglose        → explicación de la puntuación
POST   /api/periodos/{id}/asignaciones    → asignación manual, valida en vivo
DELETE /api/periodos/{id}/asignaciones/{aid}
POST   /api/periodos/{id}/validar         → devuelve incidencias sin persistir
POST   /api/periodos/{id}/publicar        → {advertenciaLegalAceptada: bool}
POST   /api/periodos/{id}/verificar-reproducibilidad
GET    /api/periodos/{id}/exportar        ?formato=csv|pdf
```

Endpoint clave para el editor manual:
```
POST   /api/periodos/{id}/simular-asignacion
       body: {fecha, tipoTurnoId, competenciaId, empleadoId}
       → {viable: bool, violaciones: [...], deltaPuntuacion: int}
```
Se llama al pasar el ratón o al seleccionar en el desplegable, antes de confirmar. Es lo
que hace que el encargado vea *"esto deja a Marta con 11 h de descanso, el mínimo son 12"*
en el momento, no después de guardar.

### Vista del empleado
```
GET    /api/mi/turnos                     ?desde=&hasta=
GET    /api/mi/horas                      ?mes=
GET    /api/mi/penosidad                  → mi saldo y la media del equipo
GET    /api/mi/fichajes                   ?desde=&hasta=
GET    /api/mi/fichajes/exportar          → su propio registro (es un derecho)
GET    /api/mi/estado-fichaje             → FUERA | TRABAJANDO | EN_PAUSA
```

### Fichaje
```
POST   /api/fichajes                      {tipo, metodo, tokenQr?}
POST   /api/fichajes/pin                  {localId, pin, tipo}
GET    /api/fichajes                      ?empleadoId=&desde=&hasta=  (ENCARGADO)
GET    /api/fichajes/integridad           ?empleadoId=&desde=&hasta=
POST   /api/correcciones                  {fichajeOriginalId?, tipo, instantePropuesto, motivo}
GET    /api/correcciones                  ?estado=PENDIENTE
POST   /api/correcciones/{id}/aprobar
POST   /api/correcciones/{id}/rechazar    {comentario}
```

### Informes
```
GET    /api/informes/horas                ?localId=&mes=  → por empleado
GET    /api/informes/horas/exportar       ?formato=csv|pdf
GET    /api/informes/desviaciones         ?localId=&mes=  → quien va corto o pasado
GET    /api/informes/jornada-oficial      ?empleadoId=&mes=  → formato inspección
```

---

## 9. Frontend

Servido como estático desde `src/main/resources/static/`. Módulos ES nativos, sin
bundler. Tres áreas:

### 9.1. Panel del encargado (`/admin`)

| Pantalla | Contenido |
|---|---|
| Plantilla | Tabla de empleados, alta/edición, competencias, disponibilidad, patrón fijo |
| Configuración | Turnos, rejilla de cobertura semanal, festivos, reglas de convenio, pesos |
| Horario | **La pantalla principal.** Rejilla empleados × días. Editar por clic + desplegable |
| Fichajes | Historial por empleado, correcciones pendientes, verificación de integridad |
| Horas | Trabajadas vs. contrato por empleado y mes, desviaciones, exportar |

**Sobre el editor de horario:** en V1 **no hagas arrastrar y soltar**. Consume dos semanas
en JS vanilla y no aporta nada frente a una celda con un desplegable. Clic en celda →
lista de empleados ordenada por idoneidad, con los inviables marcados en rojo y el motivo
al pasar el ratón. Drag & drop es V1.1.

Antes de publicar, un semáforo de incidencias:
- 🔴 Bloqueante: violación legal → requiere aceptación expresa de la advertencia
- 🟠 Advertencia: posición sin cubrir, horas fuera de contrato
- 🔵 Info: preferencias no respetadas, calidad subóptima

### 9.2. Vista del empleado (`/`)

Móvil primero. Cinco cosas y nada más:
1. **Mi próximo turno**, grande, arriba del todo.
2. **Botón de fichar**, que cambia según el estado (Fichar entrada / Iniciar pausa /
   Volver de la pausa / Fichar salida).
3. **Mis turnos** del mes.
4. **Mis horas**: trabajadas vs. contrato este mes.
5. **Mi saldo de penosidad** frente a la media del equipo.

El punto 5 parece cosmético y es de lo más valioso del producto: es lo que convierte
*"el encargado me tiene manía"* en *"me tocaba a mí, lo veo en la pantalla"*.

### 9.4. Dirección de diseño

El contexto de uso manda: esto se usa **detrás de una barra, con prisa, con las manos
mojadas, y a veces con poca luz**. De ahí salen las decisiones, no de una paleta bonita:

- **Objetivos táctiles grandes.** El botón de fichar ocupa un tercio de la pantalla del
  móvil. Mínimo 56 px de alto en cualquier control del terminal.
- **Contraste alto de verdad.** Nada de gris sobre gris. Se lee de reojo.
- **Estado antes que decoración.** La pantalla del empleado debe responder a "¿qué hago
  ahora?" en menos de un segundo. Un solo botón principal, siempre el mismo sitio.
- **Densidad en el panel, aire en el móvil.** El encargado quiere ver el mes entero de un
  vistazo; el empleado quiere ver una cosa.
- **Colores con significado, no de adorno.** Verde/ámbar/rojo se reservan para estado de
  fichaje y severidad de incidencias. Nada más los usa.
- **Cero animación innecesaria.** Una confirmación de fichaje clara y estática vale más
  que una transición elegante.
- **Suelo de calidad sin anunciarlo:** responsive hasta 360 px, foco de teclado visible,
  `prefers-reduced-motion` respetado, contraste AA.

**Sobre los textos de la interfaz:** voz activa, en el idioma del usuario final, no en el
del sistema. "Fichar salida", no "Registrar evento de salida". Los errores dicen qué pasó
y cómo arreglarlo: *"No has fichado la salida del viernes. Solicita una corrección."*, no
*"Error: jornada incompleta"*. Una acción mantiene el mismo nombre en todo el flujo: si el
botón dice "Publicar", el aviso dice "Horario publicado".

---

## 10. Seguridad y multi-tenant

### Aislamiento por tenant

- `tenant_id` en el JWT.
- Un `TenantContext` con `ThreadLocal`, poblado por un filtro de servlet.
- **Todos** los repositorios extienden una base que aplica el filtro. La forma robusta es
  un filtro de Hibernate (`@FilterDef` / `@Filter`) activado en un interceptor, no confiar
  en que cada query lleve el `WHERE tenant_id = ?`.
- Test obligatorio: crear dos tenants con datos, autenticarse como uno, verificar que
  ningún endpoint devuelve datos del otro. Que corra en CI.

### Autorización

- `@PreAuthorize` por rol en cada endpoint.
- Los endpoints `/api/mi/*` filtran **siempre** por el `empleadoId` del token, nunca por
  un parámetro. Un empleado no puede leer los fichajes de otro cambiando un id en la URL.
- Un encargado solo ve los locales que tiene asignados.

### Datos personales

- Contraseñas con BCrypt. PINs con BCrypt también, no en claro ni con hash simple.
- No registrar datos personales en los logs de aplicación. IDs sí, nombres y NIF no.
- Endpoint de exportación de datos personales del empleado (derecho de acceso RGPD).

### Copias de seguridad

Documenta en el README: `mysqldump` diario a almacenamiento externo, retención 30 días, y
**un procedimiento de restauración probado**. No es opcional: estamos custodiando
registros de jornada que legalmente hay que conservar 4 años. Perder la base de datos no
es "perder datos de una app", es poner al cliente en riesgo de sanción.

---

## 11. Testing

### Prioridad de cobertura

| Componente | Objetivo | Por qué |
|---|---|---|
| `motor/validador/` | **100 %** | Si el validador está mal, el mejor optimizador genera horarios ilegales muy eficientemente |
| `motor/evaluador/` | **100 %** | La coherencia delta/completo es crítica |
| `fichaje/` cadena de hash | **100 %** | Es la prueba documental |
| `CalculadorJornada` | **100 %** | Turnos que cruzan medianoche, correcciones, jornadas incompletas |
| `motor/construccion/`, `motor/mejora/` | Alta | Tests de propiedad |
| Resto | Razonable | — |

### Tests que tienen que existir

**Determinismo:**
```java
@Test void mismaSemillaMismoResultado() {
    var r1 = generador.generar(problema, params);   // semilla 42
    var r2 = generador.generar(problema, params);   // semilla 42
    assertThat(r1.asignacionesSerializadas()).isEqualTo(r2.asignacionesSerializadas());
}

@Test void deterministaTras100Ejecuciones() { /* el mismo, 100 veces */ }
```

**Coherencia delta:**
```java
@Test void evaluarDeltaCoincideConEvaluarCompleto() {
    // 10.000 movimientos aleatorios; tras cada uno, comparar la puntuación
    // mantenida incrementalmente con un recálculo completo desde cero.
}
```

**Nunca falla:**
```java
@Test void problemaImposibleDevuelveHorarioConHuecos() {
    // 2 empleados, cobertura que necesita 8. No debe lanzar excepción.
    var r = generador.generar(problemaImposible, params);
    assertThat(r.horario()).isNotNull();
    assertThat(r.posicionesSinCubrir()).isNotEmpty();
}
```

**Propiedad — legalidad:**
```java
@Test void ningunHorarioGeneradoVioolaRestriccionesDuras() {
    // 200 problemas generados aleatoriamente (con semilla fija para el generador
    // de problemas); validar cada horario resultante contra TODAS las reglas duras.
}
```

**Propiedad — equidad:**
```java
@Test void laDesviacionDePenosidadNoCreceConElTiempo() {
    // Simular 6 periodos consecutivos con la misma plantilla.
    // La desviación típica de la penosidad acumulada debe mantenerse o bajar.
}
```

**Fichaje:**
- Cadena de hash íntegra tras 1.000 fichajes.
- El trigger de UPDATE lanza error.
- El trigger de DELETE lanza error.
- Detección de manipulación: modificar una fila por SQL directo (desactivando triggers) y
  verificar que el endpoint de integridad la detecta.
- Transiciones de estado inválidas devuelven 409.
- Concurrencia: 50 fichajes simultáneos del mismo empleado no rompen la secuencia.

**Jornadas:**
- Turno 22:00–06:00 se imputa al día de la entrada.
- Corrección aprobada recalcula correctamente.
- Entrada sin salida a las 17 h → `INCOMPLETA`, sin autocierre.
- Cambio de hora (último domingo de marzo y de octubre) no descuadra los minutos.

**Multi-tenant:** ningún endpoint filtra datos entre tenants.

### Datos de prueba

Crea un perfil `demo` con un bar realista: 9 empleados (3 fijos de mañana, 6 rotativos),
4 competencias, 4 tipos de turno incluido uno partido, cobertura que sube el fin de semana,
2 empleados a tiempo parcial, y un mes de fichajes con algunos olvidos. Sirve para
desarrollo, para tests de integración y para enseñárselo a un bar piloto.

---

## 12. Plan de construcción por fases

Cada fase termina con sus tests verdes antes de empezar la siguiente. **No adelantes el
motor: es la parte divertida y no es la que da valor primero.**

### Fase 0 — Cimientos
- Proyecto Maven, Docker Compose (MySQL + app), Flyway con todo el esquema.
- Entidades, repositorios con filtro de tenant, DTOs.
- Auth con JWT y los tres roles.
- CRUD de empleados, locales, turnos, cobertura, festivos, reglas, ausencias.
- `audit_log` funcionando con un aspecto.
- **Criterio:** puedo dar de alta un bar completo por API y el aislamiento de tenants pasa.

### Fase 1 — Validador y evaluador
- `Problema`, `Solucion`, `Puntuacion`.
- Las 10 restricciones duras, cada una con sus tests.
- Cálculo de penosidad.
- Las 9 restricciones blandas y el `Desglose`.
- `evaluar` completo y `evaluarDelta`, con el test de coherencia.
- **Criterio:** puedo pasarle un horario cualquiera y me dice si es legal y cuánto vale,
  con el desglose. Todavía no genera nada.

### Fase 2 — Generación Fase A + panel
- Patrones fijos, construcción greedy con orden por escasez.
- Endpoints de generar, validar, asignar manual, simular, publicar.
- Panel del encargado: plantilla, configuración, rejilla de horario editable, semáforo.
- Export CSV/PDF del horario.
- **Criterio:** un encargado genera un mes, lo retoca, lo publica. **Ya hay producto
  vendible.**

### Fase 3 — Fichaje e historial
- Cadena de hash, máquina de estados, los tres métodos.
- Triggers de inmutabilidad, endpoint de integridad, job nocturno.
- Solicitudes de corrección y su aprobación.
- `CalculadorJornada` y recálculo.
- Vista del empleado y terminal de tablet.
- **Criterio:** un mes de fichajes reales con olvidos y correcciones produce un informe de
  horas correcto, y la cadena verifica íntegra.

### Fase 4 — Informes y calidad
- Informe de horas trabajadas vs. contrato, desviaciones, export para gestoría.
- Formato de jornada oficial para inspección.
- Fase B (LAHC) con los cuatro movimientos, botón "optimizar".
- Endpoint de verificación de reproducibilidad.
- **Criterio:** la gestoría de un bar piloto acepta el CSV sin retoques.

### Fase 5 — Puesta en producción
- Despliegue con Docker Compose + Caddy en el VPS.
- Copias de seguridad automáticas y restauración probada.
- Textos legales enlazados (los redacta el equipo, no el código).
- Datos de demo y guion de alta de un cliente nuevo.

---

## 13. Convenciones de código

- **Java 21**: records para DTOs y objetos de valor, `sealed` donde aporte, pattern
  matching en switch. Nada de Lombok — los records cubren el 90 % del caso.
- **Nombres en español** en el dominio (`Empleado`, `Asignacion`, `penosidad`), igual que
  el resto del proyecto. Términos técnicos en inglés (`Repository`, `Service`, `hash`).
- **Inyección por constructor**, siempre. Nada de `@Autowired` en campos.
- **Sin `null` en el dominio.** `Optional` en los retornos de repositorio; en el motor,
  centinelas explícitos (`-1` para "sin asignar") documentados.
- **Excepciones de dominio propias**, mapeadas a `ProblemDetail` en un
  `@RestControllerAdvice`. Nunca `RuntimeException` pelada.
- **Fechas**: `LocalDate` para días, `Instant` para instantes de fichaje, `LocalTime` para
  horas de turno. **`Instant` en la base de datos siempre en UTC**, con la zona guardada
  aparte. Ojo con Canarias: la aplicación tendrá locales en husos distintos.
- **Comentarios**: explican el *porqué*, no el *qué*. En el motor, cada heurística lleva
  un comentario explicando la razón de la decisión — el yo de dentro de seis meses lo va
  a agradecer.
- **Commits**: conventional commits, en español o inglés pero consistente.

---

## 14. Fuera de alcance del V1

No implementes nada de esto aunque parezca fácil o lo pida el flujo:

| Fuera | Cuándo |
|---|---|
| Cambios de turno entre empleados | V1.1 — lo primero que se añade tras el primer piloto |
| Solicitud de vacaciones por el empleado | V1.1 |
| Arrastrar y soltar en el horario | V1.1 |
| Notificaciones push / PWA offline | V2 — email basta |
| Plantillas cíclicas de rotación | V2 |
| Motor de convenios con reglas dinámicas | V2 — en V1 el set de códigos es fijo |
| Multi-local en la interfaz | V2 — pero `local_id` está en el esquema desde ya |
| Previsión de demanda, analítica | V2 |
| Integración con software de nóminas | V2 — CSV y listo |
| Facturación y suscripciones | Se factura a mano con 5 clientes |
| Registro público / onboarding automático | Se da de alta a mano y así hablas con cada cliente |
| **Nóminas** | **Nunca.** Pozo sin fondo de responsabilidad legal |
| **TPV, inventario, reservas, escandallos** | **Nunca en este producto** |
| **Biometría en el fichaje** | **Nunca.** Vetada legalmente |
| **LLMs generando horarios** | **Nunca.** Ver §2.1 |

---

## 15. Recordatorios sobre el ámbito legal

La aplicación **ayuda a cumplir** la normativa; no garantiza el cumplimiento. El obligado
es la empresa cliente, no el software. Esto debe reflejarse en:

- Las condiciones de servicio.
- Un aviso visible al aceptar una advertencia legal al publicar un horario.
- Los textos de la interfaz: "esta asignación incumple el descanso mínimo de 12 h
  (art. 34.3 ET)", no "esto es ilegal".

Las referencias legales que aparecen en `regla_convenio.referencia_legal` se muestran al
usuario. Que estén bien es importante: son el argumento de que el sistema sabe lo que hace.

El convenio colectivo de hostelería es **provincial**. Los valores por defecto de las
reglas son los mínimos del Estatuto de los Trabajadores; el convenio puede ser más
favorable al trabajador, nunca menos. Por eso los valores son configurables por local y
por eso `local.provincia` está en el esquema desde el principio.

Antes de cobrar al primer cliente hace falta, y esto no lo genera el código: contrato de
encargado del tratamiento (RGPD), política de privacidad, aviso legal y condiciones de
servicio. Que los revise un profesional.

---

## 16. Cómo trabajar en este repositorio

- Antes de implementar una fase, relee la sección correspondiente de este documento.
- Si una decisión de este documento te parece equivocada al implementarla, **dilo antes de
  desviarte**. Varias de estas decisiones tienen razones que no son obvias desde el código.
- Tests primero en `motor/validador/`, `motor/evaluador/` y `fichaje/`. En el resto, como
  prefieras.
- Cada PR o tanda de trabajo deja los tests verdes y actualiza este documento si cambia
  una decisión de arquitectura.
- Ante la duda entre "hacerlo bien" y "hacerlo ahora": en el motor, el validador y el
  fichaje, hazlo bien. En la interfaz y el CRUD, hazlo ahora.
