# Recetario

App web instalable (móvil y ordenador) con las recetas de Miguel. Funciona sin conexión.

- Buscador, categorías, favoritas y filtros de nutrición.
- Raciones ajustables: las cantidades se recalculan solas.
- Modo cocina paso a paso, con temporizadores que avisan con sonido y vibración.
- Menú de la semana con totales de calorías y proteína por día.
- Lista de la compra por secciones del súper, que suma ingredientes repetidos y aparta lo que siempre tienes en casa.
- «Con lo que tengo»: recetas que encajan con lo que hay en la nevera.
- Crear, editar y pegar recetas desde la app; fotos, valoración y notas propias.
- Sincronización opcional entre dispositivos, fotos incluidas.
- Objetivo diario de proteína y calorías, y menú de la semana que se rellena solo.
- Batch cooking: varias recetas ordenadas en un solo plan.
- Alérgenos detectados por ingredientes, filtro «Aptas para mí» y sustituciones.
- Caducidades en «Con lo que tengo», con aviso en la portada.
- Modo cocina con la pantalla siempre encendida y control por voz.
- Compartir una receta como imagen, PDF o texto, y leer recetas desde una foto.

## Instalarla

- **iPhone / iPad:** abre la web en Safari → botón Compartir → «Añadir a pantalla de inicio».
- **Android:** abre la web en Chrome → «Instalar app» (o menú ⋮ → «Instalar aplicación»).
- **Ordenador (Chrome / Edge):** icono de instalar en la barra de direcciones, o el botón «Instalar app» de la propia web.

## Cómo se actualiza

Todas las recetas están en `recetas.json`. Al cambiar ese archivo en este repositorio, GitHub Pages publica la nueva versión en un minuto o dos, y la app la recoge la próxima vez que se abra con conexión. No hace falta reinstalar nada.

Favoritas y lista de la compra se guardan en cada dispositivo.

## Crear y editar recetas desde la app

- **Nueva receta** (en la portada) y **Editar** / **Borrar** (al pie de cada receta).
- Esos cambios se guardan en el dispositivo, encima de `recetas.json`: las recetas que no toques siguen actualizándose desde este repositorio. En una receta editada, «Volver a la original» descarta tus cambios.
- **Exportar copia** (al final de la portada) descarga todas tus recetas en un `.json`. Sirve para pasarlas a otro dispositivo con **Importar copia** o para hacerlas permanentes para todos: sube ese archivo aquí como `recetas.json`.

## Lista de la compra

Al pulsar «A la compra» en una receta, sus ingredientes van a la lista. Se puede ver **por sección del súper** (fruta y verdura, carnicería, pescadería, lácteos, panadería, pasta y legumbres, conservas, desayuno y dulce, aceite y especias, bebidas, congelados), en el orden en que se suele recorrer la tienda, o **por receta**. La sección se deduce del texto del ingrediente con las reglas de `PASILLOS` en `index.html`.

## Sincronizar entre dispositivos (opcional)

