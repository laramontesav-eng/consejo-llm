![Tu consejo de 5 asesores](portada-notion.png)

> **Antes de nada: ¿qué es una skill?**
>
> Una skill es un archivo con instrucciones que le das a Claude una sola vez y que él usa cada vez que lo necesitas, sin que tengas que volver a explicárselo. Piensa en ella como una receta: le dice qué hacer, en qué orden y cómo quieres el resultado, y Claude la sigue igual todas las veces. La instalas una vez en tu cuenta y se activa sola cuando escribes la palabra que la llama, en este caso «consejo».

# Tu consejo de 5 asesores: cómo instalarlo en 2 minutos

Aquí tienes la skill que uso para que Claude deje de darme la razón en todo. Una skill es como un manual que Claude sigue siempre igual: cuando le traes una decisión, en vez de contestarte él solo, monta un consejo de 5 asesores que piensan distinto, se corrigen entre ellos y un presidente te da un veredicto y un solo paso.

Te va a decir cosas que no quieres oír. Para eso está.

## Lo que necesitas

- Una cuenta de Claude de pago (Pro o superior).
- El archivo **consejo-llm.zip** de este repositorio. **No lo descomprimas**: se sube tal cual.

👉 **[Descargar consejo-llm.zip](https://github.com/laramontesav-eng/consejo-llm/raw/main/consejo-llm.zip)**

## Si usas Claude en la web o en la app (lo normal)

1. Entra en **claude.ai** y abre **Configuración** (abajo a la izquierda, en tu nombre).
2. Ve a **Capacidades**. Comprueba que está activada la opción de **ejecutar código y crear archivos**: sin eso, las skills no funcionan.
3. Entra en [claude.ai/plugins](https://claude.ai/plugins) o pulsa **Plugins** en el menú lateral.
4. Pulsa **Añadir** y después **Subir plugin**. Sí, pone plugin, pero también sirve para skills.
5. Elige el archivo **consejo-llm.zip**.
6. Comprueba que aparece **consejo-llm** en la lista y que está **activada**.

Si en tu menú pone **Personalizar** en vez de Plugins, entra ahí, ve a **Skills** y sube el archivo desde el botón **+**.

## Si usas Claude Code (en el ordenador)

1. Descomprime el .zip: te queda una carpeta que se llama **consejo-llm**.
2. Métela dentro de la carpeta de skills de Claude:
   - Windows: `C:\Users\TU-USUARIO\.claude\skills\`
   - Mac: `~/.claude/skills/`
   (Si la carpeta **skills** no existe, créala tú.)
3. Cierra Claude Code y vuelve a abrirlo.

Si usas git, también puedes copiarla directamente:

```bash
git clone https://github.com/laramontesav-eng/consejo-llm.git
cp -r consejo-llm/consejo-llm ~/.claude/skills/
```

## Si con lo anterior no te has aclarado (porque no eres técnico)

Tranquilo, hay una forma todavía más fácil: que te la instale el propio Claude.

1. Abre una conversación nueva en Claude.
2. Adjunta el archivo [SKILL.md](consejo-llm/SKILL.md) o pega el enlace de este repositorio: https://github.com/laramontesav-eng/consejo-llm
3. Escríbele: **«Instálame esta skill»**.
4. Claude te la prepara y te sale para guardarla. Dale a guardar y listo.

Si no te aparece la opción de guardarla, Claude te da el archivo listo: lo subes desde Plugins, como en la primera opción.

## Cómo se usa

Abre una conversación nueva y empieza con la palabra **consejo**, seguida de tu duda con todo el contexto que puedas. Por ejemplo:

> Consejo: estoy pensando en subir el precio de mi programa de 997 € a 1.497 €. Lo he vendido a 23 personas este año y casi todas venían de una llamada. ¿Lo subo ya o espero al siguiente lanzamiento?

Tarda un par de minutos, porque son 5 asesores, 5 revisiones y un presidente. Te llega:

- **Dónde coinciden**: lo que ven claro varios a la vez.
- **Dónde chocan**: las dos posturas, sin suavizar.
- **Lo que se le escapaba a todos**.
- **La recomendación**: una de verdad, sin «depende».
- **Lo primero que tienes que hacer**: un solo paso.

## Para sacarle partido

- Úsalo para decisiones que cuestan dinero si te equivocas: precios, qué lanzar, qué ángulo de anuncio usar, a quién contratar. Para «escríbeme un post» no sirve.
- Cuanto más contexto le des (cifras, lo que ya probaste, lo que te preocupa), menos genérico es el veredicto.
- Si lo único que buscas es que te digan que sí, no lo uses: te va a llevar la contraria.

La idea original es el LLM Council de Andrej Karpathy. Esta versión está adaptada a Claude y en español.

La decisión sigue siendo tuya. Pero ahora la tomas habiendo oído que no.

Lara · @laramontes.ia
