# ProblemasConSoluciones

Un asistente de IA que parte de **tus tareas del día a día**, no de las novedades.

Cada semana sale una IA "que lo va a cambiar todo" y te deja la sensación de que
vas tarde. Esa sensación es mentira. No necesitas dominar todas las herramientas:
necesitas mirar **tus** problemas y saber que, para algunos, hoy existe una
solución con IA. Para el resto, ignorar el ruido.

Esta skill hace justo eso. Le cuentas todo lo que haces en tu día a día y te
ayuda a decidir, con tu propio criterio, **dónde te compensa meter IA y dónde no**.

---

## Para quién es

Para gente que trabaja casi todo el día en el ordenador y no es técnica: dueños
de negocio, autónomos, profesionales y pymes que quieren ganar tiempo sin
volverse locos persiguiendo cada herramienta nueva.

## Qué hace

1. Le sueltas **todas** tus tareas repetitivas o pesadas.
2. Entiende el conjunto y agrupa las que van juntas.
3. Te hace un mapa de propuestas, cada una clasificada en:
   - **Comprar tiempo** (automatizar lo repetitivo),
   - **Nueva capacidad** (hacer algo que no sabías),
   - **No compensa** (déjalo como está),
   - **Sin IA** (lo resuelve mejor una función que ya tienes).
4. Cuando una te interesa, baja al detalle: qué **permisos** necesita, si es
   **seguro**, y si tienes que **verificar a mano** lo que la IA produzca.
5. Tú decides. Cierra con un solo siguiente paso pequeño.

## Qué NO hace

- No te monta las automatizaciones por ti: te orienta para que decidas.
- No te recomienda herramientas por estar de moda.
- No promete ingresos ni "hazte rico con la IA". Cero humo.

---

## Cómo instalarla

La skill es la carpeta `problemas-con-soluciones/` (dentro va el archivo
`SKILL.md`). Tienes tres maneras de usarla:

### 1. Con Claude Code (manual, la más sencilla)

Copia la carpeta `problemas-con-soluciones/` dentro de tu carpeta de skills:

- Para tenerla en **todos** tus proyectos: `~/.claude/skills/`
  (en Windows: `C:\Users\TU_USUARIO\.claude\skills\`)
- Para un proyecto concreto: `.claude/skills/` dentro de ese proyecto.

Reinicia Claude Code y ya está disponible.

### 2. Con Claude Code (rápido, si está en GitHub)

```
npx skills add marcgarciaseo/skill-problemas-con-soluciones@problemas-con-soluciones
```

(Cambia `marcgarciaseo/skill-problemas-con-soluciones` por el nombre real de tu
repositorio cuando la subas.)

### 3. Con ChatGPT/Codex u otro asistente

Abre `problemas-con-soluciones/SKILL.md`, copia todo su contenido y pégalo como
**instrucciones del asistente** (system prompt) o al principio de la conversación.
Funciona igual: es solo texto.

---

## Cómo usarla

Una vez instalada, escribe algo así:

> "Estas son las tareas de mi día a día que se me hacen repetitivas o pesadas: ..."

Y deja que te guíe. Si no sabes por dónde empezar, dile "quiero usar la IA pero
no sé en qué" y te hará preguntas.

---

## Licencia

MIT. Úsala, modifícala y compártela libremente. Ver [LICENSE](LICENSE).

---

## De dónde sale

La ha creado **Marc García** para **La Tribu Local**, la comunidad de SEO local
e IA en español. Si quieres aprender a usar la IA y el SEO local para tu negocio,
toda la info está en **[latribulocal.com](https://latribulocal.com)**.
