Sistema de Combate – Quick Attack
1. Descripción General

El sistema Quick Attack permite ejecutar una cadena de hasta 3 ataques consecutivos (combo) en función de la dirección del input del jugador.

Actualmente, se trata de una implementación en fase de prueba con soporte limitado de inputs y direcciones.

2. Entrada (Input)
Tecla asignada: J
Esta tecla activa todos los ataques del sistema Quick Attack.

3. Tipos de Ataque
3.1 Quick Attack Norte (Forward)
Dirección: Hacia adelante (Norte)
Secuencia de combo:
Quick Attack 1 (Norte)
Quick Attack 2 (Norte)
Quick Attack 3 (Norte)

Comportamiento:

Primera pulsación de J → Ejecuta Quick Attack 1 (Norte)
Pulsaciones consecutivas dentro de la ventana de combo → Ejecutan Quick Attack 2 y Quick Attack 3

3.2 Quick Attack Sur (Backward)
Dirección: Hacia atrás (Sur)
Secuencia de combo:
Quick Attack 1 (Sur)
Quick Attack 2 (Sur)
Quick Attack 3 (Sur)

Comportamiento:

Solo puede ejecutarse después de iniciar el combo con un ataque hacia el Norte
En cualquier punto del combo (1, 2 o 3):
Si el jugador hace input rápido hacia atrás (Sur) + J
Se ejecuta el ataque correspondiente en dirección Sur
4. Regla Crítica del Sistema (Restricción de Inicio)

⚠️ IMPORTANTE

Está prohibido iniciar el combo con un ataque hacia el Sur
El sistema requiere obligatoriamente un:
Quick Attack inicial hacia el Norte para activar el estado de combate

Una vez activado el combate:

Se habilita la redirección de ataques
Actualmente solo se permite redirección hacia:
Sur

Extensibilidad futura:

Izquierda
Derecha

5. Reglas del Sistema
El combo tiene un máximo de 3 ataques consecutivos
La dirección del ataque depende del input direccional al presionar J
No se puede ejecutar ningún ataque direccional sin haber iniciado el combate con ataque hacia el Norte
Se puede cambiar de dirección en medio del combo
Direcciones actualmente soportadas:
Norte
Sur

6. Estado Actual (Implementación)
Sistema en fase de prueba
Solo existe una entrada activa:
J

Ataques no implementados:

Launch Attack
Tiene placeholder visual (caja verde)
❌ No implementado
Power Attack
Tiene placeholder visual (caja verde)
❌ No implementado

7. Notas Técnicas
El ataque hacia el Norte funciona como gatillo obligatorio del sistema de combate
La lógica debe:
Bloquear cualquier intento de ataque hacia el Sur si no existe un estado de combo activo
La detección de inputs debe ser:
Sensible al contexto (estado del combo)
Priorizada por dirección y timing
El sistema está diseñado para escalar a más direcciones, aunque actualmente está restringido