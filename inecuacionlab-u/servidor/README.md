# Activar salas en línea y evaluación con Gemini (InecuaciónLab U)

La OVA funciona sin servidor: modo individual, por turnos en el mismo dispositivo (2 a 8 jugadores) y evaluación de la justificación con una rúbrica local. Para activar las **salas en línea de hasta 8 jugadores** y la **evaluación con Gemini** se usa Supabase (plan gratuito).

## 1. Crear el proyecto en Supabase
1. Cree una cuenta en https://supabase.com y un proyecto nuevo (plan Free).
2. En *Project Settings → API* copie la **Project URL** y la **anon public key**.
   La anon key es pública por diseño; puede ir en la página.

Las salas usan *Realtime* (Broadcast + Presence), que no necesita tablas.

## 2. Clave de Gemini (solo en el servidor)
1. Cree una clave en https://aistudio.google.com/apikey.
2. **Nunca** la pegue en `index.html`. Guárdela como secreto del servidor:

```bash
npm i -g supabase
supabase login
supabase link --project-ref SU_REF
supabase secrets set GEMINI_API_KEY=su_clave
supabase functions deploy evaluar-justificacion --no-verify-jwt
```

(Ejecute los comandos desde la carpeta `servidor/`, que contiene `supabase/functions/evaluar-justificacion/index.ts`.)

## 3. Conectar la OVA
En `index.html`, al inicio del script, complete:

```js
const CONFIG = {
  supabaseUrl: 'https://SU_REF.supabase.co',
  supabaseAnonKey: 'SU_ANON_KEY',
  evalUrl: 'https://SU_REF.supabase.co/functions/v1/evaluar-justificacion'
};
```

Si el servidor falla o no responde, la OVA usa automáticamente la rúbrica local.
