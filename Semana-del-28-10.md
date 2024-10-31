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
Selección de Acción: Selecciona una acción basándose en un enfoque de exploración-explotación. Utiliza un valor aleatorio para decidir si se explorará (escoger una acción al azar) o se explotará (elegir la acción con el mejor valor Q conocido).
Actualización de la Tabla Q: Actualiza la tabla Q utilizando la fórmula de Q-Learning, que incorpora la recompensa recibida y el valor máximo del próximo estado.
Control de los Servos


Función que simula el movimiento de los servos, imprimiendo la posición a la que se mueven. Este lugar debería ser reemplazado con el código real para controlar los servos.
Simulación de la Señal del Encoder


Se simula el retorno de la señal del encoder. Aquí se debería implementar el código real que lee el encoder para calcular las recompensas basadas en el movimiento real del robot.
Función Principal app_main


Inicializa el agente Q y ejecuta un bucle infinito donde se selecciona una acción, se controlan los servos según la acción elegida, se simula la señal del encoder, y se actualiza la tabla Q. Además, se simula el avance entre estados.




void app_main() {
    q_agent_init(&agent);

    int current_state = 0; // defino un estado inicial
    while (1) {
        int action = q_agent_select_action(&agent, current_state);
        
        // calcular la nueva posición de los servos basado en la acción seleccionada
        int servo1_position = (action % 2 == 0) ? 30 : 0; // acción para el servo 1
        int servo2_position = (action / 2) * 30; // acción para el servo 2

        mover_servos(servo1_position, servo2_position);

        // Simular la señal del encoder
        int reward = encoder_signal();
        int next_state = current_state + 1; // simula cambio de estado

        q_agent_update(&agent, current_state, action, reward, next_state);
        current_state = next_state % ROW_NUM; // simula el ciclo de estados

        // Imprimir la matriz Q después de cada actualización
        print_q_matrix(&agent);

        vTaskDelay(pdMS_TO_TICKS(1000)); // espera 1 segundo entre ciclo y ciclo
    }
}

void q_agent_init(Q_Agent *agent) {
    for (int s = 0; s < ROW_NUM; s++) {
        for (int a = 0; a < ACT_NUM; a++) {
            agent->Q[s][a] = 0;  // inicializa la tabla Q en ceros
        }
    }
    agent->epsilon = 0.1; // exploración
    agent->alpha = 0.1; // tasa de aprendizaje
    agent->gamma = 0.9; // factor de descuento
}

int q_agent_select_action(Q_Agent *agent, int state) {
    if (((float)rand() / RAND_MAX) < agent->epsilon) {
        return rand() % ACT_NUM; // exploración
    } else {
        float max_q = agent->Q[state][0];
        int action = 0;
        for (int a = 1; a < ACT_NUM; a++) {
            if (agent->Q[state][a] > max_q) {
                max_q = agent->Q[state][a];
                action = a;
            }
        }
        return action; //retorna la mejor acción
    }
}

void q_agent_update(Q_Agent *agent, int state, int action, int reward, int next_state) {
    float old_q = agent->Q[state][action];
    float max_q_next = agent->Q[next_state][0];
    
    for (int a = 1; a < ACT_NUM; a++) {
        if (agent->Q[next_state][a] > max_q_next) {
            max_q_next = agent->Q[next_state][a];
        }
    }
    // actualización de Q
    agent->Q[state][action] = old_q + agent->alpha * (reward + agent->gamma * max_q_next - old_q);
}

// Nueva función para imprimir la matriz Q
void print_q_matrix(Q_Agent *agent) {
    printf("Matriz Q:\n");
    for (int s = 0; s < ROW_NUM; s++) {
        for (int a = 0; a < ACT_NUM; a++) {
            printf("%.2f ", agent->Q[s][a]);
        }
        printf("\n");
    }
    printf("\n");
}

void mover_servos(int servo1_position, int servo2_position) {
    //aqui debería ir el codigo para mover los servos reales utilizando PWM
    printf("Servo 1 se mueve a: %d grados, Servo 2 se mueve a: %d grados\n", servo1_position, servo2_position);
}

int encoder_signal() {
    // simula la señal del encoder, retorna un valor de recompensa
    // aqui debería ir el codigo para leer la señal del encoder capturando interrupciones
    return rand() % 10; 
}
`