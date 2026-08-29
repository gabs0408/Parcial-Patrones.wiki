<html>
<body>
<!--StartFragment--><html><head></head><body><h1>4. Persistencia de Datos y Seguridad (Supabase)</h1>
<h2>4.1. Modelo de datos</h2>
<p>PostgreSQL con la extensión <strong>PostGIS</strong> habilitada. Las tablas
principales son: <code>usuarios</code>, <code>zonas</code>, <code>emergencias</code>, <code>recursos</code>,
<code>despachos</code> y <code>notificaciones</code>. Las coordenadas se almacenan como
<code>geography(Point, 4326)</code>, permitiendo cálculos reales de distancia
(<code>ST_Distance</code>, <code>ST_DWithin</code>) usados por Dispatch y Geospatial (ver
[[Microservicios]]).</p>
<p>Las migraciones SQL viven en <code>supabase/migrations/</code>, numeradas y
aplicadas en orden:</p>

Migración | Contenido
-- | --
001_schema.sql | Tablas base y extensión PostGIS
002_rls.sql | Políticas de Row Level Security
003_seed_zonas.sql | Datos semilla de las 4 ciudades
004_dispatch_function.sql | Función atómica de asignación de recursos
005_geospatial_functions.sql | Funciones de clustering y zonas aisladas


<h2>4.2. Row Level Security (RLS)</h2>
<p>Todas las tablas de negocio tienen RLS habilitado. Las políticas
garantizan:</p>
<ul>
<li>Un ciudadano solo ve y crea sus propias emergencias
(<code>creado_por = auth.uid()</code>).</li>
<li>Un operador solo ve y actualiza emergencias de su ciudad asignada.</li>
<li>Se usan funciones <code>SECURITY DEFINER</code> (<code>rol_actual()</code>,
<code>ciudad_asignada_actual()</code>) para evitar recursión infinita al
consultar la tabla de perfiles desde las propias políticas.</li>
</ul>
<p><strong>Validación:</strong> se crearon usuarios de prueba de cada rol, se
autenticaron con sus JWT reales contra la API de Supabase, y se
confirmó que cada uno solo podía ver los datos permitidos por sus
políticas — no solo se revisó la configuración, se probó el
comportamiento real.</p>
<h2>4.3. Supabase Realtime</h2>
<p>El dashboard de operadores se suscribe a cambios en la tabla
<code>emergencias</code> vía <code>postgres_changes</code>, actualizando la vista sin
necesidad de polling — cumpliendo el requisito de actualización
reactiva del enunciado. Ver [[Frontend]] para el detalle de la
implementación en el cliente.</p>
<hr>
<p>◀ [[Microservicios]] &nbsp;|&nbsp; [[Gestión de Secretos]] ▶</p></body></html><!--EndFragment-->
</body>
</html>