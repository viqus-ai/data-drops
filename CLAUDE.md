# CLAUDE.md — data-drops

## Qué es esto
Repositorio de publicación de «Viqus Data Drops»: datasets trimestrales y estructurados de noticias de IA enriquecidas con análisis NLP (sentimiento, entidades, y el doble score Hype vs Impact). Para investigadores y desarrolladores que consumen el dataset (también vía Hugging Face).

## El negocio, en cinco líneas
Es el escaparate de datos abiertos de Viqus: cada «drop» demuestra la calidad del motor de análisis y atrae usuarios con licencia CC-BY 4.0 (atribución a Viqus obligatoria). El valor está en que el esquema documentado en el README sea exacto y estable entre drops, y en que cada release quede registrada en la tabla de «Releases». Una mejora vale la pena si hace el dataset más usable (documentación, ejemplos de carga) sin alterar datos ya publicados. Los registros salen del motor de análisis de Viqus; este repo solo los publica.

## Cómo se trabaja aquí
- No hay código, build ni tests: el repo contiene el README (que es a la vez dataset card de Hugging Face, con su frontmatter YAML) y los ficheros de datos de cada drop cuando se publican.
- Verificación posible: que los ejemplos de carga del README (`datasets.load_dataset`, lectura de JSONL) sean coherentes con el esquema documentado.
- El frontmatter YAML del README es metadato de Hugging Face: si se toca, debe seguir siendo YAML válido con esas claves.

## Restricciones duras
- Los datos publicados no se editan ni se «corrigen» a mano: ningún registro se inventa, altera o borra; un drop publicado es inmutable.
- El esquema documentado (campos, tipos, enums de categoría y sentimiento, scores 1–10 del Viqus Verdict) no se cambia sin decisión del dueño.
- La licencia CC-BY 4.0 y la atribución a Viqus no se tocan.
- No se inventan cifras de releases, periodos ni conteos de registros: la tabla de Releases solo refleja drops reales.

## Commits y PRs
Mensajes en español (qué cambia y por qué); nunca se toca la rama por defecto directamente ni se fusiona nada: rama + pull request, y la fusión la decide el dueño; primera línea del cuerpo del PR en inglés `Closes #<número>`; todo PR cierra con tres líneas rellenas: «**Qué cambia y por qué:** / **Probado y descartado:** / **Queda a medias:**»; y si algo de este archivo ya no es verdad, dilo en el PR.