Sin esto, cada móvil u ordenador guarda sus propios datos. Para compartirlos (favoritas, compra, menú, notas, objetivo y recetas creadas o editadas; las fotos, con el paso extra de más abajo) hace falta un proyecto gratuito de [Supabase](https://supabase.com):

1. Crea una cuenta y un proyecto nuevo (plan gratuito).
2. En el proyecto, abre **SQL Editor**, pega esto y pulsa **Run**:

   ```sql
   create table if not exists recetario (
     codigo text primary key,
     datos jsonb not null,
     actualizado timestamptz not null default now()
   );
   alter table recetario enable row level security;  -- sin políticas: nadie lee la tabla directamente

   create or replace function recetario_leer(p_codigo text) returns jsonb
   language sql security definer set search_path = public as $$
     select jsonb_build_object('datos', datos, 'actualizado', actualizado)
     from recetario where codigo = p_codigo and length(p_codigo) >= 20
   $$;

   create or replace function recetario_guardar(p_codigo text, p_datos jsonb) returns timestamptz
   language plpgsql security definer set search_path = public as $$
   declare t timestamptz;
   begin
     if length(p_codigo) < 20 then raise exception 'código demasiado corto'; end if;
     insert into recetario (codigo, datos, actualizado) values (p_codigo, p_datos, now())
     on conflict (codigo) do update set datos = excluded.datos, actualizado = now()
     returning actualizado into t;
     return t;
   end $$;

   revoke all on function recetario_leer(text), recetario_guardar(text, jsonb) from public;
   grant execute on function recetario_leer(text), recetario_guardar(text, jsonb) to anon;
   ```
3. Copia la dirección y la clave del proyecto. Lo más fácil es el botón **Connect** de arriba en el panel del proyecto, que muestra las dos. También están en **Project Settings** (la rueda dentada de abajo a la izquierda):
   - **Data API → Project URL**: la dirección, del tipo `https://abcd1234.supabase.co`.
   - **API Keys → Publishable key**: la clave, que empieza por `sb_publishable_`. En proyectos antiguos es la **anon public** de la pestaña «Legacy API Keys» y empieza por `eyJ`. No uses nunca la *secret* ni la *service_role*.
4. En la app, abre **Ajustes**, pega la URL y la clave, deja el código vacío y pulsa **Conectar**.
5. Pulsa **Copiar enlace para otro dispositivo** y abre ese enlace en el otro móvil u ordenador.

Cómo funciona: cada dispositivo sube sus datos un segundo y medio después de cada cambio y descarga los del servidor al abrir la app; si hay dos versiones, gana la más reciente. Quien tenga el enlace (que incluye el código) puede ver y cambiar los datos del recetario, así que no lo publiques.

### Fotos (opcional)

Para que las fotos también pasen de un dispositivo a otro, ejecuta además esto en el **SQL Editor** de Supabase. Sin este paso, todo lo demás se sincroniza igual y las fotos se quedan en cada dispositivo.

```sql
create table if not exists recetario_fotos (
  codigo text not null,
  id text not null,
  dato text not null,
  actualizado timestamptz not null default now(),
  primary key (codigo, id)
);
alter table recetario_fotos enable row level security;

create or replace function recetario_fotos_lista(p_codigo text) returns jsonb
language sql security definer set search_path = public as $$
  select coalesce(jsonb_object_agg(id, (extract(epoch from actualizado) * 1000)::bigint), '{}'::jsonb)
  from recetario_fotos where codigo = p_codigo and length(p_codigo) >= 20
$$;

create or replace function recetario_foto_leer(p_codigo text, p_id text) returns text
language sql security definer set search_path = public as $$
  select dato from recetario_fotos where codigo = p_codigo and id = p_id and length(p_codigo) >= 20
$$;

create or replace function recetario_foto_guardar(p_codigo text, p_id text, p_dato text) returns bigint
language plpgsql security definer set search_path = public as $$
declare t timestamptz;
begin
  if length(p_codigo) < 20 then raise exception 'código demasiado corto'; end if;
  if p_dato is null then
    delete from recetario_fotos where codigo = p_codigo and id = p_id;
    return null;
  end if;
  if length(p_dato) > 3000000 then raise exception 'foto demasiado grande'; end if;
  insert into recetario_fotos (codigo, id, dato, actualizado) values (p_codigo, p_id, p_dato, now())
  on conflict (codigo, id) do update set dato = excluded.dato, actualizado = now()
  returning actualizado into t;
  return (extract(epoch from t) * 1000)::bigint;
end $$;

revoke all on function recetario_fotos_lista(text), recetario_foto_leer(text, text), recetario_foto_guardar(text, text, text) from public;
grant execute on function recetario_fotos_lista(text), recetario_foto_leer(text, text), recetario_foto_guardar(text, text, text) to anon;
```

En **Ajustes** verás «Las fotos se sincronizan con tus otros dispositivos» cuando esté activo.

## Leer recetas de una foto

En «Nueva receta» → «Pegar el texto de una receta» → **Leer de una foto**. Usa [Tesseract.js](https://tesseract.projectnaptha.com/), que se descarga la primera vez (hace falta conexión) y lee la foto en el propio móvil: la imagen no se envía a ningún servidor. Funciona bien con letra impresa y regular con letra a mano.

## Nutrición

Cada receta puede llevar un campo `nutricion` por ración:

```json
"nutricion": { "kcal": 420, "proteina": 36, "hidratos": 47, "grasa": 8, "fibra": 16, "estimada": true, "porcion": "por ración" }
```

`estimada: true` indica que los valores se han calculado a partir de los ingredientes y son orientativos; `porcion` es opcional (p. ej. «por 5 croquetas»). Con estos datos la portada filtra por **Proteicas** (≥ 30 g de proteína), **Ligeras** (≤ 450 kcal), **Bajas en hidratos** (≤ 20 g) y **Ricas en fibra** (≥ 8 g), ordena por proteína, calorías o fibra, y el buscador entiende palabras como «proteica» o «ligera».

## Archivos

- `index.html` — la app.
- `recetas.json` — las recetas.
- `manifest.webmanifest`, `icons/` — nombre e iconos para instalarla.
- `sw.js` — permite usarla sin conexión.
