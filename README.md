# Modulo panel de control

Consola operativa real-time de Danzad Malditos. Este modulo controla Firebase; los modulos de votacion publica y transmision solo escuchan y reaccionan.

## Rutas Firebase principales

- `/state`
  - `waitingRoom`, `votingOpen`, `votingEnded`
  - `currentRound`, `timerEnd`, `totalVotes`
  - `resetToken` fuerza reinicio local de clientes publicos al reiniciar ronda.
  - `stage` se usa como etapa del voto; por defecto `parejas`.

- `/participantes`
  - Estructura por participante: `id`, `numero`, `nombre`, `imagen`.
  - Esta es la ruta que escucha el modulo publico de votacion.

- `/votos`
  - Votos enviados por el modulo publico.
  - El panel los usa para consolidar cinco parejas sin participantes repetidos.

- `/voteRegistry`
  - Registro anti doble voto por dispositivo y ronda.

- `/results/currentRound`
  - Parejas consolidadas, eliminaciones, ediciones manuales y ganador.

- `/transmission/currentRound`
  - Espejo preparado para el futuro modulo de transmision.

- `/history/round_N`
  - Historial persistente al finalizar cada ronda.

## Acciones criticas

- Reiniciar votacion: limpia votos, registro anti doble voto de la ronda activa y parejas actuales. Conserva participantes e historial.
- Borrar datos: requiere contraseña `dansadmalditos26`, elimina votos, resultados, historial, registro anti doble voto y transmision. Conserva participantes.
- Finalizar ronda: guarda historial, avanza `currentRound`, limpia la ronda activa y vuelve a sala de espera.
