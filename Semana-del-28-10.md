Se realizó la lógica de implementación del algoritmo Q, realizando una simulación que permite visualizar la ejecución del algoritmo en el ESP, pero sin tener en cuenta parametros de hardware reales (encoder y servos)

Se incluyen las bibliotecas necesarias para la funcionalidad del ESP32 y se definen constantes que representan el número de estados y acciones, así como los límites de movimiento de los servos.

`#include <stdio.h>`
`#include <stdlib.h>`
`#include <string.h>`
`#include "freertos/FreeRTOS.h"`
`#include "freertos/task.h"`
`#include "esp_system.h"`

`#define ROW_NUM 4`
`#define ACT_NUM 4`
`#define MAX_POSITION 90 // maxima posición (grados)`
`#define MIN_POSITION 0 `


Se define una estructura que contiene la tabla Q (matriz de valores de acción para cada estado) y parámetros del algoritmo como epsilon, alpha, y gamma.

`typedef struct {`
    `float Q[ROW_NUM][ACT_NUM]; // tabla Q`
    `float epsilon; // tasa de exploración`
    `float alpha; // tasa de aprendizaje`
    `float gamma; // factor de descuento`
`} Q_Agent;`

`Q_Agent agent;`

`// definición de funciones`
`void q_agent_init(Q_Agent *agent);`
`int q_agent_select_action(Q_Agent *agent, int state);`
`void q_agent_update(Q_Agent *agent, int state, int action, int reward, int next_state);`
`void mover_servos(int servo1_position, int servo2_position);`
`int encoder_signal(); // simula la señal del encoder`
`void print_q_matrix(Q_Agent *agent); // Nueva función para imprimir la matriz Q`

Funciones:
Inicialización del Agente: Inicializa la tabla Q con ceros y establece los parámetros de aprendizaje del algoritmo.

`void q_agent_init(Q_Agent *agent) {`
    `for (int s = 0; s < ROW_NUM; s++) {`
        `for (int a = 0; a < ACT_NUM; a++) {`
            `agent->Q[s][a] = 0; // Inicializa la tabla Q en ceros`
        `}`
    `}`
    `agent->epsilon = 0.1; // Tasa de exploración`
    `agent->alpha = 0.1;   // Tasa de aprendizaje`
    `agent->gamma = 0.9;   // Factor de descuento`
`}`

Selección de Acción: Selecciona una acción basándose en un enfoque de exploración-explotación. Utiliza un valor aleatorio para decidir si se explorará (escoger una acción al azar) o se explotará (elegir la acción con el mejor valor Q conocido).

`int q_agent_select_action(Q_Agent *agent, int state) {`
    `if (((float)rand() / RAND_MAX) < agent->epsilon) {`
        `return rand() % ACT_NUM; // Exploración`
    `} else {`
        `float max_q = agent->Q[state][0];`
        `int action = 0;`
        `for (int a = 1; a < ACT_NUM; a++) {`
            `if (agent->Q[state][a] > max_q) {`
                `max_q = agent->Q[state][a];`
                `action = a;`
            `}`
        `}`
        `return action; // Retorna la mejor acción`
    `}`
`}`

Actualización de la Tabla Q: Actualiza la tabla Q utilizando la fórmula de Q-Learning, que incorpora la recompensa recibida y el valor máximo del próximo estado.

`void q_agent_update(Q_Agent *agent, int state, int action, int reward, int next_state) {`
    `float old_q = agent->Q[state][action];`
    `float max_q_next = agent->Q[next_state][0];`
    
    `for (int a = 1; a < ACT_NUM; a++) {`
        `if (agent->Q[next_state][a] > max_q_next) {`
            `max_q_next = agent->Q[next_state][a];`
        `}`
    `}`
    `// Actualización de Q`
    `agent->Q[state][action] = old_q + agent->alpha * (reward + agent->gamma * max_q_next - old_q);`
`}`

Control de los Servos

`void mover_servos(int servo1_position, int servo2_position) {`
    `printf("Servo 1 se mueve a: %d grados, Servo 2 se mueve a: %d grados\n", servo1_position, servo2_position);`
`}`

Función que simula el movimiento de los servos, imprimiendo la posición a la que se mueven. Este lugar debería ser reemplazado con el código real para controlar los servos.


Simulación de la Señal del Encoder

`int encoder_signal() {`
    `return rand() % 10; // Simula la señal del encoder, retorna un valor de recompensa`
`}`

Se simula el retorno de la señal del encoder. Aquí se debería implementar el código real que lee el encoder para calcular las recompensas basadas en el movimiento real del robot.

Función Principal app_main:
Inicializa el agente Q y ejecuta un bucle infinito donde se selecciona una acción, se controlan los servos según la acción elegida, se simula la señal del encoder, y se actualiza la tabla Q. Además, se simula el avance entre estados.

`void app_main() {`
    `q_agent_init(&agent); // Inicializa el agente Q`

    `int current_state = 0; // Define un estado inicial`
    `while (1) {`
        `int action = q_agent_select_action(&agent, current_state);`
        
        `// Calcular la nueva posición de los servos basado en la acción seleccionada`
        `int servo1_position = (action % 2 == 0) ? 30 : 0; // Acción para el servo 1`
        `int servo2_position = (action / 2) * 30; // Acción para el servo 2`

        `mover_servos(servo1_position, servo2_position);`

        `// Simular la señal del encoder`
        `int reward = encoder_signal();`
        `int next_state = current_state + 1; // Simula cambio de estado`

        `q_agent_update(&agent, current_state, action, reward, next_state);`
        `current_state = next_state % ROW_NUM; // Simula el ciclo de estados`
        `vTaskDelay(pdMS_TO_TICKS(1000)); // Espera 1 segundo entre ciclo y ciclo`
    `}`
`}`
