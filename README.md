# núcleo.

Aplicación privada de planificación personal y seguimiento de objetivos.

## Alcance acordado
- PWA para iPhone y escritorio, con modo claro, oscuro y automático.
- Semana (lunes a domingo, zona America/Argentina/Buenos_Aires), pendientes generales, selección múltiple, tareas y subtareas, categorías editables, objetivos y nueve núcleos.
- Traslado de tareas abiertas sin perder la asignación histórica; recurrencias con una instancia por período.
- Historial, notas y resultados de tareas, métricas de reflexiones, exportación y restauración.
- Google Calendar opcional para compromisos con horario; almacenar el identificador del evento y evitar duplicados.
- Reflexiones conversadas en ChatGPT: enlace privado al chat, resumen pegado manualmente, indicadores opcionales; sin API de OpenAI.
- Web Push con permiso explícito y notificaciones genéricas por defecto.
- Sin datos personales ni secretos en Git. No habilitar despliegue público sin la protección de acceso acordada.

## Identidad
Minimalismo retro 50s/60s: blanco cálido y negro cálido; detalles vivos inspirados en acabados clásicos de guitarra. Ocean Turquoise como acento principal. Icono Órbita tridimensional en negro, con diez esferas y colores de la aplicación. Tipografía de títulos de Blues Limousine (familia exacta pendiente de verificar); Manrope para interfaz y textos largos. Tokens en src/styles/tokens.css.

## Estado inicial
- Proyecto Supabase independiente; núcleo de nueve tablas creado: nucleo_owner, categories, nuclei, goals, recurrences, tasks, subtasks, week_assignments y preferences.
- RLS activado; anon sin permisos de lectura ni inserción; tabla de propietario admite una única cuenta autorizada, sin permiso de escritura desde el cliente.
- Pendiente: crear usuario mediante Auth, cerrar registro público y autorizar su UUID en nucleo_owner mediante administrador; verificar sesión autorizada y rechazo de una cuenta no autorizada.
- Pendiente: implementación frontend, alojamiento con acceso restringido, carga de datos, automatización de recurrencias y traslado, integraciones, iconos finales y pruebas.
- No se cargan tareas/reflexiones hasta validar acceso.
